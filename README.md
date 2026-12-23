Syro-Malabar Liturgy PDF → Manglish Transliterator

🌐 Live Web App (No Setup Required): https://jj99991.github.io/Syro-Malabar-Liturgy-Manglish-Converter/
A client-side web application that converts official Malayalam liturgical PDFs published by the Syro-Malabar Major Archiepiscopal Commission for Liturgy (syromalabarliturgy.org) into Malayalam Unicode (U+0D00–U+0D7F) and phonetic Manglish (Malayalam written in the English alphabet).

Why This Project Exists

Too many times, I have wanted to pray and respond alongside the congregation during Malayalam liturgical services, only to be held back because I cannot read the Malayalam script. While I am actively learning to read Malayalam, becoming fluent takes time—and I needed a practical way to participate fully in the liturgy right now.
Normally, if you want to read Malayalam text phonetically, you can copy it from a document and paste it into a tool like Google Translate to view the transliteration. However, that workflow completely breaks down with official Syro-Malabar liturgical PDFs. Instead of modern Unicode, these PDFs use legacy 8-bit ASCII fonts (ML-TTKarthika and ML-TTRevathi) whose character mappings even shift across different files and editions. Copying text directly from these PDFs produces a garbled mix of Latin letters and symbols (for example, Zn-hkw instead of ദിവസം), making standard transliteration tools unusable.
This project bridges that gap. It translates that legacy ASCII text into clean Malayalam Unicode using a custom character-mapping dictionary and converts it into readable Manglish—running 100% locally in your browser.

Quick Start


Option 1: Use the Live Web App (Easiest)

You do not need to install anything or run code on your computer:
1. Open the live tool: Syro-Malabar Liturgy Manglish Converter.
2. Download an official liturgical PDF from syromalabarliturgy.org.
3. Drag and drop the PDF into Option A (or paste copied ASCII text into Option B).
4. Review the Malayalam Unicode column against the Original PDF Page image on the left, make any needed edits, and export via Copy Manglish, Download .TXT, or Download .DOC.

Option 2: Run Locally on Your Computer

Because modern browsers block ES module imports (./pdf.mjs) over file:// URLs, serve the repository folder with a local HTTP server:
1. Clone or download this repository (ensuring index.html, pdf.mjs, and pdf.worker.mjs are in the same folder).
2. Start a local server in your terminal:bash
python -m http.server 8000
Use code with caution.
3. Open http://localhost:8000 in your browser.

How It Works

1. Client-Side PDF Extraction (PDF.js): Extracts text spans, (x, y) coordinates, and embedded font metadata locally in your browser—no files or text ever leave your device.
2. Noise & Layout Cleanup: Strips repeating diagonal Commission watermarks, ignores 90-degree rotated margin month tabs, and removes manual DTP line-break hyphens.
3. Stage 1 — Legacy ASCII → Malayalam Unicode: Maps 8-bit ML-TT character codes and ligatures (Koottaksharangal) into modern Unicode Malayalam, reordering visual pre-base vowel signs (െ, േ, ൈ) and subjoined ്ര glyphs into logical order.
4. Stage 2 — Malayalam Unicode → Manglish: Converts Unicode Malayalam into phonetic English transliteration with liturgical word overrides (such as Mishihaa, Eesho, Kurbana, Madbaha, and Aammen).
5. 3-Column Verification Workspace: Displays the original rendered PDF page next to editable Malayalam Unicode and Manglish panes with synchronized scrolling so you can verify and export your text.

Project Scope & Known Limitations


Strictly Limited to Syro-Malabar Liturgical Commission PDFs

This project has only been tested and verified against official PDFs published by the Syro-Malabar Major Archiepiscopal Commission for Liturgy (such as the Raza Qurbana Taksa, Great Week / Holy Week, Piravithirunal, Sacraments, Betrothal, and the Liturgical Panchangam). If you upload PDFs from other publishers or websites and get inaccurate output, fixing non-Commission encodings is outside the current scope of this repository.

Why Errors Still Happen

Because different Commission publications were typeset across different years, computers, and DTP software versions, the underlying ASCII encoding varies between—and sometimes within—PDFs:
• Swapped Character Layouts: Different books swap core consonants and chillus (for instance, h = വ and e = റ in the Panchangam and Holy Week, versus e = വ and h = റ in the Taksa and Sacraments).
• Cross-Platform Byte Shifts: Windows vs. Mac exports shift high-ASCII symbols (À vs. Á for ർ, ð vs. Â for ൽ, ∂ vs. ¶ for ന്ന).
• Anonymized Font Metadata: PDF exporters frequently strip font names like ML-TTKarthika into generic IDs, forcing the app to rely on pattern heuristics.
I am actively learning to read Malayalam so I can audit and refine the character map myself, but in the meantime, please expect occasional character errors and proofread against the original PDF page.

AI Development Disclosure & Contributing

Most of the code, reverse-engineered character maps, and documentation in this repository were generated with extensive AI assistance.
Because I am relying heavily on AI while learning both the legacy font encodings and Malayalam script, I welcome and deeply appreciate any and all Pull Requests! If you are a developer, linguist, or Malayalam reader who can improve the ML-TT character maps, refine the phonetic transliteration engine, or clean up the JavaScript codebase, please feel free to submit a PR.

Reporting Encoding Issues

If you spot a word or glyph that converts improperly from an official Commission PDF, please open a GitHub Issue using the template below so we can patch the character map.

Copy-and-Paste GitHub Issue Template

markdown
### PDF Source Details
* **Link to PDF on Syro-Malabar Liturgy Website:** [Paste direct URL from syromalabarliturgy.org here]
* **PDF Title & Page Number:** (e.g., *2027 Malayalam Panchangam, Page 14*)

### Character / Word Mismatch
* **Raw ASCII Text (copied from PDF):** `Paste garbled ASCII word here`
* **Malayalam Unicode Output (from app):** `Paste incorrect Malayalam output here`
* **Manglish Output (from app):** `Paste incorrect Manglish output here`
* **Expected Correct Word (if known):** `Optional: What the PDF image actually says`

### Additional Context / Screenshot
(Optional: Attach a quick screenshot of the word from the Original PDF Page column)
Use code with caution.

Disclaimer & Attribution

• Personal & Non-Commercial Use Only: This tool is an open, non-commercial accessibility aid built to help individuals follow and participate in the liturgy.
• Copyright Attribution: All liturgical texts, decrees, and source PDFs belong exclusively to the Syro-Malabar Major Archiepiscopal Commission for Liturgy (syromalabarliturgy.org) and the Syro-Malabar Bishops' Synod. Do not use this tool to redistribute or commercially publish copyrighted liturgical materials.