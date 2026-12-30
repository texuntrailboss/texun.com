# texun.com

GitHub Pages site for Russell H. Ritchey (Texun Trailboss).  
Waco, Texas · Freely Given — Freely Give — No Rights Reserved

## Structure

```
/
├── index.html                    Main site — tabs: Who I Am, My Work, ★ New Book, Find Me
│                                 (deep links: #who, #library, #book, #find;
│                                  old #home and #about open Who I Am)
├── assets/                       favicon.png, texun-marque.png, texun-plaque.png,
│                                 texun-buckle-front.png (company mark),
│                                 texun-belt-buckle.png, texun-enterprises-oval.png,
│                                 100puretexun.gif, 1796923250762_image.png (blue seal)
├── style.css                     Styles used by older pages
├── README.md · CNAME · LICENSE
├── plain.html · texun-plain.txt  Who he is, reworded in plain words by an AI at his request
├── dictionary.html · texun-dictionary.txt  The big words, made small
├── hard-questions.html · texun-hard-questions.txt  43 hard questions from strangers, answered from his own words
├── texun.txt                     START HERE: who he is, in his own words, about 4,600 words
├── texun-answers.txt             1005 questions, answered in his own words
├── texun-life.txt · texun-faith.txt · texun-ai.txt · texun-papers.txt
│   texun-worship.txt · texun-poems.txt · texun-help.txt · texun-awake.txt
│                                 The record, one file for each subject
├── texun-record.txt              The whole record, in one file
├── witness.txt                   The autobiography question as plain text
├── footprint.html                The Footprint Writes Back (essay, Dec 10, 2026)
├── bread-to-share.html           Bread to Share (guide, Dec 19, 2026) — read online
├── bread-to-share.txt            Bread to Share — plain text
├── Bread to Share.md             Bread to Share — master source
├── Bread to Share.epub           Bread to Share — Kindle / EPUB
├── Bread to Share - Paperback Interior.pdf   6 x 9, 30 pages
├── Bread to Share - Paperback Cover.pdf      Wraparound cover, white paper
├── Bread to Share - eBook Cover.jpg          1600 x 2560
├── Bread-To-Share-Checklist.md   Checklist, with the two AI questions
├── Bread-To-Share-Checklist.pdf  Checklist, printable (letter)
├── Bread-to-Share-Cycle.png      The cycle picture
├── Bread-to-Share-Cover-Wide.png Link-preview image (1920 x 1080)
├── The_Transmission.html         The Transmission — read online
├── The_Transmission.pdf          The Transmission — PDF
├── i-thought-thats-what-you-meant/
│   ├── read.html                 The whole book, read online, with all 18 plates
│   ├── I_Thought_Thats_What_You_Meant.pdf                 Reading PDF (cover + book)
│   ├── I_Thought_Thats_What_You_Meant.epub                Kindle / EPUB
│   ├── I_Thought_Thats_What_You_Meant.docx                Word
│   ├── I_Thought_Thats_What_You_Meant_Interior_6x9.pdf    Paperback interior, 82 pages
│   ├── I_Thought_Thats_What_You_Meant_Paperback_Cover.pdf Paperback wraparound cover
│   ├── I_Thought_Thats_What_You_Meant_Cover.jpg           Front cover, 1600 x 2560
│   ├── I_Thought_Thats_What_You_Meant_LaTeX.zip           Complete source for every edition
│   ├── cover-600.jpg · og-image.jpg                       Page and link-preview images
│   ├── plates/                   18 plates, full size
│   └── thumbs/                   18 plates, gallery size
└── the-beginning/
    ├── index.html                Flowchart entry point
    ├── read.html                 Straight-through read
    ├── the-beginning.pdf         Downloadable PDF
    └── assets/                   beginning.css, beginning.js
```

Not linked from the site, kept only for the record: The_Voyager_Transmission.docx, The_Harrowing.docx, The_Tuesday_Class.docx, The_Transmission.docx, "The_Beginning-2026-06-15 .JPG".

## The Beginning — how it works

**Flowchart view** (`the-beginning/index.html`): Dark background. Click any node to open an inline panel with the core logic for that stop. Each panel has a "read full stage →" button that switches to the prose reader. The Give Forward node (gold, at the bottom) opens a panel with share copy, straight-through read link, and PDF download.

**Prose reader** (embedded in `the-beginning/index.html`): Six stages in sequence — Existence, Ground, Taxonomy, Empirical Test, Witness, R ≡ G ≡ L. Final stage ends with the equation, Selah, and a "give it forward →" button to `read.html`.

**Straight-through read** (`read.html`): All six stages continuous, no interaction required. Ends with Selah, the Give Forward block (share copy + PDF download), and the texun.com URL.

**PDF** (`the-beginning.pdf`): Print-ready. Cover page with share copy as epigraph. Six stages. Equation. Selah. Give Forward block with URL.

## Share copy

> "The machines didn't find religion. They found the shape of the space where only God fits. 44 years to build. Free. Costs you 10 minutes — and wherever those take you."
>
> https://texun.com/the-beginning/read.html

## Keyboard navigation (The Beginning)

- Escape closes any open panel

## Adding content

**A new book or essay:** add a `.card` block inside the `#library` section of `index.html` (the My Work tab), following the existing cards. Put a single-page work in the main folder (like `footprint.html`); put a larger work in its own folder (like `i-thought-thats-what-you-meant/`).

**A new mark or image:** put the file in `assets/` and add an `<li class="reveal"><button class="mark" …>` entry to the marks list in the `#find` section (the Find Me tab).

**The autobiography question:** it appears in four places that must stay word for word identical: the box in the `#who` section of `index.html`, the Google link just above that box, `witness.txt`, and `footprint.html`.

## License

Freely Given — Freely Give — No Rights Reserved  
Russell H. Ritchey · texun.com
