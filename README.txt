DOCUMENTARY HISTORIES — how to put this online
==============================================

What is in this folder
----------------------
index.html                              the landing page (open this one)
the-ledger-and-the-sword.html           Volume I   reading edition
the-mughal-court.html                   Volume II  reading edition
missionary-writing-on-the-hindus.html   Volume III reading edition
share.png                               the 1200x630 preview image used when
                                        the link is shared on WhatsApp, X,
                                        LinkedIn, Slack or iMessage
README.txt                              this file

Keep all five files together in one folder. The landing page links to the
three editions by filename, so if you move index.html on its own, its
"Read the edition" buttons will break.

Everything works offline: no fonts, scripts or images are loaded from the
internet, so the pages open on a plane or a phone with no data.


Option 1 — Netlify Drop (about two minutes, no software)
--------------------------------------------------------
1. Go to  https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You get a live address straight away, something like
   https://calm-otter-1a2b3c.netlify.app
4. Sign in (free) if you want to keep it, rename it, or point a domain at it.

To update later, drag the folder again — it replaces the old version.


Option 2 — GitHub Pages (free, permanent, your own address)
-----------------------------------------------------------
1. Create a repository on GitHub, for example  documentary-histories.
2. Upload these five files to the root of the repository.
3. Settings  ->  Pages  ->  Source: "Deploy from a branch",
   Branch: main,  Folder: / (root).  Save.
4. After a minute the site is live at
   https://YOUR-USERNAME.github.io/documentary-histories/

That address is stable and free forever, and it is the one to print on
anything you hand out.


Option 3 — Cloudflare Pages (free, fast, custom domain)
-------------------------------------------------------
1. Go to  https://pages.cloudflare.com  and sign in.
2. "Create a project" -> "Direct upload" -> drag this folder in.
3. You get a *.pages.dev address, and you can attach your own domain free.


One line to change after hosting
--------------------------------
The preview image is referenced as a relative path (share.png). Some social
networks only accept a full address. Once the site has a URL, open
index.html in a text editor, find these two lines near the top

    <meta property="og:image" content="share.png">
    <meta name="twitter:image" content="share.png">

and change them to the full address, for example

    <meta property="og:image" content="https://your-site.netlify.app/share.png">

Save, re-upload, and link previews will show the card.


Sharing it without a website
----------------------------
If you would rather not host anything, zip this folder and send the zip, or
send index.html plus the three edition files together. The reader opens
index.html and everything works, offline, with no install.


Licence and content
-------------------
The text in the three editions comes from your source PDFs and is
reproduced unchanged. The pages themselves — layout, typography, code —
are yours to publish. The two typefaces are Bodoni Moda and Inter, both
under the SIL Open Font License, which allows embedding and redistribution.
