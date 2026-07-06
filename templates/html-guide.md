# Interactive lesson page guide

How to build the HTML pages for this school. Applies to `/lesson` pages and
`/export` one-offs alike. `templates/page-shell.html` is the living component
library — copy its `<style>` and `<script>` blocks verbatim into every page, then
build the content out of its components. Don't restyle per page; consistency is
the point. If a page needs a new component, add it to the shell first so every
future page gets it.

## Non-negotiables

- **Self-contained**: one file, works offline. All CSS/JS inline, diagrams are
  inline SVG, no CDN links, no external images or fonts.
- **Interactive over static**: the reader should *do* something every screenful —
  answer a self-check, click through a worked example, move a slider, flip a card.
  If two consecutive sections are pure prose, one of them probably wants a component.
- **Results bar present** on every lesson page (the sticky footer with
  "Copy results for teacher"). This is how browser work flows back into
  `progress.md` — a page without it is a dead end.
- **No answers on the page.** Hints via `<details>`, yes. Answer keys stay in
  `answers/`.

## Choosing components

| Content | Component |
|---|---|
| Concept just taught | self-check quiz (`.quiz`) right after it |
| Worked example | step-through (`.steps`), one reasoning move per step |
| Vocabulary / definitions | flip cards (`.cards`) |
| Quantitative relationship | slider-driven SVG (`.viz`) — reader moves it, sees the effect |
| Process / flow / structure | static inline SVG diagram, labeled |
| Comparison / tradeoff | side-by-side panels or a small matrix |
| Warnings | `.callout.mistake`; central ideas: `.callout.key` |
| Exercises | persistent checklist (`.check`) + `<details class="hint">` per hard one |

For any real *chart* (data, quantities, distributions), invoke the `dataviz`
skill before drawing. Plain labeled diagrams don't need it.

Write quiz feedback (`data-x`) as a one-sentence re-teach, not "wrong". Wrong
options should be *plausible* wrongs — the actual mistakes a beginner makes.

## Visual quality bar

Ask per concept: "what would a good teacher draw on the whiteboard?" Draw that.
2–3 meaningful visuals minimum per lesson; zero decorative ones. Every SVG gets
a `role="img"` and `aria-label`.

## Results loop

The copy button produces a line starting with `SCHOOL-RESULTS ` followed by JSON:
which self-checks were answered, how many were right on the first try (per-question
detail included), and which exercises were checked off. When the student pastes
one of these into chat, in any session: parse it, react like a teacher (call out
what he aced, briefly re-teach what took retries), and record it in that course's
`progress.md` — first-try misses are weak-spot candidates for the next `/quiz`.
