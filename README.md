# My Personal School

A self-paced school that runs inside Claude Code. Claude is the teacher; this
folder is the classroom. Every lesson is saved as a file you can re-read, and
progress is tracked per course so the teacher remembers you between sessions.

## How to use it

Open Claude Code in this folder, then:

| Command | What it does |
|---------|--------------|
| `/learn guitar pedals` | Enroll in a new course — short interview, then a syllabus built around your goal |
| `/lesson` | Teach the next lesson — you get an interactive page in your browser: self-check quizzes, click-through examples, live sliders |
| `/quiz` | Get quizzed on what you've covered; scores are tracked |
| `/review` | Get teacher feedback on your exercises and project work |
| `/progress` | See where you stand in every course and what to do today |
| `/export` | Make an interactive page for any one-off topic (no course needed), or a unit study guide |

Not sure where to pick up? Just say "let's continue" — the teacher will check
your progress and choose.

## A typical session

1. `/progress` — see where you left off
2. Paste your **results code** from last time's lesson page (the "Copy results
   for teacher" button) — your self-check scores go into your record
3. `/review` — get feedback on homework from last time
4. `/lesson` — learn the next thing; the interactive page opens in your browser
5. Work through the page: self-checks, step-through examples, exercises

## Where things live

```
courses/python/
  syllabus.md      the course plan
  progress.md      what you've done, quiz scores, weak spots
  lessons/         full written lessons — re-read anytime
  answers/         answer keys (no peeking before attempting)
  projects/        your work
```

Lesson pages remember you: checked-off exercises and quiz attempts persist in
your browser, and the **Copy results for teacher** button at the bottom of every
page sends them back to your teacher — just paste into any Claude Code session.

## Tips

- **Do the homework.** The teacher won't do it for you (by design) — hints yes,
  answers no. The struggle is where learning happens.
- Short and consistent beats long and rare. One lesson per session is plenty.
- If a course feels too fast, too slow, or boring — say so. The syllabus adapts.
