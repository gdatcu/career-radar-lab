# career-radar-lab

Interactive lessons for my Career Radar & Lab practice: QA / Test Automation, Java and AI Engineering.

**Live site:** https://gdatcu.github.io/career-radar-lab/

## Lessons

| Lesson | Track | Link |
|---|---|---|
| Virtual threads, Java 21 → 25 | Java · prepares Lab #02 | [open](https://gdatcu.github.io/career-radar-lab/lessons/java-virtual-threads/) |
| LLM evals from zero, plus the eval-gate challenge | QA · Lab #01 | [open](https://gdatcu.github.io/career-radar-lab/lessons/lab01-llm-eval-gate/) |

## Structure

```
index.html                         course home (list of lessons)
lessons/<lesson-slug>/index.html   one self-contained interactive lesson per folder
.nojekyll                          serve files as-is (no Jekyll processing)
```

Each lesson is a single static HTML file (inline CSS/JS, Google Fonts only), so it also works when opened locally.
Served by GitHub Pages from the `main` branch, root folder.

Lesson pages are public: they never contain lab solutions or private review notes.
