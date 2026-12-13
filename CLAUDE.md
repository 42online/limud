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
- The teacher's answers as written (typo fixes only). An answer missing from the material and added from the source gets flagged to the parent in chat, not on the page.
- Progress is stored in the browser's localStorage, on each device separately.
- Every page has `noindex` so it won't show up in searches.

## Done
- 13.12.26: Itamar, Parashat Naso, chapters 5 to 7. Questions 1 to 13 from the teacher. Question 1a and 15 to 22 added from the verses and Rashi, waiting for the parent's check.
