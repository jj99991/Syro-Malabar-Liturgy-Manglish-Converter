# Mapping Observations: Malayalam Legacy ASCII → Unicode → Manglish

A detailed record of how character mapping works in this project, why Malayalam PDFs present unique encoding challenges, the pitfalls of our initial hand-built maps, how the `libindic/unicode-conversion-maps` `.map` files were integrated, and the patches applied along the way.

---

## 1. Why Malayalam Character Mapping Is Hard

Malayalam is an **abugida** (alpha-syllabary), and legacy desktop-publishing PDFs compound the linguistic complexity with 8-bit font hacks:

1. **Visual order vs. Unicode logical order (Pre-base vowel reordering):**
   - In legacy fonts (`ML-TTRevathi`, `FML-Revathi`, `ML-TTKarthika`, etc.), pre-base vowel signs like `െ` (`s`), `േ` (`t`), and `ൈ` (`ss`) are stored **before** the consonant in the PDF's byte stream because that is where they appear visually.
   - In Unicode, those vowel signs must be stored **after** the entire consonant cluster.
   - Two-part circumfix vowels (`ൊ`, `ോ`, `ൌ`) are stored split around the consonant (`s…m`, `t…m`, `s…u`) and must be recombined into a single Unicode vowel sign.
2. **Conjuncts / Ligatures (*Koottaksharangal*):**
   - Common double/joined consonants (e.g., `ക്ക`, `ത്ത`, `ന്ന`, `ള്ള`, `ക്ഷ`, `്ര`, `്യ`, `്വ`) are often encoded as single high-ASCII glyphs (`¡`, `¯`, `¶`, `ó`, `Å`, `£`, `y`, `z`).
   - Longest-match sorting is mandatory so 2-character sequences are tested before single-character keys—but *too* aggressive multi-char rules can mistakenly swallow legitimate character pairs (see Section 2.4).
3. **Two competing Unicode representations for Chillus:**
   - Modern **atomic chillus** (`ൺ`, `ൻ`, `ർ`, `ൽ`, `ൾ`, `ൿ` — `U+0D7A–U+0D7F`).
   - Legacy **ZWJ chillus** (`ണ/ന/ര/ല/ള/ക` + `്` (`U+0D4D`) + `ZWJ` (`U+200D`)).
   - Both appear in real-world Malayalam text and `.map` files, and ZWJ (`U+200D`) breaks naive transliteration and WinAnsi PDF font encoding unless explicitly handled.
4. **No universal legacy ASCII layout:**
   - Different font families—and sometimes different books from the same publisher—assign core consonants to different ASCII keys (e.g., `ML-TTRevathi` vs. `ML-TTKarthika`, Mac vs. Windows byte shifts).
   - `Microsoft: Print To PDF` further anonymizes font names into `CIDFont+F1..F11`, removing font-name clues altogether.
5. **Inherent vowel (`a`) & *Samvruthokaram* (`്` → `u`):**
   - Every bare consonant carries an inherent `a` sound unless modified by a vowel sign or suppressed by a virama (`്`).
   - A word-final virama (`്`) in Malayalam represents the short *samvruthokaram* sound (`u`), which cannot be expressed in a simple 1-to-1 `KEY=VALUE` `.map` file.

---

## 2. Pitfalls in the Initial Built-In Maps

Before adopting external `.map` files, Stage 1 relied entirely on hardcoded JavaScript objects (`BASE_SHARED_MAP`, `MAP_PANCHANGAM`, and `MAP_TAKSA`) inside `index.html`. Several subtle bugs emerged:

### 2.1 Duplicate Keys Silently Overwriting Each Other
Because JavaScript object literals keep only the **last** definition of a duplicate key, several entries in `BASE_SHARED_MAP` were silently discarded:
- `"¬"`: `"ൽ"` overwritten by `"ൺ"`
- `"º"`: `"ബ്ബ"` overwritten by `"മ്പ"`
- `"≈"`: `"ല്ല"` overwritten by `"ള്ള"`
- `"Ê"`: `"മ്ല"` overwritten by `"സ്ഥ"`
- `"Ø"`: `"ദ്ദ"` overwritten by `"സ്ഥ"`

