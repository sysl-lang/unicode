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
  LDML tailoring rules, and **per-locale collation over all of CLDR 49's tailorings** —
  `collator("de-u-co-phonebk")`, BCP 47 tags with locale fallback and every `-u-` collation keyword —
  passing every line of ICU's `collationtest.txt`, its locale and `[import]` blocks among them. Both
  roots' tables and their lookups are public too.
- **Index headings (UTS #35 Part 5)** — the letters a language's index is divided under and the one a
  text stands under, for every CLDR 49 locale, by the algorithm of ICU's `AlphabeticIndex`: Åland
  stands under A in English and under Å in Swedish.
- **Character properties** — Script and Script_Extensions (UAX #24), Bidi_Class (UAX #9), Line_Break
  (UAX #14), Indic_Syllabic_Category and Indic_Positional_Category, and 47 binary properties, White_Space
  and Modifier_Combining_Mark among them. Each is checked against its file for every code point from
  0 to 10FFFF. They allocate nothing, and a program links only the tables it reads.
- **Arabic mark reordering (UAX #53, formerly UTR #53)** — `reorder_marks`, the order in which a renderer
  draws the marks of an Arabic letter.

*An independent sysl package for the Unicode Standard. It is not affiliated with or endorsed by
Unicode, Inc.*

```
dependencies {
  unicode { git = "github.com/sysl-lang/unicode", version = "0.3.1" }
}
```

## Pinned versions

| | |
|---|---|
| Unicode Character Database | 18.0.0 |
| UCA / DUCET (`allkeys.txt`) | 18.0.0 (UTS #10 revision 55) |
| CLDR root collation (ICU's `FractionalUCA.txt`) | CLDR 49, UCA 18.0.0 |
| CLDR root in UCA form (`allkeys_CLDR.txt`, read only by the conformance tests) | CLDR 49, UCA 18.0.0 |
| Per-locale tailorings (`common/collation/*.xml`, parent locales, likely subtags, aliases) | CLDR 49 |
| Index characters (`common/main/*.xml`, `exemplarCharacters type="index"`) | CLDR 49 |

`unicode_version` (in `normalization` and in each of the property modules), `ducet_version`, `cldr_root_version` and `cldr_collation_version` (in
`sh.sysl.unicode.collation.locales`) and `cldr_index_version` (in `sh.sysl.unicode.collation.indexchars`) answer the versions the tables were generated from.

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

```sysl
import sh.sysl.unicode.collation.collator

val de = collator("de-u-co-phonebk").unwrap()   // build once, reuse: the rules compile at the call
de.compare("\u{E4}z", "af")                       // -1: ä sorts as ae
collator("sv").unwrap().compare("\u{E4}", "z")    // 1: ä is a letter after z
collator("zh-TW").unwrap()                        // Chinese by stroke count, from zh_Hant's default
collator("en-u-kn-ks-level1").unwrap().compare("a10", "A9")   // 1: numeric, case ignored
```

The index of a book: sort the entries by the index's own collation, and print a heading where the
group changes.

```sysl
import sysl.slices.sort_by
import sh.sysl.unicode.collation.{IndexGroup, alphabetic_index}

main()
    val index = alphabetic_index("sv").unwrap()     // build once: it compiles the locale's collation
    var entries = ["\u{D6}l", "Zebra", "1984", "\u{C5}land", "Adam", "\u{C4}pple"]
    sort_by(entries[..], (a, b) -> index.collation.compare(a, b) < 0)

    var last = ""
    for e in entries
        val heading = index.group(e) match
            Letter(label) -> label
            Digit -> "0-9"
            Symbol -> "Symbols"
            Other -> "Other"
        if heading != last then println(heading)
        last = heading
        println("   ", e)
```

It prints 1984 under `0-9`, Adam under A, Zebra under Z, and Åland, Äpple and Öl under Å, Ä and Ö, in
that order.

```sysl
import sh.sysl.unicode.scripts.{Script, has_script, script, script_extensions}
import sh.sysl.unicode.bidi.{BidiClass, bidi_class}
import sh.sysl.unicode.linebreaking.{LineBreak, line_break}
import sh.sysl.unicode.indic.{indic_positional_category, indic_syllabic_category}
import sh.sysl.unicode.properties.{Property, has_property}
import sh.sysl.unicode.arabic.reorder_marks

script('я')                               // Cyrl
script('я').long_name()                   // "Cyrillic"
Script.from_name("Old Italic")            // Some(Ital)
script_extensions('\u{30FC}')             // [Hira, Kana]; script('\u{30FC}') is Zyyy, Common
has_script('\u{964}', Script.Deva)        // true: the danda is used with Devanagari, and with others
bidi_class('א')                           // R
bidi_class('\u{5FF}')                     // R: unassigned, in the Hebrew block
line_break('漢') == LineBreak.ID          // true
indic_syllabic_category('\u{93F}')        // VowelDependent
indic_positional_category('\u{93F}')      // Left: drawn before its consonant
has_property('-', Property.Dash)          // true
reorder_marks("\u{627}\u{64F}\u{654}")    // "\u{627}\u{654}\u{64F}": the hamza goes under the damma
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

**The property modules.** Each has the enum of its property's values, a function from a `char` to one of
them, and `unicode_version`. A code point the database doesn't list has the value its file's
`@missing` lines give.

| | |
|---|---|
| **`sh.sysl.unicode.scripts`** | |
| `Script` | 179 scripts by ISO 15924 code: `Latn`, `Arab`, `Hani`; `Zyyy` is Common, `Zinh` Inherited, `Zzzz` Unknown |
| `script(c) -> Script` | the one script of `c`; `Zzzz` for an unassigned or private-use code point |
| `script_extensions(c) -> []const Script` | every script `c` is used with, never empty, as a view of the table |
| `has_script(c, s) -> bool` | whether `s` is one of them |
| **`sh.sysl.unicode.bidi`** | |
| `BidiClass`, `bidi_class(c)` | the 23 classes by short alias: `L`, `R`, `AL`; an unassigned code point's depends on its block |
| **`sh.sysl.unicode.linebreaking`** | |
| `LineBreak`, `line_break(c)` | the 49 classes by short alias: `AL`, `ID`, `BA`; unassigned is `XX`, or `ID` or `PR` in the blocks UAX #14 names |
| **`sh.sysl.unicode.indic`** | |
| `IndicSyllabicCategory`, `indic_syllabic_category(c)` | the 37 categories by name: `Consonant`, `VowelDependent`; `Other` by default |
| `IndicPositionalCategory`, `indic_positional_category(c)` | the 16 positions by name: `Left`, `TopAndRight`; `NotApplicable` by default |
| **`sh.sysl.unicode.properties`** | |
| `Property`, `has_property(c, p) -> bool` | 47 binary properties of `PropList.txt` and `DerivedCoreProperties.txt` by name: `WhiteSpace`, `Dash`, `DefaultIgnorableCodePoint` |
| **`sh.sysl.unicode.arabic`** | |
| `is_modifier_combining_mark(c) -> bool` | the property AMTRA reads, from 12 ranges of its own rather than the whole table of binary properties |
| `reorder_marks(s) -> string` | AMTRA over text in any normalization form |
| `reorder_nfd_marks(cps: []u32) -> bool` | the same in place, over code points already in NFD; whether any mark moved. It allocates nothing |

Every enum has `short_name()` and `long_name()`, the names of the Unicode Character Database (`"Latn"`
and `"Latin"`, `"NA"` and `"Not_Applicable"`), and `from_name(s) -> Option[…]`, which reads either name
and the file's further aliases (`Qaai`, `Inseperable`, `space`) without regard to case, spaces, hyphens and
underscores. It does not drop an initial `is`. The value an unlisted code point has is the enum's
zero.

`reorder_marks` is for a renderer: its answer is canonically equivalent to the text but in no normalization
form, and it is not for storing. It doesn't recombine a letter with its first mark, which UAX #53 leaves
to the implementation.

Left out: the `Other_*` properties, which only contribute to derived ones; `XID_Start`, `XID_Continue`, general
category, case and grapheme segmentation, which the standard library's `sysl.unicode` answers;
`Indic_Conjunct_Break`, which is not binary and serves grapheme segmentation alone; `Bidi_Mirrored` and the
bracket pairs; and the algorithms of UAX #9 and UAX #14 themselves.

### The property tables

Each property is a three-stage table: 512 code points to an entry of the first stage, 16 to one of the
second, one byte to a code point in the third. For Script on an Apple silicon Mac, per character over
six languages' text:

| | size | lookup |
|---|---|---|
| sorted ranges, binary search | 6.9 KB | 13 ns |
| **three stages** | **20.3 KB** | **1.4 ns** |
| two stages (blocks of 128) | 47.9 KB | 0.6 ns |

What each function adds to a program that calls it:

| | |
|---|---|
| none of them, whether or not a module is imported | 0 |
| `script` | 20.8 KB |
| `script` and `script_extensions` | 25.2 KB |
| `Script`'s names, on top of that | about 11 KB |
| `bidi_class` | 12.5 KB |
| `line_break` | 19.3 KB |
| `indic_syllabic_category` alone, or with `indic_positional_category` | 7.0 KB, 7.4 KB |
| `has_property`, for one property or for all of them | 23.4 KB |
| `is_modifier_combining_mark` | 0.4 KB |
| `reorder_marks`, on top of `nfd`'s 165 KB | 3.8 KB |

(Code and constant data, macOS arm64, `-O2`, sysl 0.23.3.) The tables are constant data, so the modules
also build for a bare-metal target, and there they link no allocator.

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
`BadPrefix`, `GapOverflow`, `BadSet`, `ImportUnresolved`, `ImportTooDeep`, `UnknownReorderCode`
(`default` among the codes too: ICU's rule parser has no such code), `DuplicateReorderCode`,
`UnassignedReset`.

Tailored weights are sub-weights: each level's weight is the root weight shifted left 16 bits, and a
tailoring gives the nodes it places after a root weight that weight plus 1, 2, 3 …, so up to 65,535
tailored weights fit after any one root weight (`GapOverflow` beyond). The exception is the root's
free gap — on the CLDR root the root weights `0xC13C`..`0xFB3E`, between the last regular primary and
Han's boundary: primaries tailored after the last regular one (`&[last regular]`, as zh's pinyin,
stroke and zhuyin orders place tens of thousands of Han characters) take their root part in the
gap, carrying from one free root weight to the next. The gap belongs to the Han reorder group, as
ICU's tailorings after `[last regular]` do, so `[reorder Hani]` moves them with Han.

Per-locale collation (UTS #35 Part 5, CLDR's tailorings), in the same module:

| | |
|---|---|
| `collator(tag) -> Result[Collation, LocaleError]` | the collation of a BCP 47 locale tag, with its `-u-` collation keywords applied |
| `collator_with(tag, options) -> Result[Collation, LocaleError]` | the same with options set by the caller |
| `LocaleOptions`, `locale_options()` | an `Option` for each field of `CollationOptions` but the root; `locale_options()` sets none, so a caller changes the ones wanted |
| `collator_source(tag) -> Result[string, LocaleError]` | which CLDR collation `collator(tag)` uses, as `locale/type` (`de/phonebook`, `zh/stroke`, `root/standard`) |
| `LocaleError{reason, offset}` | `reason` is `LocaleReason.{Malformed, BadKeywordValue, BadRules, BadOption}`; `offset` is the byte offset of the subtag at fault (`BadRules` cannot happen with the shipped data: every tailoring builds, which a test checks). `BadOption` is a strength given to `collator_with` or `alphabetic_index_with` that is not 1 to 5, at the tag's length |
| `alphabetic_index(tag) -> Result[AlphabeticIndex, LocaleError]` | the index of a locale: its headings and what stands under each |
| `alphabetic_index_with(tag, options) -> Result[AlphabeticIndex, LocaleError]` | the same over `collator_with(tag, options)` |
| `AlphabeticIndex` | `labels()`, the headings in order; `group(s) -> IndexGroup`, where a text stands; the field `collation`, the order to sort the entries in |
| `index_labels(tag)`, `index_group(tag, s)` | the same for one call; each builds the index, so more than one text wants `alphabetic_index` |
| `cldr_collation_version` (`sh.sysl.unicode.collation.locales`), `cldr_index_version` (`sh.sysl.unicode.collation.indexchars`) | `"49"` |

**Who wins.** An option comes from the first of these that sets it: the caller's `LocaleOptions`, a
`-u-` keyword of the tag, the locale's own tailoring (Danish `[caseFirst upper]`, Canadian French
`[backwards 2]`, Russian `[reorder Cyrl]`), the root's default. One option set leaves the locale's
others, and never changes its tailored letters. `reorder` set to `no_reordering()` takes the locale's
script order away; `reordering(["default"])` restores it over a `-u-kr-` in the tag. `collator_with`
also serves a tag that can't take a keyword, such as the irregular `no-bok`.

```sysl
import sh.sysl.unicode.collation.{collator_with, locale_options}

var o = locale_options()
o.numeric = Some(true)
val da = collator_with("da", o).unwrap()   // Danish, upper case first and å last as ever, with 9 before 10
```

**Index headings.** The labels are CLDR's index characters for the locale, sorted by its collation;
a locale CLDR has none for takes its nearest parent's, at the end root's A to Z. `group` answers:

| `IndexGroup` | |
|---|---|
| `Letter(label)` | under that heading, one of `labels()` |
| `Digit` | under no heading: the first character with a primary weight is a digit, of any script |
| `Symbol` | under no heading: it is a space, a punctuation mark, a symbol or a currency sign, or no character has a primary weight, as in the empty text |
| `Other` | under no heading: it is a letter the index has no heading for, one of another script (Анна in an English index, Anna in a Russian or Japanese one) or one that sorts before the first label |

The primary weights decide, so case and, where the locale doesn't make a letter of it, an accent
make no difference, and a decomposed text stands with its composed form. What the locale sorts as a
letter has a heading of its own: Czech `CH`, Hungarian `CS`, and Aarhus is under Å in Danish. A
letter that is no index character stands under the heading before it, as Russian Ъ does under Щ. What
the collation ignores is passed over: under `-u-ka-shifted`, `(abc)` stands under A.

Chinese is headed by what its collation sorts by: `zh` by pinyin letter, `zh-Hant` and `-u-co-stroke`
by the number of strokes (`12劃`), `-u-co-zhuyin` by bopomofo, and `-u-co-unihan`, for `ja` and `ko` too,
by the 214 radicals. This package builds on CLDR's full Han tailorings, where ICU ships the shorter
ones (`alt="short"`): so it has 53 stroke headings, up to `84劃`, where ICU has 37, and some rare
characters stand under their pinyin letter or bopomofo here and at the end of the index in ICU.

`alphabetic_index_with` takes the options of `collator_with`, so that the groups follow the order the
entries are sorted in. With `alternate` set to `Shifted`, `(abacus)` sorts among the A words and stands under A:

```sysl
import sh.sysl.unicode.collation.{Shifted, alphabetic_index_with, locale_options}

var o = locale_options()
o.alternate = Some(Shifted)
val index = alphabetic_index_with("en", o).unwrap()
index.group("(abacus)")       // Letter("A"); Symbol in alphabetic_index("en")
```

An option changes a group only by what it does to the primary weights. A tag's keywords do the same.

| option | in the index |
|---|---|
| `alternate` | any value but `NonIgnorable` passes over the variable characters: `(abacus)` is under A, `(1984)` is a `Digit`, and a text of nothing else is a `Symbol` |
| `max_variable` | which characters those are; nothing under `NonIgnorable`. With `Currency`, `$5` is a `Digit` |
| `reorder` | the headings move with their script; what it puts after a script, the digits too, is not under that script's last letter |
| `numeric` | sorts only: a number is a `Digit` either way |
| `strength` | sorts only: headings are told apart by base letter at every strength |
| `case_level`, `case_first`, `backwards_secondary` | sort only, within a heading |

None adds or drops a heading of a CLDR locale.

**Headings and the sorted order.** Sorted by the index's `collation`, the texts of a heading stand
together, in the order of `labels()`, whatever the options. Two kinds of index can't keep to that,
with options or without, and there a program gathers the texts by heading instead of starting one where
the group changes:

- Pinyin (`zh`): 北京 and Beijing are both under B, and all of Han sorts before all of Latin (after it,
  under `no_reordering()`), so a heading has a run of each.
- A label CLDR lists that sorts as two letters. Maltese IE lies within I: idea, then ieqaf under IE, then
  izda under I again. Khmer ឪ, Southern Sami Æ in Norway and Church Slavic Ѿ do the same.

It is ICU's algorithm, and its answers were compared with ICU 79.1's (CLDR 49) for 938 locale tags by
7,864 texts. Besides those Han characters it differs in four places. Khmer ឪ sorts as ឩ and វ; it stands
under its own heading here and under ឩ in ICU. `hi-Latn` collates as root, by CLDR's parent
locales, where ICU appears to use Hindi's collation: a text that starts with a bare Devanagari sign is
grouped differently. With the case level on, `a` stands under A here and before it in ICU. And digits
that a reordering puts after Latin are a `Digit` here and under Z in ICU. Left out of ICU's class are
the limit of 99 labels, which would drop most radicals; the underflow, inflow and overflow labels, for
which `Digit`, `Symbol` and `Other` say more; adding a second locale's labels; and the list of records.

**The tag** is BCP 47 (RFC 5646 with RFC 6067's `-u-`), case-insensitive, with `_` accepted as a
separator. It is canonicalized as CLDR does: an extlang replaces its language (`zh-yue` → `yue`),
deprecated and overlong language subtags and grandfathered tags take their CLDR aliases (`iw` → `he`,
`deu` → `de`, `no-bok` → `nb`, `sh` → `sr-Latn`), and a grandfathered tag with no alias, an unknown
language, `und`, `root` and a private-use tag (`x-…`) fall back to root. Extensions other than `-u-`
and private-use subtags are read and ignored. Malformed (`LocaleReason.Malformed`): an empty subtag,
a subtag of the wrong length or characters for its place, a variant or singleton repeated, a
singleton with no subtags, more than three extlangs.

**The lookup**, as ICU's resource fallback finds a collation: a missing script is added when the
language's likely script for the region differs from its own (`zh-TW` → `zh_Hant_TW`, `sr-ME` →
`sr_Latn_ME`) and a script that is the language's own is dropped (`de-Latn-AT` → `de_AT`), unless the
region has another (`yue-Hant-CN` stays `yue_Hant_CN`, stroke order). The chain
then truncates from the end — `zh_Hant_TW`, `zh_Hant`, `zh`, root — except where CLDR's parent
locales name another parent: the collation component's (`yue` → `zh_Hant`, `yue_Hans` → `zh_Hans`)
and the main list's explicit ones (`nb` and `nn` → `no`, `es_AR` → `es_419`). The main list's
`localeRules="nonlikelyScript"` entry (which makes `zh_Hant` a child of root) is not applied: UTS
#35 says that rule is not used for collations, whose `zh_Hant` inherits zh's types. The type is the
`-u-co-` one (BCP 47 names: `phonebk`, `trad`, `dict`; any other the CLDR type of that name) if a
locale of the chain has it; a `search…` type falls back to `search`; then the chain's
`defaultCollation` (zh's `pinyin`, zh_Hant's `stroke`), then `standard`. A `private-…` type
(`private-pinyin`, `private-kana`) is only for `[import]` and selects the default. An unknown but
well-formed type falls back the same way rather than failing, as ICU's does. Types are inherited
along the chain: `de-AT-u-co-search` is German's search collation. `[import lang-u-co-type]` in
the rules is resolved the same way (with no `co`, `standard`), so `tailor_with_imports` callers can
reach the CLDR data through `collator`'s resolver.

**Han order.** `zh-u-co-unihan`, `ja-u-co-unihan` and `ko-u-co-unihan` sort Han by radical, then by
the strokes added to it, in the order of FractionalUCA's `[radical …]` lines; CLDR's `unihan` types
only mark the radicals and assume that order of the root. Everywhere else a Han character the locale
does not tailor sorts by its implicit weight, the core block first and by code point, as UTS #10 has it. UTS
#35 allows a root either order. ICU's data has the radical-stroke one in its root, so ICU sorts
untailored Han in that order in every locale.

**The keywords**, applied over the tailoring's own settings, values case-insensitive:

| key | values | sets |
|---|---|---|
| `co` | a collation type | the type, above |
| `ks` | `level1` `level2` `level3` `level4` `identic` | `strength` |
| `ka` | `noignore` `shifted` | `alternate` |
| `kb` | `true` `false` | `backwards_secondary` |
| `kc` | `true` `false` | `case_level` |
| `kf` | `upper` `lower` `false` | `case_first` |
| `kn` | `true` `false` | `numeric` |
| `kk` | `true` `false` | nothing: input is always normalized |
| `kr` | reorder codes, as `reordering` takes them | `reorder`; `default` restores the locale's own (el's Greek first) |
| `kv` | `space` `punct` `symbol` `currency` | `max_variable` |

A key with no value means `true` (UTS #35); for `ks`, `ka`, `kf`, `kr` and `kv` that is
`BadKeywordValue`, as is any value the key does not take. Only a key's first occurrence counts;
other `-u-` keys (`ca`, `nu`, …) are ignored.

**Storage: the rules, compiled at the call.** The generated module
`sh.sysl.unicode.collation.locales` holds CLDR's 151 collation types of 135 locales as their rule
strings (962 KB of rule text, a 1.0 MB source file), which `collator` compiles each time it is
called — the way ICU's run-time builder takes rules, where ICU's own data build compiles them ahead
into binary tables. Measured over every type on the development Mac (the `every_cldr_collation_type_builds`
test prints it): all 151 compile in about 0.55 s together; the slowest, zh's stroke order with its
tens of thousands of Han characters and its imported pinyin rules, takes about 80 ms, and most locales well under
5 ms. The same mappings stored compiled would take about 4.6 MB as packed binary tables (each
tailored entry's code points at 4 bytes, elements at 8, an 8-byte header) — before their spelling
as sysl array literals, about three times that in source — against the 1 MB of rules. A program
pays the compile only for the locales it uses, and pays it once if it keeps the `Collation`; the
package's size and build time stay those of the rule text. The choice binds nothing: a `Collation`
compiled from rules and one from stored tables would be the same value, so a cache or compiled
tables can be added later without changing keys or the API. A tailored string's mapping is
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
secondary weight there (UTS #10 §3.8.1). Nothing else divides that level, a number under `numeric`
included. At the identical level the separator sorts below every code point, U+0000 included.

Each element has a case — lower (or uncased), mixed, or upper. A root element's is its upper bit:
on the CLDR root the case bits FractionalUCA gives it (the root has no mixed case), on the DUCET
set for an element with a primary whose tertiary weight is an upper-case one; a tailored element takes the cases of its string's root letters, as ICU's
`setCaseBits` gives them (one tailored primary standing for "uV" is mixed), and a tailored tertiary
ignorable is upper. `case_level` writes one unit, 1, 2, 3 for lower, mixed, upper (reversed by
`case_first = Upper`), for each element ICU's sort key gives a case weight: at strength 1 each
primary element, above it each element with a secondary weight (a combining mark's lower case
included); tertiary ignorables have none, and a Han character's implicit pair, one element in ICU's
32-bit primaries, has one. `case_first` places a case rank above each tertiary weight
(`rank << 6 | tertiary`) as ICU's CollationCompare turns its case bits into the tertiary weight's
high bits: lower first ranks lower, mixed, upper as 1, 2, 3; upper first ranks an element with a
secondary weight's upper, mixed, lower as 1, 2, 3 (`t ^ 0xC000`) and a tertiary ignorable's lower,
mixed, upper as 1, 2, 3 (`t + 0x4000`), so the upper-case tertiary ignorables keep the top rank. `numeric` replaces each run of decimal digits — General Category Nd in any script, as
CLDR defines it; superscripts and circled digits are not digits — with an element carrying the
primary of zero, one whose primary is the count of significant digits, and each significant digit as
the primary of the ASCII digit of its value, all with the common secondary and tertiary weights:
leading zeros and a digit's script make no difference below the identical level. The count is a number
and not a weight of the root: no option takes it for a variable element or for U+FFFE, or moves it.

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
shifted element is its moved primary. An empty list and `others` alone keep the root order.
`default` alone (`Reordering.is_default()`) restores a `Collation`'s own reordering — the one its
rules, its imports or its locale chose (`el-u-kr-default` keeps Greek first) — and in options of
their own means the root order; the rules' `[reorder]` refuses it, as ICU's rule parser does.
Naming a group twice (`Hira Kana`, `others` twice) is `DuplicateCode`, `default` with other codes
`DefaultNotAlone`, anything else `UnknownCode`. The DUCET has no reorder groups, and a reordering has no effect over it.

**Stability.** A key depends on the options and on the pinned versions above, nothing else. Keys
are stable across releases of this package for as long as `ducet_version` is unchanged; a release that
moves to a new Unicode version changes keys, says so in its notes, and stored keys (an index) must be
rebuilt. So does one that corrects an order: 0.3.1 changed the keys made with `backwards_secondary` and
`numeric` together, those of a number of 513 or more digits under `numeric` with an `alternate` other
than `NonIgnorable`, and no others. Keys made with different options are not comparable with each other.

### The CLDR root's weights

The CLDR root is ICU's: every mapping, contraction, prefix context, group boundary and special
position of `FractionalUCA.txt`, with the fractional byte-string weights mapped into the 16-bit
weights above. The mapping keeps every order the file has and leaves room for tailoring:

- **Primaries.** Every distinct explicit primary of the file with a lead byte below `82` is ranked,
  and rank *n* becomes `0x0200 + n` — U+FFFE's `02` is `0x0200`, the lowest. The Han boundary
  `82 02 02` becomes `0xFB3F`; Han characters keep the UTS #10 implicit weights (bases `FB40`,
  `FB80`, `FB84`) and unassigned code points `FBC0`, exactly as ICU's `E0`..`E4` one-byte primaries
  (the implicit-range boundaries) become `0xFBBB`..`0xFBBF` just below `FBC0`. The trailing
  primaries `EF xx` become `0xFF00 | xx`, so U+FFFD is `0xFFFD` and U+FFFF `0xFFFF`. Under a `unihan`
  collation a Han character's place *r* in radical-stroke order takes the pair `0xFB40 + (r >> 15)`,
  `0x8000 | (r & 0x7FFF)` instead.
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

The property modules' `tables.sysl` files, their enums included, come from the files in `tests/data/ucd/`,
which are the version's own copies; replace those first (see the list under Tests) and run:

```
sysl run tools/properties -- <version> tests/data/ucd sh/sysl/unicode
```

A new version can add a value to an enum, which is a breaking change for a program that matches it
exhaustively.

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

The per-locale tailorings come from a CLDR release's `common/` directory (`common/collation/*.xml`
and `common/supplemental/{supplementalData,likelySubtags,supplementalMetadata}.xml`, from
`https://github.com/unicode-org/cldr/tree/release-<n>/common`), read at generation time only:

```
sysl run tools/collation -- locales <cldr common dir> sh/sysl/unicode/collation/locales/locales.sysl <n>
```

The generator keeps each collation type that is neither an `alt` variant (`alt="short"`,
`alt="proposed"`) nor of draft level `unconfirmed` or `provisional`, as ICU's data takes approved
and contributed data; trims each rule line; and writes each `\uXXXX` and `\UXXXXXXXX` inside a
quoted literal as its character, as ICU's data build unescapes a rule string before its parser reads
it (`' '` in en_US_POSIX, zh's index characters `'﷐A'`). Of the supplemental data it keeps
the parent locales (without the `nonlikelyScript` rule), the likely scripts of the languages with
tailorings (and the regions that change them for a language with a script-variant tailoring), and
the language aliases with one replacement.

The index characters come from the same release, `common/main/*.xml` with it, and the radical-stroke
order from the vendored `FractionalUCA.txt`:

```
sysl run tools/collation -- index <cldr common dir> sh/sysl/unicode/collation/indexchars/indexchars.sysl <n>
sysl run tools/collation -- radicals tests/data/cldr/FractionalUCA.txt sh/sysl/unicode/collation/radicals/radicals.sysl
```

Then replace the vendored test data (`tests/data/normalization/NormalizationTest.txt` from `ucd/`,
`tests/data/collation/CollationTest_*.txt` from `uca/`, `tests/data/cldr/CollationTest_CLDR_*.txt`
from CLDR's `common/uca/`, `tests/data/icu/collationtest.txt` from ICU), update the version
assertions and the entry counts in the tests, and run `sysl test .`.

## Tests

`sysl test .` runs 341 tests. For normalization: every line of the vendored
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
are compared by order, not unit for unit. Then ICU's `collationtest.txt`: all 1,255 checks pass,
0 fail, none refused or skipped — its script reordering blocks, its 343 locale lines (de, de
phonebook, de search, zh pinyin and stroke, lt, lv, et, sq, th, da, hi, ro, en, fr-CA phonebook,
el with `-u-kr-`, the `-u-` keyword tags and the ICU `@collation=` forms) and its 14 `[import]`
lines among them. CLDR ships no per-locale collation test data (its `common/uca/` files test the root
only), so ICU's file is the locale conformance check. Every one of CLDR's 151 collation types
builds. Per locale family by hand: de phonebook, sv and fi (å ä ö after z; v and w, traditional
Finnish), es traditional (ch, ll; ñ), da, nb, nn and no (æ ø å, aa), ja (Latin, kana, kanji;
kana at the quaternary level, small kana, the length mark), zh pinyin and stroke (and zh-TW), ko
(hangul, hanja by reading, unihan), ar, he, th (prevowels, shifted punctuation), hi, lt (y between
i and j). The lookup: types and their fallbacks, likely scripts, parent locales, aliases and
grandfathered tags, case and `_`, unknown and private-use tags, extensions, every malformed form
with its offset; each `-u-` keyword with its valid and invalid values, a key with no value, a
repeated key, unknown keys; `default` in `kr` and on a built `Collation`; ICU's case level and
case-first ranks; the root's free gap and Han tailored there moving with `[reorder Hani]`. `collator_with`:
each option alone, one option with the locale's others and the tag's keywords kept, the caller over the keyword over the
tailoring, an irregular tag, a strength out of range.

For `unihan`: all 101,997 Han characters of the `[radical …]` lines in the file's order in each of the three
collations, characters that borrow a Han primary (Kangxi radicals, compatibility ideographs), and
Han under a caller's script order. The order of 111,175 code points under each `unihan` tag was
also compared with ICU 79.1's and is the same.

For index headings: all 359 locales with index characters of their own, their 11,223 labels strictly
ascending and each standing under itself (a stroke count, `12劃`, is a caption and not a text to look
up); by hand en, sv, da, de, es, hu, cs, ru, el, ja, ko, zh by pinyin, stroke, zhuyin and radical, ar,
he, km and mt; an unknown language, malformed tags, inherited labels, empty and unweighted text,
digits of several scripts and under `-u-kn`, punctuation, symbols and `-u-ka-shifted`, other scripts,
decomposed text. `alphabetic_index_with`: each option at each of its values, and some together; for en,
sv, da, ja, zh, ru and hu, texts sorted by the index's collation with each heading's together and in
order, the two runs of a pinyin heading and the labels that split another; every locale's labels under
all eight options at once; an irregular tag; a strength out of range.
Script reordering by hand: each special code and script, combinations, `others`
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
an adversarial alphabet with the incremental comparison checked against the keys under seven option
sets, one of them the CLDR root at the identical level. For `backwards_secondary` with `numeric`:
numbers of 1 to 65,537 digits, several to a text and beside U+FFFE, under every other option, and
level 2 of 2,000 random texts checked to be the forward one reversed field by field. A number's digit
count at each edge of the variable primaries, under every `alternate`, `max_variable` and strength.
For the character properties, the vendored UCD files are the oracle, read by a parser of the tests' own: every
code point from 0 to 10FFFF has the value its file lists, or the one its `@missing` lines give; every
code point's whole set of binary properties is the files'; and the names of `PropertyValueAliases.txt`
and `PropertyAliases.txt` are the enums', no more and no fewer, read back in any case and with other
separators. By hand: common characters of each value, the defaults block by block, and the surrogates.
For UAX #53: every sequence of the annex's figures, `U+034F` holding a mark outside, every
normalization form of the input, and 20,000 random mark sequences against a second implementation, each
answer canonically equivalent to its input.

The files are from `https://www.unicode.org/Public/18.0.0/ucd/` (`DerivedBidiClass.txt` from its
`extracted/`), unchanged:

| file of `tests/data/ucd/` | SHA-256 |
|---|---|
| `Scripts.txt` | `0071fd81b6aeae25f6e8bce8efec3066a6476a91b49bdb2f52dc76e817862a6a` |
| `ScriptExtensions.txt` | `5c9d34a922f687726f2a8bcf57d49f905987e51f1b21b58c95a00fbe255cec23` |
| `DerivedBidiClass.txt` | `d9e23222522551348ea1ccfbb4f62efbf98982afb95840f8959c08ed992c5607` |
| `LineBreak.txt` | `ae8cf1970c73f3f1a12d77852df96c4b2b1723ca8b388e36bb5739250c6849de` |
| `IndicSyllabicCategory.txt` | `a2b3aacf6b3e7bad4ca351ef985d9543825e20280ff280c25f646d9bc4ce304c` |
| `IndicPositionalCategory.txt` | `c9ad44d267c317ee0e1ec66cbd4d15033c2964f905d11fc8905915f9a5a9ae52` |
| `PropList.txt` | `f438f532e8737bb8a2702126cdf9c4af5e357c58c7acf9d9eb2fc7c1a1d955d6` |
| `DerivedCoreProperties.txt` | `09c928886a178fcafd93c29e4bd59073a058e5a100b716d425cb563ab50f68c9` |
| `PropertyValueAliases.txt` | `06c4c8eaf7b0bf34abe73b113da1215bd784ac254d4c223600b90267caa4bbbd` |
| `PropertyAliases.txt` | `83b8df695f9da543dba02b0be2b8bd72f0b52836ad264be113c6d285021ef025` |

The suite also passes under AddressSanitizer
(`SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .`, `instrumented: address (1 binary)`).

## Licence

The code is ISC — see [LICENSE](LICENSE). The Unicode data (the generated tables — the CLDR 49
collation tailorings and locale data of `sh.sysl.unicode.collation.locales` and the index characters of
`sh.sysl.unicode.collation.indexchars` among them — and the
files in `tests/data/`, the CLDR 49 files among them) is Copyright © 1991-2026 Unicode, Inc., used under the
Unicode License v3 — see
[LICENSE-UNICODE](LICENSE-UNICODE); each `tests/data/` directory carries a copy.
