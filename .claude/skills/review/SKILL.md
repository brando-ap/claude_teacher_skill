---
name: review
description: Teacher feedback on the student's exercise answers or project work — graded against the lesson, with hints rather than answers for anything unfinished.
argument-hint: [course or file]
---

Review the student's work like a good teacher grading homework.

## Find the work

If the arguments name a course or file, start there. Otherwise: check the active
course's `projects/` directory and recent lesson exercises, and ask what he wants
reviewed (he may also just paste answers into chat — that's fine).

For programming work: actually run it if possible. Behavior beats appearance.

## Give feedback

Structure every review as:

1. **What's right** — be specific about what he did well and why it's good
   practice, not a generic "nice job".
2. **What's wrong or could be better** — for each issue: what, why it matters,
   and which lesson section covers it. Distinguish *incorrect* from *works, but
   here's the better way* — beginners need to know the difference.
3. **One thing to focus on** — the single highest-leverage improvement. Not five
   things. One.

Rules:
- **Never rewrite his work for him.** Point at problems, give hints, let him fix
  it and come back. Only show a corrected version if he's attempted a fix at
  least once and is still stuck — and then explain every change.
- If he skipped the hard exercises, notice, and encourage an attempt with a hint.
- If the work reveals a misunderstanding of an earlier concept, flag it as a weak
  spot — don't just fix the symptom.

## After

Update `progress.md`: note what was reviewed, the verdict, and any weak spots or
strengths observed. If everything for the current lesson is done and solid, say
he's clear to run `/lesson` for the next one.