### 2.2 Swapped `d` and `e` (`റ` vs. `ല`)
- `ko-tdm-a-e-_mÀk`-bp-sS` decoded to `സീലോമറബാർസഭയുടെ` instead of **`സീറോമലബാർസഭയുടെ`**.
- `MAP_PANCHANGAM` had `"d": "ല"` and `"e": "റ"` backwards. Updating it to `"d": "റ"` and `"e": "ല"` (confirmed by `maps/revathi.map`) resolved the swap.

### 2.3 Hardcoded Prefix-Ra Intercepting `z` (`്വ`)
- `kzÀ-K-¯nÂ` decoded to `സര്‍്രഗത്തില്‍` instead of **`സ്വർഗത്തിൽ`**.
- `convertLegacyAsciiToUnicode()` checked `["{", "z", "}"]` as hardcoded prefix-Ra (`്ര`) signs *before* consulting `ACTIVE_MAP`, even though `z` in `ML-TTRevathi` is actually **`്വ`** (subjoined Va).
- **Fix:** Limited prefix-Ra handling strictly to `"{"` and changed `BASE_SHARED_MAP`'s fallback to `"z": "്വ"`.

### 2.4 Over-Eager 2-Character Chillu Rules (`IÄ`, `Ið`, `I¬`)
- `a-ln-a-IÄ\n-d-bpw` decoded to `മഹിമൿനിറയും` instead of **`മഹിമകൾനിറയും`**.
- `BASE_SHARED_MAP` had `"IÄ": "ൿ"`, `"Ið": "ൿ"`, and `"I¬": "ൿ"`. Longest-match sorting matched `"IÄ"` before `"I"` (`ക`) + `"Ä"` (`ൾ`), collapsing the extremely common plural suffix **`കൾ`** (`-kal`) into chillu **`ൿ`**.
- **Fix:** Removed those three rules from `BASE_SHARED_MAP`.

---

## 3. Adding the `libindic/unicode-conversion-maps` Files

To replace ad-hoc hand-typed tables with community-vetted mappings, the project integrated `.map` files from [`libindic/unicode-conversion-maps`](https://github.com/libindic/unicode-conversion-maps/tree/2d4882ee79eee7b7ccd53a839a0deb3fdf39ed60) into `./maps/`:

- `ML-TTRevathi.map` (used for `FML-Revathi`, `FML-TTRevathi`, `MLW-TTRevathi`, `ML-Revathi`)
- `ML-TTKarthika.map`
- `ML-TTAmbili.map`
- `ML-TTNandini.map`
- `MLB-TTIndulekha.map`

### How They Are Loaded & Selected
1. **Real font-name resolution:** `pdfjsLib.getDocument({ fontExtraProperties: true })` + `page.getOperatorList()` + `page.commonObjs.get()` exposes the actual embedded font names instead of PDF.js's generic `sans-serif`/`serif` fallbacks.
2. **Dynamic runtime parsing:** `loadExternalMaps()` fetches the `.map` files with `{ cache: "no-cache" }` (so edits take effect immediately without stale browser caching), strips `/* ... */` and `#` comments, decodes `\uXXXX` escapes, and builds lookup objects.
3. **Safe layering:** `const ACTIVE_MAP = extMap ? { ...fallbackMap, ...extMap } : fallbackMap;` lets official `.map` rules take priority while preserving rare MacRoman fallback symbols.

---

## 4. Fixes Made to the Maps & Parser After Integration

Even with official `.map` files, real liturgical PDFs exposed several edge cases that required targeted patches:

### 4.1 `maps/ML-TTRevathi.map` Corrections
- **`ó=` was blank (Line 156):** Overwrote our fallback `"ó": "ന്ന"` with an empty string, turning `നിന്നു` → `നിു`, `ചെയ്യുന്നു` → `ചെയ്യുു`, `ആഹ്ലാദിക്കുന്നു` → `ആഹ്ലാദിക്കുു`, and `എന്നേക്കും` → `എേക്കും`.
  - **Patched to:** `ó=ന്ന`
- **`ð=ല്‍്ര` had a spurious trailing `്ര` (Line 160):** Turned every chillu `ൽ` (`ð`) into `ല്‍്ര` (`കന്യകയിൽ` → `കന്യകയില്‍്ര`, `സ്നേഹത്താൽ` → `സ്നേഹത്താല്‍്ര`).
  - **Patched to:** `ð=ൽ`

