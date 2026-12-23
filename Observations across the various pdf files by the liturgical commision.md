# Syro-Malabar Liturgy PDF → Manglish Transliterator

## Project Overview

This web application is a client-side tool designed to convert official liturgical PDFs published by the **Syro-Malabar Major Archiepiscopal Commission for Liturgy** from legacy ASCII-encoded Malayalam into modern **Malayalam Unicode (`U+0D00`–`U+0D7F`)** and phonetic **Manglish** (Malayalam written in the English alphabet).

The project helps parishes, choirs, altar servers, and congregation members who want to read, sing, or follow Syro-Malabar prayers and hymns phonetically without needing to read Malayalam script or manually retype hundreds of pages.

---

## How the Syro-Malabar Commission for Liturgy Produces These PDFs

Auditing the decrees, colophons, embedded font tables, and page layouts across official publications (*Panchangam*, *Raza Qurbana Taksa*, *Great Week / Holy Week 2025*, *Sacraments*, *Betrothal*, and *Anaphora of Mar Nestorius*) reveals a three-stage canonical and desktop-publishing workflow:

### 1. Canonical & Theological Drafting
* **Synodal Deliberation:** Draft liturgical texts are prepared by the Commission for Liturgy and reviewed across sessions of the Synod of Bishops of the Syro-Malabar Church (for example, the 2025 Holy Week updates were approved in Session I of the XXXIII Synod in January 2025) [0.8.3].
* **Vatican *Recognitio*:** Major liturgical books (*Raza Qurbana Taksa*, *Sacraments*, *Betrothal*, *Mar Nestorius*) are submitted to the Congregation (Dicastery) for the Oriental Churches in Rome for formal *recognitio* under Canon 657 §1 CCEO [0.8.34, 0.8.45, 0.8.49, 0.8.52].
* **Major Archiepiscopal Promulgation:** Once approved, the Major Archbishop issues a signed *Decree* and *Imprimatur* from the Major Archiepiscopal Curia at Mount St. Thomas, Kakkanad, assigning a Protocol Number (`Prot. No.`) and an effective date that abrogates prior editions [0.8.1, 0.8.36].
* **Ripple-Effect Revisions:** When a core *editio typica* is updated—such as the revised *Raza Qurbana Taksa* (2021) or *Liturgy of the Hours* (2023)—seasonal texts like Christmas and Holy Week are revised to incorporate the updated prayers and hymns [0.8.3].

### 2. Legacy Desktop Publishing (DTP) & Pre-Press
* **Non-Unicode ASCII Fonts:** Rather than modern Unicode Malayalam fonts, the Secretariat's DTP workstations compose Malayalam using legacy 8-bit `ML-TT` TrueType fonts—primarily **ML-TTKarthika** and **ML-TTRevathi**—via ISM/GIST keyboard utilities.
* **Manual Line-Break Hyphenation:** Because liturgical books and the *Panchangam* use narrow, pocket-sized columns, typesetters manually insert ASCII hyphens (`-`) inside words at line breaks (`A-£-c-§-fp-sSbpw`) to control column justification [0.8.24].
* **Bilingual & Rubrical Styling:** English decrees and rubrics are set in standard Latin fonts (such as Times or Garamond), while Malayalam prayers, rubrics, and speaker abbreviations (`കാർമി.`, `സമൂ.`) are formatted with bold weights, size shifts, and two-color print plates (black text with magenta/red rubrics and cross emblems) [0.8.4, 0.8.29].

### 3. Printing, Watermarking & Digital Distribution
* **Regional Print Houses:** Camera-ready files are printed at specialized presses in Kerala, including **St. Joseph's Press (Trivandrum)**, **St. Joseph Orphanage Press (Changanacherry)**, **Alwaye Press (Aluva)**, and **Don Bosco IGACT (Kochi)** [0.8.1, 0.8.29, 0.8.45].
* **Digital Watermarking:** Before PDFs are published online, diagonal repeating vector/text watermarks (`SYRO MALABAR COMMISSION FOR LITURGY`) and the Commission emblem are stamped across pages to prevent unauthorized commercial reprinting [0.8.1, 0.8.16].
* **Modular Editions:** For complex seasonal books like Great Week (Holy Week), two editions are exported from the same master layout—one *with* the Liturgy of the Hours (`yamaprarthanakal`) and one *without* them [0.8.1, 0.8.9].

---

## How the Web App Works

