# Adding a note

Notes live in the `notes/` folder as standalone files. A new note only appears on the Notes page once you add a link to it in `notes/index.html`.

## Step 1: draft in `_drafts/`

Write and revise the note in `_drafts/`, which stays private. To preview a draft, run `bundle exec jekyll serve --drafts` and open `localhost:4000/notes/YYYY/MM/DD/name`, with the date and name from the draft's file name. When it is ready, move it to `notes/` and continue below.

## Step 2: create the note file

Name the file `YYYY-MM-DD-name.html`, with the date it is published, for example `2025-02-05-heterozygosity.html`. Start it with:

```yaml
---
layout: default
title: On something
---
```

`title` shows in the browser tab and in link previews.

Write the note inside `<div class="notes">`, starting with its title and date:

```html
<div class="notes">
  <h2 style="font-size:1.9em;">On something</h2>
  <p style="font-size:0.95em;">Month D, YYYY</p>
  <br>
  ...
</div>
```

Copy an existing note to start, since they all have the same structure.

## Step 3: add it to the Notes page

In `notes/index.html`, add a line for the note inside the `<div class="notes">` block, at the top, so the newest note comes first:

```html
<p><a href="YYYY-MM-DD-name" class="note-title">Note title</a> <span class="note-date"><span class="note-sep">· </span>Month D, YYYY</span></p>
```

To keep a note off the Notes page, skip this step and add `unlisted: true` under `title`. That also keeps it out of the feed (`/feed.xml`) and search results, but anyone with the link can still open it.

## Formatting

**Equations.** Use `$ ... $` for inline math. For a display equation, put it alone in a centered paragraph; punctuation right after it is fine:

```html
<p style="text-align: center; display: block;">$ \displaystyle{ f(x) = \frac{1}{x} } $,</p>
```

On phones, long equations then break at `=` or `≈` on their own.

**Links between notes.** Start the link with `/notes/`, for example `<a href="/notes/2025-02-05-heterozygosity">`.

**Figures.** For a figure with a caption:

```html
<div class="figure-container">
  <div class="figure">
    <img src="/img/your-figure.png" alt="Figure description">
  </div>
  <div class="legend">
    Caption text goes here.
  </div>
</div>
```

**Section headings.** Use `<h2>`:

```html
<h2>Section title</h2>
```

**Footnotes.** Mark each one in the text with a link to its footnote, and put the footnotes at the end of the note, each linking back:

```html
...in the text<sup id="fnref1"><a href="#fn1">1</a></sup>.

<hr style="width:25%" align="left">
<p class="footnote" id="fn1"><sup><a href="#fnref1">1</a></sup> Footnote text here.</p>
```

**Acknowledgments.** Put them just above the footnotes:

```html
<p style="font-family:'Site Serif', 'Times New Roman', Times, serif;">
  <em>Thanks to ...</em>
</p>
```
