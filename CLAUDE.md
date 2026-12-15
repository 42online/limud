# לומדים למבחן

Personal project, not a 42 job: no client and no credits. Study sites for two kids, Itamar and Netta. The parent sends a test's material and says which kid it's for, and Claude builds a study page with games.

## Where it lives
- Repository: `42online/limud` on GitHub, served on GitHub Pages from `main` (root).
- Site: https://42online.github.io/limud/
- `index.html`: choose a kid.
- `itamar/index.html`, `neta/index.html`: each kid's list of tests. The `TESTS` array at the bottom of the file, closest test at the top.
- `<kid>/<test>/index.html`: one page per test. Folder name in English (`naso`, `fractions`).

## Adding a test
1. Copy the template from `itamar/naso/index.html` into `<kid>/<new-test>/index.html`.
2. Replace only the content: `T` (topics and cards), `M` (multiple choice), `F` (true or false), `P` (matching pairs), `O` (ordering), and `V` plus the Birkat Kohanim game if there's nothing to memorize (remove the `bk` game from `GAMES`).
3. Change `KEY` to a new key (`<test>-study-v1`), the title, the `claude:search` text, and the hello line and the link back to the kid's page.
4. Add a line to the kid's `TESTS` with the same `key` and `total` = number of topics.
5. Test in the browser on a phone (375px), then `git push`. Pages updates within about a minute.

## Content rules
- When the teacher sends a sheet with answers: the page holds only the sheet's questions and answers, in its wording. Not adding answers of our own, and the quiz and games ask only about what's in the answers.
- The teacher's answers as written (typo fixes only). An answer missing from the material and added from the source gets flagged to the parent in chat, not on the page.
- Progress is stored in the browser's localStorage, on each device separately.
- Every page has `noindex` so it won't show up in searches.

## Notes
- Abita (abita.co.il) has summaries by chapter, but it explicitly forbids copying or storing its content. Don't take text from there. Write from the verses themselves (Sefaria API, public domain).
- Netta's page is in feminine forms (msg, "כמה תספיקי", "מוכנה"). When copying a template between the kids, switch the forms.
- The drawing at the top of the page is cropped on a phone (slice): keep the important parts between x=200 and x=600 out of 800.

## Done
- 13.12.26: Netta, Joshua chapters 3 to 5, 3rd grade (religious state school). Content written from the verses, 5 topics. The memorization game holds three verses (3:5, 4:6, 5:15).
- 13.12.26: Itamar, Parashat Naso, chapters 5 to 7. Questions 1 to 13 from the teacher.
- 15.12.26: The teacher sent the rest of the answers by email (a docx in the parent's personal Gmail). Questions 14 to 22 replaced with the teacher's wording, plus matching questions and games. Question 1a (the leading words) is still my own: there is no answer in the file.
- 15.12.26: At the parent's request, Itamar's Naso test holds only the questions and answers from the teacher's sheet, in its wording. Question 1a (no answer on the sheet) and quiz items that aren't from the sheet were removed. The only exception: the text of Birkat Kohanim, because question 16 asks to memorize it.
