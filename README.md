# unicode

Unicode algorithms and data for sysl, written in pure sysl. There is no C.

- **Normalization (UAX #15) — complete.** NFC, NFD, NFKC and NFKD, the quick checks and
  `is_normalized`, conformant with the whole of `NormalizationTest.txt`.
- **Collation (UTS #10) — the UCA over two roots, the DUCET and the CLDR root collation.** Sort
  keys and comparison at strengths 1–4 and identical, with the four variable-weighting options,
  French secondaries, case level, case first and numeric ordering, conformant with every line of
  `CollationTest_NON_IGNORABLE.txt` and `CollationTest_SHIFTED.txt` over the DUCET and of CLDR's
  `CollationTest_CLDR_NON_IGNORABLE.txt` and `CollationTest_CLDR_SHIFTED.txt` over the CLDR root.
  Both roots' tables and their lookups are public too.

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
| CLDR root collation (`allkeys_CLDR.txt`) | CLDR 49, UCA 18.0.0 |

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
`primary << 15 | secondary << 6 | tertiary << 1 | variable`.

| | |
|---|---|
| `element(p, s, t, variable)`, `primary(ce)`, `secondary(ce)`, `tertiary(ce)`, `is_variable(ce)` | build and read a packed element |
| `has_entry(cp)`, `elements(cp) -> Buf[u32]` | a code point's own DUCET mapping; empty when it has none |
| `entry(cps) -> Option[Buf[u32]]` | the mapping DUCET gives a sequence as one entry, single or contraction |
| `is_contraction_starter(cp)`, `contraction_root(cp)`, `contraction_child(node, cp)`, `has_children(node)`, `node_elements(node)`, `contraction(cps)` | the contraction trie, step by step, for longest and discontiguous matching |
| `implicit_weights(cp) -> (u32, u32)`, `implicit_elements(cp)` | UTS #10 §10.1 weights for a code point with no entry (Han, siniform scripts, unassigned) |
| `ducet_version`, `variable_low`, `variable_high`, `max_expansion`, `max_contraction` | the tables' version and bounds |

Hangul syllables have no DUCET entry: decompose them (NFD) before lookup.

The algorithm, in the same module:

| | |
|---|---|
| `CollationOptions{root, strength, alternate, backwards_secondary, case_level, case_first, numeric}` | `root` is `Root.{Ducet, Cldr}`; `strength` 1–4, or `Identical` (5); `alternate` is `Alternate.{NonIgnorable, Shifted, Blanked, ShiftTrimmed}`; the rest are BCP 47's `kb`, `kc`, `kf` (`CaseFirst.{Off, Upper, Lower}`) and `kn` |
| `collation_options()`, `cldr_options()` | the defaults over the DUCET and over the CLDR root: strength 3, non-ignorable, every option off |
| `root_tables(root) -> RootTables` | either root's lookups as methods: `elements`, `has_entry`, `entry`, `contraction_root`, `contraction_child`, `has_children`, `node_elements`, `contraction`, `implicit_weights`, `implicit_elements`, `digit_value`, and its `version`, `variable_low`, `variable_high` |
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
effect), `[maxVariable]`, `[suppressContractions [set]]` and `[optimize [set]]` (no effect).
`[reorder]` is refused with `ReorderUnsupported`: script reordering is not built. A set is literal
characters, ranges and nested sets; property sets are refused with `BadSet`.

`TailoringReason`: `ExpectedReset`, `MissingRelation`, `MissingString`, `UnterminatedQuote`,
`BadEscape`, `BadCharacter`, `BadStarred`, `BadPosition`, `BadSetting`, `BadSettingValue`,
`BeforeMismatch`, `BeforeIgnorable`, `PrimaryAfterIgnorable`, `QuaternaryAfterIgnorable`,
`BadPrefix`, `GapOverflow`, `BadSet`, `ImportUnresolved`, `ImportTooDeep`, `ReorderUnsupported`,
`UnassignedReset`.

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
3 and 4 the key is unit for unit the bracketed key the conformance files print.

**U+FFFE, the merge separator**, has the lowest primary of either root, so a string of fields joined by
it sorts field by field: any difference in an earlier field outranks every difference in a later one,
at every level. A backwards level 2 is reversed within each field, the separator weighing below every
secondary weight there; at the identical level it sorts below every code point, U+0000 included.

Each element has a case — lower (or uncased), mixed, or upper. A root element's follows from its
tertiary weight; a tailored element takes the cases of its string's root letters, as ICU's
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

**Stability.** A key depends on the options and on the pinned DUCET version above, nothing else. Keys
are stable across releases of this package for as long as `ducet_version` is unchanged; a release that
moves to a new Unicode version changes keys, says so in its notes, and stored keys (an index) must be
rebuilt. Keys made with different options are not comparable with each other.

## Planned

- **Tailoring, the rest of ICU's behaviour**: the group-boundary primaries ICU's root has at the start
  of each group (`[first variable]`, `[first regular]` and `[first trailing]` resets relative to them,
  and resets to the `U+FDD1` boundary contractions), and a `maxVariable` change on a built
  `Collation` with group ends derived from the root data.
- **Per-locale tailorings** from CLDR, and a `collator(locale)` entry point reading BCP 47 `-u-`
  keywords (`co`, `ks`, `ka`, `kb`, `kc`, `kf`, `kn`, `kr`, `kv`).
- **Script reordering** (`kr`), and **case bits exactly as CLDR's FractionalUCA assigns them** for
  `kc` and `kf` (today the case rank comes from each element's UCA tertiary weight).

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

The CLDR root comes from the matching CLDR release's `common/uca/allkeys_CLDR.txt`
(`https://github.com/unicode-org/cldr/tree/release-<n>/common/uca`), which has no
`@implicitweights` lines of its own and takes the DUCET's:

```
cp <allkeys_CLDR.txt> tests/data/cldr/allkeys_CLDR.txt
sysl run tools/collation -- tests/data/cldr/allkeys_CLDR.txt <ucd dir> sh/sysl/unicode/collation/cldr/cldr.sysl cldr tests/data/collation/allkeys.txt
```

Then replace the vendored test data (`tests/data/normalization/NormalizationTest.txt` from `ucd/`,
`tests/data/collation/CollationTest_*.txt` from `uca/`, `tests/data/cldr/CollationTest_CLDR_*.txt`
from CLDR's `common/uca/`), update the version assertions and the entry counts in the tests, and run
`sysl test .`.

## Tests

`sysl test .` runs 95 tests: 35 for normalization — every line of the vendored
`NormalizationTest.txt` (18.0.0) with all of its invariants and every unlisted code point, random text
checked against a reference canonical ordering, the quick check against full normalization, Hangul,
composition exclusions, the surrogate and table boundaries, and each malformed-UTF-8 case — 32 for
the collation tables — every one of the 40,467 entries of the vendored `allkeys.txt` (974
contractions) read back through the lookups, the trie's structure, implicit weights for each kind of
range, and the variable boundary — and 28 for the algorithm: all 212,066 lines of each DUCET
conformance file and all 210,186 lines of each CLDR root conformance file (each key equal to the
printed key, keys non-decreasing, `compare` agreeing), the CLDR root's non-variable symbols and its
U+FFFE and U+FFFF, numeric ordering over Nd digits of every script (and not over superscripts),
the identical level and its key, every NFD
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
