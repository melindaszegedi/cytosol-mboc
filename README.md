# Cytosol: a Molecular Biology of the Cell training ground

A single-page study platform for the MSc *Molecular Biology of the Cell* resit (6 January 2027),
covering all twenty-one lecture topics across the three weeks of the course.

**Open `index.html` in any browser.** No server, no build step, no internet needed.

## What it does

- **First time: the slides** — a guided walk across the actual lecture decks, block by block.
  Read 3–8 slides, close the file, pause, then write down everything you remember against a
  ten-minute clock. Only then does the checklist appear. Anything you fail to recall becomes a
  recall card, due the same day.
- **The story** — each topic rebuilt as a sequence of questions, with a full-credit answer to
  compare your own against.
- **Recall** — 359 spaced-repetition cards (SM-2-lite: again / hard / good / easy).
- **Name it, Order, True or false** — terminology, mechanism sequences, and the claims that are
  commonly misremembered.
- **Write** — 53 exam-style written questions, 31 of them from the course tutorials, each with a
  mark scheme and a model answer.
- A 21-stop map of the cell, a three-week plan at two topics a day, and a progress page showing
  which topics are solid and which are not.

## Progress

Progress is stored in the browser's own **IndexedDB** database, on the machine you study on.
Nothing is sent anywhere. On the Progress page there are **Export** and **Restore** buttons so
you can carry progress between machines, or keep a backup before clearing site data.

## Written answers

In this standalone build, written answers are marked by ticking the mark scheme yourself, point
by point, with the model answer one click away.

## Layout

Everything is inlined into `index.html` — markup, styles, 32 generated SVG figures, content and
engine — so the file works from `file://` as happily as from a web server.
