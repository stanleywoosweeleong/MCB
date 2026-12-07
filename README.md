# KokoLab

An installable, offline-first web app (PWA) that turns the Malaysian Cocoa Board's booklet
*From Lab to Market: R&D Products and Technologies* into an interactive pocket guide.

**Unofficial companion app.** Product text and photos come from the Board's booklet;
industry figures come from [koko.gov.my](https://www.koko.gov.my/); the journal index comes from [mcj.koko.gov.my](https://mcj.koko.gov.my/). It is not published by the Board.

## What is inside

- **42 products** in three collections (cocoa farming, personal care, food and beverages) with search, filters, saved items and sharing
- **Journal library**: 160 papers from the Malaysian Cocoa Journal (Volumes 11 to 18, 2019 to 2026) with search, year and topic filters,
  a reading list, copy-citation, and links from each product to the research behind it. Abstracts work offline; full papers open on mcj.koko.gov.my
- **Cocoa passport** that fills up as products are opened, plus a "Surprise me" button
- **Quiz** with six random questions per round (four from the booklet, two from the journal), with retry and in-place details
- **Industry in numbers**: production, grindings, planted area, exports and a bean price snapshot
- **MCB portals and apps**: one-tap links to eight official sites (koko.gov.my, the journal, CROPED, E-Cocoa, germplasm database, CocoaSafe, KOKO Duniaku, ASEAN Cocoa Club) and the AT-IPM CACAO app on Google Play
- **About the Board** and a tap-to-call **directory** of 14 offices and research centres
- **English, Bahasa Melayu and 中文 (Simplified Chinese)**, chosen on first launch and remembered
- **Share KokoLab**: a QR code for the app link (works offline), plus Share via WhatsApp and Copy link, from the header button or the More tab
- Works offline, follows the phone's light or dark theme, and updates itself

## Run it

No build step. Serve the folder with any static server:

    python3 -m http.server 8000

Then open http://localhost:8000. To publish, enable GitHub Pages for the branch (Settings → Pages).

## Updating

Just push. There is no version number to bump. Installed copies open instantly from their saved
files, check for changes in the background, and show a "new version is ready" bar when the page,
a script or the stylesheet has changed. GitHub Pages takes a minute or two to publish.

| File | What it holds |
|---|---|
| `data.js` | Products, quiz, statistics, offices |
| `zh.js` | Chinese text for the interface and all content |
| `journal.js` | Journal index. Generated, do not edit by hand |
| `tools/update-journal.py` | Rebuilds `journal.js` from mcj.koko.gov.my |
| `app.js` | Screens, navigation, interface text in both languages |
| `styles.css` | Look and feel |
| `qrcode.js` | QR code generator for the share dialog ([qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase, MIT licence). Third-party, do not edit |
| `sw.js` | Offline cache. **Add any new image to its `SHELL` list**. A replaced picture reaches installed copies within a day |

## Refreshing the journal

When a new volume is published, run `python3 tools/update-journal.py` and push. It reads every article page on
mcj.koko.gov.my (slowly, to be gentle on the server) and rewrites `journal.js`. No PDFs are copied.
If any page cannot be downloaded the tool stops and leaves `journal.js` untouched, and it refuses to write a result
with fewer papers than before unless you add `--force`.

## Sharing an address with other apps

This app lives beside other apps on the same GitHub Pages address, so two things must stay unique to it:

- The manifest `id` is `/MCB/`. Do not change it to `./`: an `id` is resolved against the site root, not the app's folder,
  so `./` would give every app on the address the same identity and Chrome would treat them as one installed app.
- Cache names start with `kokolab-`, and the service worker only ever deletes caches with that prefix.

## Content notes

- Journal abstracts and papers are the copyright of the Malaysian Cocoa Journal and their authors. The journal's copyright page
  asks for written permission from the MCJ Editor before reproduction, so get that before releasing the app publicly.
- Journal titles are shown in sentence case (the site lists them in capitals); a few scientific names or acronyms may be mis-cased.

- The Malay and Chinese texts are unofficial translations and should be reviewed by native speakers.
  Journal papers stay in English, the language they are published in.
- Statistics were read from koko.gov.my on 27 November 2026; bean prices are the list dated 26 November 2026.
  Update `STATS` in `data.js` when new figures are published.
- The Anton typeface is used under the SIL Open Font License.
