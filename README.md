# Practice Hub

Exam practice quizzes, organized by course. Served with GitHub Pages at https://ecyang.com/practice-hub/ and linked from the Teleporter button on https://ecyang.com.

## Layout

```
index.html              hub: list of courses
stylesheet.css          shared styles (match the main site)
bio111/
  index.html            BIO 111: list of exam quizzes
  exam-4/index.html     Exam 4 practice quiz (Ch 8–10)
  lab-final/index.html  Final lab practical practice (station-style, drawn figures)
  final/index.html      Final exam practice quiz (cumulative, Ch 1–10)
chm151/
  index.html            CHM 151: list of exam quizzes
  exam-3/index.html     Exam 3 practice quiz (Ch 6–9)
  final/index.html      Final exam practice (cumulative, Ch 1–9, with a practice exam mode)
mat271/
  index.html            MAT 271: list of exam quizzes
  exam-4/index.html     Exam 4 practice quiz (Ch 4–6, typed math answers)
spa111/
  index.html            SPA 111: list of exam quizzes
  final/index.html      Final written exam practice (Lecciones 1–5)
```

## Adding a new exam

1. Make a folder under the course, e.g. `bio111/exam-5/`, and put the quiz's `index.html` in it.
2. Add a line for it to the list in `bio111/index.html`.

## Adding a new course

1. Copy the `bio111/` folder to a new folder, e.g. `chm151/`, and change its title and exam list.
2. Add a line for it in the top-level `index.html`, under its subject heading (e.g. Biology). For a new subject, copy an existing heading and its list.
