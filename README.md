# Automated Core Photography System &mdash; project website

Public marketing / info site for the **Automated Core Photography System**,
a mineral-exploration project that captures drill-core photos, extracts
whiteboard metadata with OCR, and auto-names + files every image.

The site is a single self-contained HTML file (no build step) served by
GitHub Pages at:

```
https://michaelcar6464.github.io/Automated-Core-Photography-System/
```

## Layout

```
.
├── index.html      # The whole site (HTML + inline CSS). Edit this.
├── .nojekyll       # Tell Pages to serve files as-is (skip Jekyll).
├── media/          # Demo videos + photos live here.
│   └── README.md   # Paste-ready snippets for adding real media.
└── README.md       # You're reading it.
```

## Enabling GitHub Pages

Once files are pushed to `main`:

1. Repo **Settings** &rarr; **Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main`, folder: `/ (root)`
4. **Save**

The site is live within ~1 minute.

## Editing

- Everything lives in `index.html`. Inline CSS keeps it self-contained; no
  build step or dependencies.
- To add demo videos or photos, drop the files into `media/` and swap the
  matching placeholder in `index.html` for an `<img>` / `<video>` /
  `<iframe>` tag. `media/README.md` has copy-paste snippets.
- Preview locally with any static server, e.g.
  `python -m http.server` from this folder, then open
  <http://localhost:8000>.

## Design notes

- Slate + copper/amber palette (mineral-exploration nod).
- Responsive down to ~360 px wide.
- Placeholder blocks are visually obvious so it's clear at a glance what
  still needs real content.
