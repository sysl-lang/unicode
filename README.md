# unicode

Unicode algorithms and data for sysl, written in pure sysl. There is no C.

- **Normalization (UAX #15) — complete.** NFC, NFD, NFKC and NFKD, the quick checks and
  `is_normalized`, conformant with the whole of `NormalizationTest.txt`.
- **Collation (UTS #10) — the data is done; the algorithm is planned.** The DUCET root tables and their
  lookups (a code point's collation elements, the contraction trie, implicit weights) are here. Sort
  keys and comparison come next, in this package.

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
| CLDR (for the planned root collation) | 49 |

`unicode_version` and `ducet_version` answer the versions the tables were generated from.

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

## Planned

The collation algorithm itself: NFD, longest and discontiguous contraction matching, variable
weighting (non-ignorable and shifted), sort keys and comparison, checked against
`CollationTest_NON_IGNORABLE.txt` and `CollationTest_SHIFTED.txt` (already vendored in
`tests/data/collation/`); then CLDR root tailoring.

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

Then replace the vendored test data (`tests/data/normalization/NormalizationTest.txt` from `ucd/`,
`tests/data/collation/CollationTest_*.txt` from `uca/`), update the version assertions and the
entry counts in the tests, and run `sysl test .`.

## Tests

`sysl test .` runs 67 tests: 35 for normalization — every line of the vendored
`NormalizationTest.txt` (18.0.0) with all of its invariants and every unlisted code point, random text
checked against a reference canonical ordering, the quick check against full normalization, Hangul,
composition exclusions, the surrogate and table boundaries, and each malformed-UTF-8 case — and 32 for
collation — every one of the 40,467 entries of the vendored `allkeys.txt` (974 contractions) read back
through the lookups, the trie's structure, implicit weights for each kind of range, and the variable
boundary. The suite also passes under AddressSanitizer
(`SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .`, `instrumented: address (1 binary)`).

## Licence

The code is ISC — see [LICENSE](LICENSE). The Unicode data (the generated tables and the files in
`tests/data/`) is Copyright © 1991-2026 Unicode, Inc., used under the Unicode License v3 — see
[LICENSE-UNICODE](LICENSE-UNICODE); each `tests/data/` directory carries a copy.