### 4.2 Stage 2 Hybrid Map (`maps/malayalam-manglish.map`)
- **Why hybrid instead of pure `.map`:** A 1-line `KEY=VALUE` `.map` file cannot express context-sensitive rules like inherent `a` insertion, word-end `്` → `u` (*samvruthokaram*), or `LITURGICAL_OVERRIDES` (`ഈശോ` → `Eesho`, `ആമ്മേൻ` → `Aammen`, `മിശിഹാ` → `Mishihaa`).
- **Unicode escape decoding:** Added `unescapeUnicode()` to `parsePayyansMap()` so rules like `ന\u0D4D\u200D=n` actually match `ZWJ` chillus.
- **Stem normalization (`ൾക്ക=lkka`):** Handled as stem `lkk` when followed by a matra or virama so `ൾക്കി` outputs `lkki` instead of `lkkai`.
- **ZWJ chillu splitting (`തന്‍റെ` → `thanre` / `thande`):**
  - `ന\u0D4D\u200D=n` matched before `റ`, splitting `തന്‍റെ` into `tha` + `n` + `re`.
  - Normalized both `ന\u0D4D\u200Dറ` and `ൻ്റ` to `ന്റ` in `transliterateMalayalamToManglish()`, and updated `maps/malayalam-manglish.map` so `ന്റ=nt`, `ൻ്റ=nt`, and `ന\u0D4D\u200Dറ=nt`.

### 4.3 Non-Malayalam Symbol Fonts (`Wingdings-Regular`)
- In `Wingdings-Regular`, ASCII `X` renders as the Maltese Cross (`✠`, `U+2720`). Added a font-specific check converting `X` → ` ✠ ` for Unicode/Manglish text while leaving the original vector glyph untouched in Hybrid PDF exports.

### 4.4 Already-Unicode Malayalam PDFs
- Added `isAlreadyUnicodeMalayalam(str)` (`/[\u0D00-\u0D7F]/`) so PDFs already encoded in Unicode bypass Stage 1 entirely and go straight to Stage 2.

---

## 5. Post-Processing Normalization After Mapping

Finally, four regex passes clean up PDF typesetting artifacts that happen *outside* the character map:

1. **Detached combining signs:** Rejoins matras/virama/anusvara/ZWJ separated from their base letter by spaces (`ദിവ ്യ` → `ദിവ്യ`).
2. **Justified single-syllable spacing:** Collapses runs of 3+ spaced Malayalam syllables—including conjuncts (`സ്യ`, `ങ്ങ`, `ക്കു`, `ത്യ`) and ZWJ chillus (`ള്‍`)—emitted by InDesign justified paragraphs.
3. **Mid-word line breaks starting with a matra:** Joins lines broken right before a dependent vowel sign (`ലോകരക്ഷകന\nായി` → `ലോകരക്ഷകനായി`).
4. **Missing spaces after punctuation:** Inserts a space between `.`, `,`, `;`, `:`, `!`, `?` and an immediately following Malayalam character (`കാർമി.കർത്താവായ` → `കാർമി. കർത്താവായ`).

### Pre-Stage-1 Fix: Collapsing Spaced Raw ASCII (`collapseSpacedAscii()`)
- **Why post-Stage-1 wasn't enough:** On justified InDesign lines like `B i w k n ¨ t ¸ m Ä a p X ð A h c p s S` or `Dt ] £ n ¡ s¸ S p I bn ñ .`, the **raw ASCII** itself contains spaces separating **pre-base vowel signs (`s`, `t`)** from their consonants. Waiting until after Stage 1 meant `t ¸` had already converted into `േ` + space + `പ്പ` instead of `പ്പേ`.
- **Fix:** Added `collapseSpacedAscii()` *before* `convertLegacyAsciiToUnicode()` to collapse runs of 4+ single space-separated non-space tokens back together so pre-base vowels remain attached to their consonants and reorder correctly (`t¸mÄ` → `പ്പോൾ`, `sS` → `ടെ`, `thïn` → `വേണ്ടി`).
