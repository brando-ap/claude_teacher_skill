---
name: export
description: Build an interactive HTML page for a one-off topic, or rebuild a lesson's page — self-checks, step-throughs, sliders, and diagrams, openable in any browser.
argument-hint: [topic, lesson number, or course]
---

Build (or rebuild) an interactive study page. Since `/lesson` now generates each
lesson's page automatically, this command is mainly for:

- **One-off topics** — `/export how DNS works` generates fresh lesson content
  (same structure as a `/lesson` file) and builds a page for it, no course needed.
  Save to `exports/<topic-slug>.html` at the project root.
- **Rebuilding** — a lesson file changed, the shell gained new components, or a
  lesson predates the interactive system. Regenerate `lessons/NN-<slug>.html`.
- **Unit study guides** — `/export python unit 2` merges a unit's lessons into one
  review page, self-checks drawn from across the unit. Save alongside the lessons.

## How

Follow `templates/html-guide.md`, building from the components in
`templates/page-shell.html`. Everything there applies: self-contained file,
interactive-over-static, results bar, hints-not-answers, dataviz skill before
any chart.

For one-off topics with no course behind them, keep the results bar anyway —
if he pastes results back, react like a teacher even though there's no
`progress.md` to update.

## After

Open it: `Start-Process "<full path to the html file>"`. Pages are generated
artifacts — never hand-edit the HTML; change the source lesson (or the shell)
and re-export.
