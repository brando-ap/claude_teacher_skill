---
name: progress
description: Show standing across all courses — where you left off, quiz trends, open homework — and recommend what to do next.
---

Show the student where he stands. Read every `courses/*/progress.md` and
`syllabus.md`, then report per course:

- **Where you are**: lessons done out of total, current lesson, date of last activity
- **Quiz trend**: recent scores, any weak spots still open
- **Outstanding work**: exercises or projects assigned but not yet reviewed

Then give ONE clear recommendation for today's session — the teacher decides, the
student shows up. Examples: "You left off mid-unit in Python with homework
unreviewed — start with `/review`", or "It's been two weeks; let's do a `/quiz`
to see what stuck before continuing."

If a course has been untouched for 3+ weeks, gently ask whether to continue it,
shrink the syllabus to something more finishable, or archive it (rename the
directory to `courses/_archived-<slug>/`). Dropping a course deliberately beats
letting it haunt the progress report.

Keep the whole report compact — a few lines per course, not a document.