1. **Client-Side PDF Extraction (`pdf.mjs`):** Runs locally in the browser without uploading files to any external server. It extracts text spans along with their `(x, y)` coordinates, rotation transforms, and embedded font metadata.
2. **Layout & Noise Filtering:** Automatically strips repeating Commission watermarks, filters out 90-degree rotated margin month tabs (found in the *Panchangam*), and removes manual DTP soft hyphens.
3. **Stage 1 — Legacy ASCII to Malayalam Unicode:** Maps 8-bit `ML-TT` character codes and multi-character ligatures (`Koottaksharangal`) into Unicode Malayalam, reordering visual pre-base vowel signs (`െ`, `േ`, `ൈ`) and subjoined `്ര` signs into logical Unicode order.
4. **Stage 2 — Malayalam Unicode to Phonetic Manglish:** Converts Unicode Malayalam into readable English phonetics with liturgical overrides (e.g., *Mishihaa*, *Eesho*, *Kurbana*, *Madbaha*, *Aammen*).
5. **3-Column Verification Workspace:** Displays the original rendered PDF page alongside editable Malayalam Unicode and Manglish textareas with synchronized scrolling so users can proofread and export `.TXT` or `.DOC` files.

---

## Why This Remains an Unreliable Solution (Encoding Limitations)

While this tool significantly reduces manual typing, **automated extraction from legacy `ML-TT` PDFs is inherently fragile and cannot guarantee 100% accuracy** without human proofreading. Users should understand the technical reasons why errors still occur:

### 1. Conflicting Character Maps Across Font Editions
The Commission's PDFs do not use a single standardized ASCII layout. Different publications—and sometimes different sections within the *same* PDF—swap core consonants and chillus:
* **Layout A (*Panchangam*, *Holy Week 2025*):** Maps ASCII `h` → **വ** (*va*) and `e` → **റ** (*ra*), so `Zn-hkw` renders as **ദിവസം** (*divasam*).
* **Layout B (*Raza Taksa*, *Sacraments*, *Betrothal*):** Maps ASCII `e` → **വ** (*va*) and `h` → **റ** (*ra*), so `Znhkw` renders as **ദിവസം** (*divasam*).
* **Swapped Chillus & Ligatures:** Depending on the workstation and OS codepage (Windows-1252 vs. MacRoman) used to export the PDF, the same Malayalam glyph can appear under completely different character codes (e.g., `À` vs. `Á` for **ർ**, `ð` vs. `Â` for **ൽ**, `∂` vs. `¶` for **ന്ന**, and `≠` vs. `­` for **ണ്ട**).

### 2. Obfuscated Embedded Font Names in PDFs
When DTP software exports a PDF, it frequently strips human-readable font names like `ML-TTKarthika` or `ML-TTRevathi` and replaces them with generic internal subset IDs (such as `g_d0_f2` or `ABCDEF+TT14`). When font names are anonymized, the converter must rely on character-frequency heuristics to guess which mapping table applies—which can fail on short lines or mixed-font paragraphs.

### 3. Visual-Order vs. Logical-Order Reordering Traps
Legacy 8-bit fonts store glyphs in **visual left-to-right print order** rather than phonetic order:
* Pre-base vowel signs (`െ`, `േ`, `ൈ`) and pre-base `്ര` glyphs are typed *before* the consonant in ASCII, but must appear *after* the entire consonant cluster in Unicode.
* Complex stacked conjuncts (`ക്ഷ്മ`, `ന്ത്ര`, `സ്ത്ര`) or split vowel combinations (`ൊ` = `െ` + `ാ`, `ോ` = `േ` + `ാ`) can misalign if a PDF splits a single word across two separate text-positioning spans.

### 4. Ambiguous Hyphens (Soft Hyphens vs. Real Punctuation)
Because typesetters used standard ASCII minus signs (`-`) for line-break word wrapping, removing soft hyphens automatically can occasionally merge words that were meant to remain hyphenated, or leave stray hyphens behind when a line break occurs inside a multi-part conjunct.

### 5. Corrupted `ToUnicode` CMap Tables
Some PDFs contain incomplete or corrupted internal `ToUnicode` mapping tables generated by older PDF creators. When PDF.js reads those streams, certain glyphs may extract as missing boxes (`□`), MacRoman math symbols (`∂`, `≠`, `∞`, `≥`), or overlapping watermark fragments.

---

## Recommended Workflow for Users
Treat the output of this app as a **high-speed first draft** rather than a final print-ready text:
1. Keep **Page-by-Page View** and **Show Original PDF Page** enabled.
2. Proofread the **Malayalam Unicode** column against the original PDF page image on the left.
3. Fix any swapped letters directly in the Malayalam box and click **Re-transliterate Page →** to regenerate accurate Manglish before exporting.
