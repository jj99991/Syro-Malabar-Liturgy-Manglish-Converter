# Observations, Quirks & Conversion Fixes

A running technical log of the PDF extraction quirks, legacy font encoding issues, Malayalam Unicode normalization fixes, Manglish transliteration fixes, and DTP publishing artifacts discovered while processing official **Syro-Malabar Major Archiepiscopal Commission for Liturgy** PDFs.

---

## 1. PDF Font Metadata & Producer Quirks

### 1.1 PDF.js `fontFamily` Returns Generic Fallbacks
- **Observation:** `textContent.styles[item.fontName].fontFamily` in PDF.js only returns generic CSS fallback families (`sans-serif`, `serif`, `monospace`), hiding the actual embedded font names (`FML-Revathi`, `FML-TTRevathi-Bold`, `MLW-TTRevathi-Normal`, `TimesNewRomanPSMT`, `Wingdings-Regular`).
- **Fix:** Passed `fontExtraProperties: true` to `pdfjsLib.getDocument(...)`, called `await page.getOperatorList()`, and asynchronously resolved each unique font via `page.commonObjs.get(internalName, callback)` (with a 300ms timeout guard), stripping 6-letter subset prefixes (`ABCDEF+`).
- **UI Improvement:** Added the **PDF Fonts Captured by PDF.js** panel directly beneath the upload/paste section so every real embedded font name can be inspected at a glance.

### 1.2 Adobe InDesign / PageMaker vs. Microsoft Print to PDF
- **Observation (via SumatraPDF analysis):**
  - **Adobe InDesign / PageMaker PDFs** preserve real embedded font names (`FML-Revathi`, `FML-TTRevathi`, `MLW-TTRevathi-Normal`, `ML-Revathi-Normal`, `TimesNewRomanPSMT`, `MinionPro-Regular`) using `Type1` / `TrueType` (`Ansi`).
  - **Microsoft: Print To PDF** (e.g., `Sacraments_Mal_.pdf`) flattens and anonymizes all fonts into `CIDFont+F1` through `CIDFont+F11` (`TrueType (CID); Identity-H`).
- **Impact:** Font-name detection works reliably on InDesign/PageMaker PDFs, while Microsoft Print to PDF files must fall back to content-based heuristics and the manual **Font Layout** selector.

### 1.3 Already-Unicode Malayalam PDFs
- **Observation:** Some Malayalam PDFs are already Unicode-encoded (`U+0D00–U+0D7F`) rather than legacy 8-bit ASCII (`ML-TT` / `FML-` / `MLW-`).
- **Fix:** Added `isAlreadyUnicodeMalayalam(str)` checking `/[\u0D00-\u0D7F]/`. Content-based detection is more reliable than font-name detection here because Unicode Malayalam always lives in `U+0D00–U+0D7F` regardless of font name. Matching spans bypass Stage 1 and go straight to Stage 2 while still being recorded for Hybrid PDF export.

---

## 2. Stage 1 Fixes: Legacy ASCII → Malayalam Unicode

