# unicode

Unicode algorithms and data for sysl, written in pure sysl. There is no C.

- **Normalization (UAX #15) — complete.** NFC, NFD, NFKC and NFKD, the quick checks and
  `is_normalized`, conformant with the whole of `NormalizationTest.txt`.
- **Collation (UTS #10) — the UCA over two roots, the DUCET and the CLDR root collation as ICU
  builds it from `FractionalUCA.txt`** (the root of every ICU collator, PostgreSQL's ICU
  collations among them). Sort keys and comparison at strengths 1–4 and identical, with the four
  variable-weighting options, `maxVariable`, French secondaries, case level, case first and
  numeric ordering and script reordering, conformant with every line of `CollationTest_NON_IGNORABLE.txt` and
  `CollationTest_SHIFTED.txt` over the DUCET and of CLDR's `CollationTest_CLDR_NON_IGNORABLE.txt`
  and `CollationTest_CLDR_SHIFTED.txt` over the CLDR root (see Tests for what is checked), and
  LDML tailoring rules passing every rules block of ICU's `collationtest.txt` that needs no
  locale data or `[import]`. Both roots' tables and their lookups are public too.

*An independent sysl package for the Unicode Standard. It is not affiliated with or endorsed by
Unicode, Inc.*

```
dependencies {
  unicode { git = "github.com/sysl-lang/unicode", version = "0.1.0" }
}
```

## Pinned versions

| | |
|---|---|
| Unicode Character Database | 18.0.0 |
| UCA / DUCET (`allkeys.txt`) | 18.0.0 (UTS #10 revision 55) |
| CLDR root collation (ICU's `FractionalUCA.txt`) | CLDR 49, UCA 18.0.0 |
| CLDR root in UCA form (`allkeys_CLDR.txt`, read only by the conformance tests) | CLDR 49, UCA 18.0.0 |

`unicode_version`, `ducet_version` and `cldr_root_version` answer the versions the tables were
generated from.

## Use

```sysl
import sh.sysl.unicode.normalization.{NormForm, nfc, nfd, is_normalized}
import sh.sysl.unicode.collation.{elements, primary, implicit_weights}

nfc("e\u{301}")                // "\u{E9}", é
nfd("\u{E9}")                  // "e\u{301}"
is_normalized("\u{E9}", NormForm.Nfc)  // true
primary(elements(0x61)[0])     // 0x2485
implicit_weights(0x4E00)       // (0xFB40, 0xCE00)
```

```sysl
import sh.sysl.unicode.collation.{Alternate, collation_options, compare, sort_key, compare_keys}

var opts = collation_options()  // strength 3, non-ignorable
compare("cote", "c\u{F4}te", opts)          // -1
opts.alternate = Alternate.Shifted
compare("ab", "a-b", opts)                  // 0: punctuation is ignored below strength 4
compare_keys(sort_key("a", opts).view(), sort_key("B", opts).view())  // -1
```

## API

**`sh.sysl.unicode.normalization`**

| | |
|---|---|
| `NormForm` | `Nfc`, `Nfd`, `Nfkc`, `Nfkd` |
| `normalize(s, form) -> string` | text the quick check passes is answered as it is, without a copy |
| `nfc(s)`, `nfd(s)`, `nfkc(s)`, `nfkd(s)` | `normalize` in each form |
| `normalize_utf8(bytes, form) -> Result[string, Utf8Error]` | malformed UTF-8 is refused with the offset of its first bad byte |
| `quick_check(s, form) -> QuickCheck` | `Yes`, `No` or `Maybe`, in one pass with no allocation |
| `is_normalized(s, form) -> bool` | the quick check, settled by full normalization only on `Maybe` |
| `combining_class(cp) -> u8` | the canonical combining class |
| `unicode_version` | the UCD version of the tables |

**`sh.sysl.unicode.collation`** — a collation element is a `u32` packed as
`primary << 15 | secondary << 6 | tertiary << 1 | upper`, the last bit set for an upper-case
element with a primary. An element is variable when its primary lies in its root's variable range.

| | |
|---|---|
| `element(p, s, t, upper)`, `primary(ce)`, `secondary(ce)`, `tertiary(ce)`, `is_upper(ce)` | build and read a packed element |
| `is_variable(ce)` | whether a DUCET element is variable (its primary in `variable_low`..`variable_high`); `root_tables(root).is_variable(ce)` for either root |
| `has_entry(cp)`, `elements(cp) -> Buf[u32]` | a code point's own DUCET mapping; empty when it has none |
| `entry(cps) -> Option[Buf[u32]]` | the mapping DUCET gives a sequence as one entry, single or contraction |
| `is_contraction_starter(cp)`, `contraction_root(cp)`, `contraction_child(node, cp)`, `has_children(node)`, `node_elements(node)`, `contraction(cps)` | the contraction trie, step by step, for longest and discontiguous matching |
| `implicit_weights(cp) -> (u32, u32)`, `implicit_elements(cp)` | UTS #10 §10.1 weights for a code point with no entry (Han, siniform scripts, unassigned) |
| `ducet_version`, `variable_low`, `variable_high`, `max_expansion`, `max_contraction` | the tables' version and bounds |

Hangul syllables have no DUCET entry: decompose them (NFD) before lookup.

The algorithm, in the same module:

| | |
|---|---|
| `CollationOptions{root, strength, alternate, backwards_secondary, case_level, case_first, numeric, max_variable, reorder}` | `root` is `Root.{Ducet, Cldr}`; `strength` 1–4, or `Identical` (5); `alternate` is `Alternate.{NonIgnorable, Shifted, Blanked, ShiftTrimmed}`; then BCP 47's `kb`, `kc`, `kf` (`CaseFirst.{Off, Upper, Lower}`), `kn`, `kv` and `kr`: `max_variable` is `MaxVariable.{Default, Space, Punct, Symbol, Currency}`, the last group `alternate` treats as variable; `reorder` is a `Reordering` |
| `collation_options()`, `cldr_options()` | the defaults over the DUCET and over the CLDR root: strength 3, non-ignorable, every option off, `max_variable` `Default` (DUCET's `*` elements; the CLDR root's spaces and punctuation, the same as `Punct`), `reorder` `no_reordering()` |
| `reordering(codes) -> Result[Reordering, ReorderError]`, `no_reordering()` | a script reordering over the CLDR root from reorder codes (see below); `Reordering.codes()` gives the codes back, `is_reordered()` whether any primary moves |
| `ReorderError{reason, index}` | `reason` is `ReorderReason.{UnknownCode, DuplicateCode, DefaultNotAlone}`; `index` is the offending code's place in the list |
| `root_tables(root) -> RootTables` | either root's lookups as methods: `elements`, `has_entry`, `entry`, `contraction_root`, `contraction_child`, `has_children`, `node_elements`, `contraction`, `implicit_weights`, `implicit_elements`, `digit_value`, `is_variable`, and its `version`, `variable_low`, `variable_high`, `common_tertiary` |
| `digit_value(cp) -> int` | the value of a decimal digit (General Category Nd), or -1 |
| `sort_key(s, options) -> Buf[u8]`, `sort_key_code_points(cps, options)` | the sort key; the code point form also takes lone surrogates, weighed as unassigned code points |
| `compare(a, b, options) -> int`, `compare_code_points(a, b, options)` | -1, 0 or 1, found level by level and stopping at the first difference, without building keys; always the sign `compare_keys` gives the two keys |
| `compare_keys(a, b) -> int` | `memcmp` order of two keys |
| `nfd_code_points(cps) -> Buf[u32]` (normalization) | NFD over code points rather than a string |

Tailoring (LDML collation rules, UTS #35 Part 5), in the same module:

| | |
|---|---|
| `tailor(rules, root) -> Result[Collation, TailoringError]` | builds a collation from rules; `[import]` is refused |
| `tailor_with_imports(rules, root, resolver)` | the same, reading `[import lang-u-co-type]` from `resolver(lang, type) -> Option[string]` (`type` is `"standard"` when the tag names none) |
| `Collation` | `options` (the settings the rules chose, changeable afterwards), `sort_key(s)`, `sort_key_code_points(cps)`, `compare(a, b)`, `compare_code_points(a, b)`, `is_tailored()` |
| `TailoringError{reason, offset}` | `reason` is a `TailoringReason`; `offset` is a byte offset in the rules (an error inside imported rules is reported at the `[import]`) |

The rules take resets `&`, the relations `<` `<<` `<<<` `<<<<` `=` and the old `;` `,`, the starred
forms with ranges (`<*a-z`), `[before 1|2|3]`, expansions `/`, prefix contexts `|`, quoting `'…'`
and `''`, the escapes `\uXXXX` `\UXXXXXXXX` `\xXX` `\x{…}`, comments `#`, every special reset
position (`[first tertiary ignorable]` … `[last trailing]`, `[top]`, `[variable top]`), and the
settings `[strength]`, `[alternate]`, `[backwards 2]` (and `@`), `[caseLevel]`, `[caseFirst]`,
`[numericOrdering]`, `[normalization]` (input is always normalized), `[hiraganaQ]` (accepted, no
effect), `[maxVariable]`, `[reorder …]`, `[suppressContractions [set]]` and `[optimize [set]]` (no
effect). A later `[reorder]` replaces an earlier one, an imported one included. A set is literal
characters, ranges and nested sets; property sets are refused with `BadSet`.

`TailoringReason`: `ExpectedReset`, `MissingRelation`, `MissingString`, `UnterminatedQuote`,
`BadEscape`, `BadCharacter`, `BadStarred`, `BadPosition`, `BadSetting`, `BadSettingValue`,
`BeforeMismatch`, `BeforeIgnorable`, `PrimaryAfterIgnorable`, `QuaternaryAfterIgnorable`,
`BadPrefix`, `GapOverflow`, `BadSet`, `ImportUnresolved`, `ImportTooDeep`, `UnknownReorderCode`,
`DuplicateReorderCode`, `ReorderDefaultNotAlone`, `UnassignedReset`.

Tailored weights are sub-weights: each level's weight is the root weight shifted left 16 bits, and a
tailoring gives the nodes it places after a root weight that weight plus 1, 2, 3 …, so up to 65,535
tailored weights fit after any one root weight (`GapOverflow` beyond). A tailored string's mapping is
keyed by its NFD, so canonically equivalent strings are tailored together.

Input is normalized to NFD first, so canonically equivalent strings always compare equal.
Contractions take the longest contiguous match, then unblocked non-starters (UTS #10 S2.1).

### The sort key

A key is the weights of each level in turn — 1, 2, the case level (only with `case_level`), 3, 4
(only at strength 4 or more under `Shifted` or `ShiftTrimmed`), then the identical level (only at
`Identical`: each NFD code point as the two units `(cp >> 15) + 2` and `(cp & 0x7FFF) | 0x8000`, and
U+FFFE as the single unit `0001`) — each non-zero weight written as a 16-bit
big-endian unit, with the unit `0000` between levels. No weight is zero, so `memcmp` of two keys is
the collation order, and a string sorts before any string it is a level-wise prefix of. At strengths
3 and 4 a DUCET key is unit for unit the bracketed key the conformance files print; a CLDR root key
orders the same but carries the mapped weights.

**U+FFFE, the merge separator**, has the lowest primary of either root (`0x0200` on the CLDR root), so a string of fields joined by
it sorts field by field: any difference in an earlier field outranks every difference in a later one,
at every level. A backwards level 2 is reversed within each field, the separator weighing below every
secondary weight there; at the identical level it sorts below every code point, U+0000 included.

Each element has a case — lower (or uncased), mixed, or upper. A root element's is its upper bit:
on the CLDR root the case bits FractionalUCA gives it (the root has no mixed case), on the DUCET
set for an element with a primary whose tertiary weight is an upper-case one; a tailored element takes the cases of its string's root letters, as ICU's
`setCaseBits` gives them (one tailored primary standing for "uV" is mixed), and a tailored tertiary
ignorable is upper. `case_level` writes one unit per primary element, 1, 2, 3 for lower, mixed, upper
(reversed by `case_first = Upper`); `case_first` places a case rank above each tertiary weight
(`rank << 6 | tertiary`): lower first ranks lower, mixed, upper as 1, 2, 3; upper first ranks a
primary element's upper, mixed, lower as 0, 1, 3 and leaves ignorables at 1–3. `numeric` replaces each run of decimal digits — General Category Nd in any script, as
CLDR defines it; superscripts and circled digits are not digits — with an element carrying the
primary of zero, one whose primary is the count of significant digits, and each significant digit as
the primary of the ASCII digit of its value, all with the common secondary and tertiary weights:
leading zeros and a digit's script make no difference below the identical level.

A `Collation` that tailored anything writes each weight of levels 1–4 as two units, the root weight
and then the sub-weight; the case level and the identical level stay one unit each. A collation from
rules that tailor nothing (settings alone, or no rules) writes the root's keys, byte for byte.

**`max_variable`** picks the last group `Shifted`, `Blanked` and `ShiftTrimmed` treat as
variable: an element is variable when its primary lies between the root's lowest variable primary
and the top of that group. On the CLDR root a group's top is the primary just below the next
group's boundary primary (`U+FDD1` boundaries, see below); on the DUCET it is just below the
primary of the next group's first character (U+203E after spaces, U+0060 after punctuation, U+00A4
after symbols, U+0030 after currency). `[maxVariable x]` in rules sets it, and it can be changed on
a built `Collation` through `options`.

**`reorder`** (`kr`, `[reorder …]`) permutes the CLDR root's reorder groups, as ICU's
`CollationData::makeReorderRanges` does. The codes are `space`, `punct`, `symbol`, `currency`,
`digit` (any case), a value of the Script property (`Grek` or `Greek`, matched as ICU matches
property names: ignoring case, spaces, `-` and `_`; also `Hans` and `Hant`), `others` (or `Zzzz`,
`Unknown`), and `default`. The new order is: the special groups the list does not name, in their
fixed order (spaces, punctuation, symbols, currency, digits); the groups named before `others` (all
of them, without `others`), in list order; every other group in root order, the unassigned code
points among them; then the groups named after `others`, in list order. Each group keeps its own
order and moves by one offset, and the groups tile the same primaries as before, so tailored
weights move with the root weight they follow. Scripts whose groups share a primary move together:
Hiragana, Katakana and `Hrkt`; Han, `Hans` and `Hant`; Meroitic Cursive and Meroitic Hieroglyphs.
A script with no group of its own (`Zyyy`, `Zinh`, `Brai`) is accepted and moves nothing.
Ignorables, U+FFFE, the trailing primaries (U+FFFD, U+FFFF) and the second element of an implicit
pair never move. Which elements are variable is decided on the root order; the quaternary of a
shifted element is its moved primary. An empty list, `default` alone and `others` alone keep the
root order (`default` always means the root order here); naming a group twice (`Hira Kana`,
`others` twice) is `DuplicateCode`, `default` with other codes `DefaultNotAlone`, anything else
`UnknownCode`. The DUCET has no reorder groups, and a reordering has no effect over it.

**Stability.** A key depends on the options and on the pinned versions above, nothing else. Keys
are stable across releases of this package for as long as `ducet_version` is unchanged; a release that
moves to a new Unicode version changes keys, says so in its notes, and stored keys (an index) must be
rebuilt. Keys made with different options are not comparable with each other.

### The CLDR root's weights

The CLDR root is ICU's: every mapping, contraction, prefix context, group boundary and special
position of `FractionalUCA.txt`, with the fractional byte-string weights mapped into the 16-bit
weights above. The mapping keeps every order the file has and leaves room for tailoring:

- **Primaries.** Every distinct explicit primary of the file with a lead byte below `82` is ranked,
  and rank *n* becomes `0x0200 + n` — U+FFFE's `02` is `0x0200`, the lowest. The Han boundary
  `82 02 02` becomes `0xFB3F`; Han characters keep the UTS #10 implicit weights (bases `FB40`,
  `FB80`, `FB84`) and unassigned code points `FBC0`, exactly as ICU's `E0`..`E4` one-byte primaries
  (the implicit-range boundaries) become `0xFBBB`..`0xFBBF` just below `FBC0`. The trailing
  primaries `EF xx` become `0xFF00 | xx`, so U+FFFD is `0xFFFD` and U+FFFF `0xFFFF`.
- **Secondaries and tertiaries.** Each level's distinct weights are ranked from the file's common
  byte `05`: the common secondary becomes `0x20` and the common tertiary `0x03`, each other weight
  its rank's distance from there. The one tertiary below common (`03`, small kana) becomes `0x02`, so
  `0x01` stays free for a tailored `[before 3]` the common tertiary.
- **Case** is the top two bits of the tertiary byte; upper (`10`) sets the element's upper bit.
- **Variable** primaries are those up to `[variable top]`, `0x0201`..`0x04E6`.
- **Positions.** `[first …]` and `[last …]` take the weights of their lines in the file;
  `[first variable]`, `[first regular]` and `[first trailing]` are group boundaries, and a reset
  there places a node before the group's first element, as ICU's builder does.
- **Prefix contexts** (`004C | 00B7`) become contractions of the prefix and the character weighing
  the prefix's elements and then the character's own; the `FDD0` lines exist only for ICU's builder
  and are left out.
- **Groups and reordering.** The `U+FDD1 x` contractions give each group's boundary primary; the
  group's kind comes from the General Category of *x* (Zs space, P punctuation, Sc currency, other S
  symbol, Nd digit, else a script). The `[reorderingTokens]` and `[top_byte]` lines give the table of
  reorder codes and the lead-byte ranges each covers. Each script group's script is its
  representative's (`Scripts.txt`), and every Script value alias (`PropertyValueAliases.txt`) maps
  to its script's group, which `kr` reads.

Each table is generated: none of it is typed by hand. The CLDR root's printed keys in
`allkeys_CLDR.txt` and its conformance files are in UCA form, and a test-only module generated from
`allkeys_CLDR.txt` checks them (see Tests).

## Planned

- **Per-locale tailorings** from CLDR, and a `collator(locale)` entry point reading BCP 47 `-u-`
  keywords (`co`, `ks`, `ka`, `kb`, `kc`, `kf`, `kn`, `kr`, `kv`).

## Regenerating the tables for a new Unicode version

The modules `sh.sysl.unicode.normalization.data` and `sh.sysl.unicode.collation.data` are generated;
never edit them by hand. With the new version's files from `https://www.unicode.org/Public/<version>/`
— `ucd/UnicodeData.txt`, `ucd/DerivedNormalizationProps.txt`, `ucd/PropList.txt`, `ucd/Blocks.txt`
in one directory, and `uca/allkeys.txt` — run at the repository root:

```
sysl run tools/normalization -- <version> <ucd dir> sh/sysl/unicode/normalization/data/data.sysl
cp <allkeys.txt> tests/data/collation/allkeys.txt
sysl run tools/collation -- tests/data/collation/allkeys.txt <ucd dir> sh/sysl/unicode/collation/data/data.sysl
```

The CLDR root comes from ICU's `icu4c/source/data/unidata/FractionalUCA.txt` for the matching
CLDR release, and its run also reads `ucd/Scripts.txt` and `ucd/PropertyValueAliases.txt` from the
same directory; the test-only module checking the conformance files' printed keys comes from CLDR's
`common/uca/allkeys_CLDR.txt` (`https://github.com/unicode-org/cldr/tree/release-<n>/common/uca`),
which has no `@implicitweights` lines of its own and takes the DUCET's:

```
cp <FractionalUCA.txt> tests/data/cldr/FractionalUCA.txt
sysl run tools/collation -- tests/data/cldr/FractionalUCA.txt <ucd dir> sh/sysl/unicode/collation/cldr/cldr.sysl cldr
cp <allkeys_CLDR.txt> tests/data/cldr/allkeys_CLDR.txt
sysl run tools/collation -- tests/data/cldr/allkeys_CLDR.txt <ucd dir> sh/sysl/unicode/collation/cldrkeys/cldrkeys.sysl cldrkeys tests/data/collation/allkeys.txt
```

Then replace the vendored test data (`tests/data/normalization/NormalizationTest.txt` from `ucd/`,
`tests/data/collation/CollationTest_*.txt` from `uca/`, `tests/data/cldr/CollationTest_CLDR_*.txt`
from CLDR's `common/uca/`, `tests/data/icu/collationtest.txt` from ICU), update the version
assertions and the entry counts in the tests, and run `sysl test .`.

## Tests

`sysl test .` runs 191 tests. For normalization: every line of the vendored
`NormalizationTest.txt` (18.0.0) with all of its invariants and every unlisted code point, random text
checked against a reference canonical ordering, the quick check against full normalization, Hangul,
composition exclusions, the surrogate and table boundaries, and each malformed-UTF-8 case. For the
collation tables: every one of the 40,467 entries of the vendored `allkeys.txt` (974 contractions)
read back through the lookups, its `*` marks against the variable range, and every line of
`FractionalUCA.txt` read back through the CLDR root's lookups, with the weight mapping recomputed
independently of the generator; the positions, group boundaries, reorder table, upper bit, the trie's
structure, implicit weights for each kind of range, and the variable boundary.

For the algorithm: all 212,066 lines of each DUCET conformance file — each key equal to the printed
key, keys non-decreasing, `compare` agreeing. All 210,186 lines of each CLDR root conformance file
(`NON_IGNORABLE` and `SHIFTED`): the CLDR root's keys non-decreasing and `compare` agreeing on
every adjacent pair, the printed key checked against a key from the test-only `allkeys_CLDR.txt`
tables under the same options, and no adjacent pair whose printed keys differ but which the CLDR root
weighs equal. The CLDR root's own keys are in its mapped weights, not the printed UCA form, so they
are compared by order, not unit for unit. Then ICU's `collationtest.txt`: 898 checks pass, 0 fail,
none refused, its script reordering blocks among them; the blocks skipped need locale data (343) or
`[import]` (14). Script reordering by hand: each special code and script, combinations, `others`
first, in the middle and as `Zzzz`, the groups scripts share, single scripts in a shared lead byte,
what never moves, every error with its index, reordering under `Shifted` and `max_variable`, the
numeric digit count, the identical level, tailored weights, `[reorder]` in rules and on a built
`Collation`, keys against `compare` under three reorderings, every primary's remapping checked as a
bijection that keeps each group in order, and 300 random reorder lists checked against a model of
the group order.
`max_variable` over both roots at each group edge, on a built `Collation` and through
`[maxVariable]`; resets to `[first variable]`, `[first regular]` and `[first trailing]`, and before
them; the CLDR root's non-variable symbols, long s, siniform and Han-reference lines, prefix
contexts, its U+FFFE, U+FFFD and U+FFFF; numeric ordering over Nd digits of every script (and not
over superscripts), the identical level and its key, every NFD
contraction weighed as its entry, contiguous, discontiguous and blocked contractions, Hangul,
implicit weights at the range edges, each strength, alternate and option, and 3,000 random pairs over
an adversarial alphabet with the incremental comparison checked against the keys under six option
sets, one of them the CLDR root at the identical level. The suite also passes under AddressSanitizer
(`SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .`, `instrumented: address (1 binary)`).

## Licence

The code is ISC — see [LICENSE](LICENSE). The Unicode data (the generated tables and the files in
`tests/data/`, the CLDR 49 files among them) is Copyright © 1991-2026 Unicode, Inc., used under the
Unicode License v3 — see
[LICENSE-UNICODE](LICENSE-UNICODE); each `tests/data/` directory carries a copy.
