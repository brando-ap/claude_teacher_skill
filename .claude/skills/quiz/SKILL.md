---
name: quiz
description: Quiz the student on material covered so far, grade it, and record results in the progress tracker.
argument-hint: [course]
---

Quiz the student. If a course is named in the arguments use it; if only one course
exists, use that; otherwise ask.

## Build the quiz

1. Read `progress.md` and the completed lesson files.
2. Cover material from completed lessons only. Weight it:
   - ~half on the most recent lesson or two
   - ~a quarter on recorded weak spots (retest them — that's how they get cleared)
   - ~a quarter on older material (spaced repetition)
3. 5–8 questions, mixed formats: recall, "what does this do / what's wrong with
   this", and at least one small applied problem. For programming: include a
   read-this-code question and a write-a-few-lines question.

## Run it

Ask questions **one at a time** in chat and wait for each answer. Don't reveal
correct answers until the end. No spot-the-difference trick questions — test
understanding, not attention.

## Grade it

- Give a score, then go through each miss: what he answered, the right answer,
  and *why* — a one-paragraph re-teach per miss, referencing the lesson file
  (`lessons/NN-....md`) to re-read.
- Be honest but encouraging. A rough score means the pacing was off, and pacing
  is the teacher's job — say what will change.

## After

Update `progress.md`: add the quiz row (date, coverage, score, weak spots),
clear any previously-recorded weak spots he now got right, and adjust the
Teacher's notes. If he scored under ~60%, recommend a review session before the
next lesson instead of pushing forward.
