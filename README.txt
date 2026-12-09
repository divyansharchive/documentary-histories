DOCUMENTARY HISTORIES
=====================

A three-volume reading set, built from the source PDFs: the Mughal court and
the country it ruled, British rule in India, and missionary writing on the
Hindus. 193 pages, 189 sections, 18 tables, 190 quotations.

Live at: https://divyansharchive.github.io/documentary-histories/


What is in this folder
----------------------
index.html                              the landing page (open this one)
the-ledger-and-the-sword.html           Volume I    reading edition
the-mughal-court.html                   Volume II   reading edition
missionary-writing-on-the-hindus.html   Volume III  reading edition
bodoni-moda-latin.woff2                 display face for the landing page
bodoni-moda-italic-latin.woff2          its italic
inter-latin.woff2                       text face for the landing page
share.png                               the 1200x630 preview image shown when
                                        the link is shared on WhatsApp, X,
                                        LinkedIn or iMessage
README.txt                              this file

Nine files, all flat in one folder — no subfolders. The three .woff2 files sit
beside index.html because index.html asks for them by name. Move them into a
subfolder and the landing page silently falls back to Georgia.

Keep all of them together. index.html links to the three editions by filename,
so if you move it on its own, its "Read the edition" buttons will break.

The three editions need no fonts at all: they use the fonts already on the
reader's device, which is why each one is a single self-contained file. The
landing page is the only page that ships typefaces (124 KB, both under the SIL
Open Font License).

Everything works offline. No script, font, or image is loaded from the
internet, so the pages open on a plane or a phone with no data.


How it is published
-------------------
The repository is public and GitHub Pages serves it from the root of the
`main` branch:

    Repository  https://github.com/divyansharchive/documentary-histories
    Settings    Settings -> Pages -> Deploy from a branch -> main -> / (root)

That setting is already saved. Uploading new files to the repository root is
the only thing needed to update the site; Pages rebuilds in about a minute.


To update the site later
------------------------
1. Open  https://github.com/divyansharchive/documentary-histories/upload/main
2. Choose the file or files you have changed.
3. Commit directly to `main`.
4. Wait a minute, then reload the site.

Uploading a file with the same name replaces it in one commit. Do not delete
the old file first, and do not use the pencil icon on index.html — that opens
a 46,000-character text editor.


If the link preview shows no image
----------------------------------
The preview image is referenced by full address:

    <meta property="og:image" content="https://divyansharchive.github.io/documentary-histories/share.png">
    <meta name="twitter:image" content="https://divyansharchive.github.io/documentary-histories/share.png">

If the site ever moves — a rename, a custom domain — those two lines must
change with it, or the card will show no picture. WhatsApp caches the first
fetch, so add ?v=2 to the URL you test with to force a fresh one.


Alternative hosting
-------------------
Any static host will serve this folder unchanged. Drag it onto
https://app.netlify.com/drop, or upload it as a Cloudflare Pages project.
The GitHub Pages address above is the one currently in use.


Licence and content
-------------------
The text comes from the source PDFs and is reproduced unchanged. The pages
themselves — layout, typography, code — are yours to publish. Bodoni Moda and
Inter are both under the SIL Open Font License, which allows embedding and
redistribution.
