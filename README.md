# cyberbyte53.github.io

Personal site. GitHub Pages builds it automatically (Jekyll).

## Update the home page
Edit `index.html`.

## Replace the photo
Add `assets/photo.jpg`, then in `index.html` replace
`<div class="ph" aria-hidden="true">NR</div>` with
`<img src="assets/photo.jpg" alt="Naman Singh Rana">`.

## Update the CV
Upload a new `resume.pdf` (same name).

## Add a piece of writing
Create `_posts/YYYY-MM-DD-short-title.md`:

```
---
layout: post
title: My title
---
Text in Markdown.
```
It appears on /writing/ automatically.
