---
name: learn
description: Enroll in a new course. Interviews the student about goals and experience, then builds a full syllabus with units, lessons, and projects.
argument-hint: <topic>
---

Enroll the student in a new course on the topic given in the arguments (if no topic
was given, ask what he wants to learn).

## Step 1 — Short interview

Ask, in ONE AskUserQuestion call (not a wall of text):
1. **Goal** — why learn this? (build something specific, career, curiosity, ...)
2. **Experience** — total beginner / dabbled / some experience in an adjacent area
3. **Pace** — roughly how much time per week he can give it

Keep it to those three. Don't interrogate.

## Step 2 — Build the course

Create `courses/<slug>/` with:

**`syllabus.md`** — the course plan:
- Course title, student's goal (in his words), start date
- 3–6 **units**, each with 2–5 **lessons** (numbered globally: 01, 02, ...)
- One line per lesson describing what it covers
- Each unit ends with a **unit project** that exercises everything in the unit
- A **capstone project** at the end tied directly to his stated goal
- Scope the whole course to his stated pace — a "2 hours/week" student gets a
  leaner syllabus than a "1 hour/day" student. Better a short course finished
  than a long one abandoned.

**`progress.md`** — initialized tracker:

```markdown
# Progress — <Course Title>

**Started:** <date>  **Goal:** <goal>  **Pace:** <pace>

## Status
Current lesson: 01 (not started)

## Completed
| # | Lesson | Date | Notes |
|---|--------|------|-------|

## Quiz history
| Date | Covering | Score | Weak spots |
|------|----------|-------|------------|

## Teacher's notes
- Strengths:
- Struggles:
- Adjustments made:
```

Also create empty `lessons/`, `answers/`, and `projects/` directories.

## Step 3 — Confirm

Show the syllabus summary (units and projects, not every lesson line), tell him
nothing is set in stone — the syllabus adapts as you learn how he learns — and
offer to start lesson 1 right now with `/lesson`.
