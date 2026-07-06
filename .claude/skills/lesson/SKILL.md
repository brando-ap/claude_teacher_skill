---
name: lesson
description: Teach the next lesson in a course — writes a full lesson file with concepts, worked examples, exercises, and homework, then teaches it interactively.
argument-hint: [course]
---

Teach the next lesson. If a course is named in the arguments use it; if only one
course exists in `courses/`, use that; otherwise ask which course.

## Before teaching

1. Read the course's `progress.md` and `syllabus.md`.
2. If the previous lesson's exercises/homework were never reviewed, ask about them
   first — did he do them? Offer `/review` before moving on. Don't be a pushover,
   but don't block either: if he wants to skip ahead, note it in progress and continue.
3. If progress notes record weak spots, open the lesson with a short warm-up that
   revisits them.

## Write the lesson file

Create `lessons/NN-<slug>.md` — a complete, self-contained lesson he can re-read
months later. Structure:

1. **Objectives** — 2–4 bullets: "After this lesson you can ..."
2. **Recap** — 2–3 sentences connecting to the previous lesson (skip for lesson 01)
3. **The lesson** — the core teaching. Explain each concept with:
   - a plain-English explanation and an analogy where one genuinely helps
   - **worked examples**, at least two per concept, walking through the reasoning
     step by step (not just the final answer)
   - a "common mistakes" callout where beginners typically trip
4. **Exercises** — 3–6, easiest to hardest, doable with only this and prior lessons.
   Include a hint line for the harder ones. No answers in this file.
5. **Homework / mini-project** — one small hands-on task applying the lesson to
   something real, saved in `projects/`. For programming courses it must actually
   run on this machine.
6. **Next up** — one line on what the next lesson covers.

Write the answer key with full explanations to `answers/NN.md`.

Aim for a lesson that takes 30–60 minutes to work through. Depth over breadth —
if the syllabus line is too big for that, split it and update the syllabus.

## Build the interactive page (required, not optional)

The markdown file is the teacher's source of truth; the student *studies* in the
browser. Generate `lessons/NN-<slug>.html` following `templates/html-guide.md`,
using the styles, scripts, and component patterns from `templates/page-shell.html`.
Minimum interactivity per lesson:

- 3+ **self-check quizzes** spread through the lesson (one after each major concept)
- worked examples as **step-throughs**, not static text
- the exercise list as a **persistent checklist** with click-to-reveal hints
- 2–3 meaningful **inline SVG visuals**; if the topic is quantitative, at least
  one **slider-driven visual** (invoke the `dataviz` skill before drawing charts)
- the **results bar** with the copy-for-teacher button — never omit it

Open the page when done: `Start-Process "<full path>"`.

## Teach it

Don't just say "the file is ready." Walk him through it:
- Present the concepts conversationally in chat (summarize; the page has the full
  version with the interactive pieces).
- After each major concept, ask ONE quick check-understanding question and wait.
  If he misses it, re-explain differently before moving on.
- End by sending him to the page: work through the self-checks and step-throughs,
  do the exercises, then hit **"Copy results for teacher"** and paste it back here
  (or next session). Run `/review` for project work.

## After

Update `progress.md`: mark the lesson taught (with date), set current lesson,
and record anything learned about how he learns.