### 2.1 Swapped `d` and `e` in `ML-TTRevathi` / `FML-Revathi`
- **Symptom:** `ko-tdm-a-e-_mÀk`-bp-sS` decoded to `സീലോമറബാർസഭയുടെ` instead of **`സീറോമലബാർസഭയുടെ`**.
- **Root Cause:** `MAP_PANCHANGAM` had `"d": "ല"` and `"e": "റ"` swapped.
- **Fix:** Updated `MAP_PANCHANGAM` to `"d": "റ"` and `"e": "ല"` (confirmed by `maps/revathi.map`).

### 2.2 Corrupted Entries in `maps/ML-TTRevathi.map`
- **Symptom:**
  - `ó` (`ന്ന`) was dropped completely: `\nóp` → `നിു` (`നിന്നു`), `sN¿póp` → `ചെയ്യുു` (`ചെയ്യുന്നു`), `BËmZn¡póp` → `ആഹ്ലാദിക്കുു` (`ആഹ്ലാദിക്കുന്നു`), `Ftó¡pw` → `എേക്കും` (`എന്നേക്കും`).
  - `ð` (`ൽ`) appended a spurious `്ര`: `kvt\l¯mð` → `സ്നേഹത്താല്‍്ര` (`സ്നേഹത്താൽ`), `I\yIbnð` → `കന്യകയില്‍്ര` (`കന്യകയിൽ`).
- **Root Cause:**
  - Line 156 of `maps/ML-TTRevathi.map` was blank (`ó=      `), overwriting our fallback `"ó": "ന്ന"`.
  - Line 160 of `maps/ML-TTRevathi.map` contained a corrupted trailing sign (`ð=ല്‍്ര`).
- **Fix:** Corrected both lines directly in `maps/ML-TTRevathi.map` (`ó=ന്ന`, `ð=ൽ`). Also updated `loadExternalMaps()` to use `fetch(url, { cache: "no-cache" })` so edits to `.map` files are never stale in the browser cache.

### 2.3 Hardcoded Prefix-Ra Hijacking `z` (`്വ`)
- **Symptom:** `kzÀ-K-¯nÂ` decoded to `സര്‍്രഗത്തില്‍` instead of **`സ്വർഗത്തിൽ`** (*svargathil*).
- **Root Cause:** `convertLegacyAsciiToUnicode()` had hardcoded checks treating `["{", "z", "}"]` as prefix-Ra (`്ര`) signs *before* consulting `ACTIVE_MAP`, even though `ML-TTRevathi.map` correctly maps `z=്വ` (subjoined Va). `BASE_SHARED_MAP` also had `"z": "്ര"`.
- **Fix:** Restricted hardcoded prefix-Ra handling strictly to `"{"` and changed `BASE_SHARED_MAP`'s fallback to `"z": "്വ"`.

### 2.4 Over-eager 2-Character Chillu Rules (`IÄ`, `Ið`, `I¬`)
- **Symptom:** `a-ln-a-IÄ\n-d-bpw` decoded to `മഹിമൿനിറയും` (*mahimaknirayum*) instead of **`മഹിമകൾനിറയും`** (*mahimakalnirayum*).
- **Root Cause:** `BASE_SHARED_MAP` contained legacy 2-char rules `"IÄ": "ൿ"`, `"Ið": "ൿ"`, and `"I¬": "ൿ"`. Because `LONG_KEYS` sorts longest-first, `"IÄ"` matched before `"I"` (`ക`) + `"Ä"` (`ൾ`), collapsing the common plural suffix **`കൾ`** (`-kal`) into chillu **`ൿ`**.
- **Fix:** Removed `"IÄ"`, `"Ið"`, and `"I¬"` from `BASE_SHARED_MAP` (they were not present in `maps/ML-TTRevathi.map`).

### 2.5 External `libindic` / Payyans `.map` Integration
- **Change:** Dynamically fetched and parsed `ML-TTRevathi.map`, `ML-TTKarthika.map`, `ML-TTAmbili.map`, `ML-TTNandini.map`, and `MLB-TTIndulekha.map` from `./maps/`, layering them over built-in fallbacks so official rules take priority while preserving rare MacRoman fallback symbols.

---

## 3. Malayalam Unicode Layout & Normalization Fixes

After Stage 1 converts a page's spans, four targeted cleanup rules normalize artifacts caused by PDF typesetting:

1. **Detached combining signs (justified text):** Rejoins Malayalam matras, virama, anusvara, visarga, and ZWJ separated from their base letter by spaces (e.g., `ദിവ ്യ` → `ദിവ്യ`).
2. **Justified single-character spacing:** Collapses runs of 3+ single spaced Malayalam letters emitted by InDesign justified paragraphs (e.g., `ര ഹ സ ്യ ങ്ങ ൾ` → `രഹസ്യങ്ങൾ`).
3. **Mid-word line breaks starting with a matra:** Joins lines where a break occurs right before a dependent vowel sign (`[\u0D3E-\u0D4D\u0D57]`), which cannot legally start a Malayalam word (e.g., `ലോകരക്ഷകന\nായി` → `ലോകരക്ഷകനായി`, `ഭക്ഷണപ\nാനീയങ്ങളായി` → `ഭക്ഷണപാനീയങ്ങളായി`).
4. **Missing spaces after punctuation:** Inserts a space when `.`, `,`, `;`, `:`, `!`, or `?` is immediately followed by a Malayalam character (e.g., `കാർമി.കർത്താവായ` → `കാർമി. കർത്താവായ`, `സമൂ.ആമ്മേൻ.` → `സമൂ. ആമ്മേൻ.`).

---

## 4. Stage 2 Fixes: Malayalam Unicode → Manglish

### 4.1 Hybrid Integration of `maps/malayalam-manglish.map`
- **Change:** Added `unescapeUnicode()` to `parsePayyansMap()` so escaped sequences like `\u0D4D\u200D` (virama + ZWJ chillu forms) decode properly.
- **Hybrid strategy:** Loaded `maps/malayalam-manglish.map` to supply expanded vowels, consonants, chillus, and longest-match conjuncts while keeping the JS engine's `LITURGICAL_OVERRIDES`, inherent `a` insertion, and word-end `്` → `u` (*samvruthokaram*).
- **Stem normalization:** Treated `ൾക്ക` as stem `lkk` when followed by a matra or virama so `ൾക്കി` outputs `lkki` rather than `lkkai`.

### 4.2 ZWJ Chillu Splitting (`തന്‍റെ` → `thanre` / `thande`)
- **Symptom:** `X-sâ` → `തന്‍റെ` (`ത` + `ന` + `്` + `\u200D` + `റ` + `െ`) transliterated as `thanre` instead of **`thante`**.
- **Root Cause:** The ZWJ chillu rule `ന\u0D4D\u200D=n` matched before `റ` was seen, leaving `റെ` to transliterate separately as `re`. In addition, `maps/malayalam-manglish.map` had inconsistent `ന്റ=nd` and `ൻ്റ=ntr` mappings.
- **Fix:** Normalized both `ന\u0D4D\u200Dറ` and `ൻ്റ` to `ന്റ` before transliteration inside `transliterateMalayalamToManglish()`, and updated `maps/malayalam-manglish.map` so `ന്റ=nt`, `ൻ്റ=nt`, and `ന\u0D4D\u200Dറ=nt`.

---

## 5. Hybrid PDF Export Fixes

- **Preserving `spans` across view switches:** Updated `parsePagesFromCombinedText()` to retain each page's `spans` array when `applyActiveViewMode()` runs.
- **WinAnsi encoding crash on ZWJ (`0x200D`):** Moved `safeText` sanitization (stripping `U+200B–U+200F`, `U+FEFF`, and non-WinAnsi characters) **before** `font.widthOfTextAtSize(safeText, drawSize)`.
- **Preserving text colors:** Extracted active fill colors from `page.getOperatorList()` (handling `save`/`restore`, `setFillRGBColor`, `setFillGray`, and `setFillCMYKColor`) so red liturgical rubrics stay red in the Hybrid PDF.
- **Adjacent white mask clipping letters (e.g., `svargatthil` showing as `svargatthi`):** Switched Hybrid PDF rendering to a **two-pass loop** per page—Pass 1 draws all white masking rectangles, and Pass 2 draws all Manglish text overlays on top so neighboring masks can never clip the end of a previous word.

---

## 6. Cross-Column Highlighting & Continuous PDF Sync

- **Unfocused `<textarea>` selection visibility:** Browsers hide native selection highlights on unfocused `<textarea>` elements. Added a lightweight backdrop highlight layer (`.hl-wrap` / `.hl-backdrop` with `<mark class="hl-mark">`) locked to `textarea.clientWidth` (matching scrollbar gutter, font weight, letter spacing, word spacing, and padding) so both columns display visible highlights simultaneously.
- **Continuous view PDF page sync:** Added a 3-column continuous view with a single active-page `<canvas>` synced to the nearest `--- Page N ---` marker in the scrolled text walls.

---

## 7. DTP Artifact: The Maltese Cross (`✠`, `U+2720`)

### What Happened in the PDF
- **Symptom:** `Ct¸mgpw Ft¸mgpw Ftó¡pw.` rendered with a stray capital **`X`** in the middle:
  - `ഇപ്പോഴുംXഎപ്പോഴും എന്നേക്കും.`
  - `ippozhumXeppozhum ennekkum.`
- **Root Cause:** In `Wingdings-Regular` (embedded in the Adobe InDesign PDF), ASCII byte **`X` (`0x58`)** is mapped to the **Maltese Cross (`✠`, `U+2720`)**. Because PDF text extraction yields the raw code point `'X'` without glyph semantics, it leaked through as a literal letter `X`.
- **Fix:** Added a check in `processPdf()` for `/wingdings/i.test(span.fontFamily)` that converts `X` → ` ✠ ` for Unicode and Manglish text output while leaving the original Wingdings span untouched in the **Hybrid PDF** so the real vector cross glyph is preserved.

### Why the Maltese Cross Is a DTP Artifact (Not a Liturgical Tradition)
- The **Maltese Cross (`✠`)** has **no historical or theological connection to the West Syriac (or East Syriac) liturgical tradition**. Traditional Syriac liturgy uses the **Syriac / Mar Thoma Cross** (a cross fleury or budded cross, often rising from a lotus base with doves/leaves in the Syro-Malabar tradition).
- Its appearance in modern printed liturgical booklets is purely a **desktop publishing (DTP) convenience artifact**: standard Windows fonts bundled with **Adobe InDesign** and **Microsoft Word** (specifically **Wingdings**) happen to include the Maltese Cross at an easy keystroke (`X`) and do *not* include the Syriac/Mar Thoma Cross. Typesetters therefore drop in the Wingdings Maltese Cross simply as a quick visual marker instructing the priest when to make the sign of the cross or indicating a liturgical pause/blessing.
