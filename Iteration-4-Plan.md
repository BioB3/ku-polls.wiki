## Goal
The goal of this iteration is to implement the remaining functionality and prepare for a release. Automating tests is also included in this iteration.
## Milestones
1. List of polls displays all published polls sorted by date from newest to oldest.
2. Test automation is added.
3. Installation instruction document is added.
4. Code is cleaned up.
## Features
1. Display polls sorted from newest to oldest on the index page.
2. Users can remove their votes on polls they have submitted.
3. Tests are run automatically using GitHub Action.
4. Add `Installation.md` containing instructions for how to install and configure the app.
5. Use flake8 to find and fix coding issues.
6. Create data fixtures that separate the Question and Choice data from other data.
## Acceptance Criteria
1. All polls are displayed sorted by their publication date.
2. Votes are removed correctly when users remove them and are no longer counted in the results page.
3. All tests passed and a status badge is added to `README.md`.
4. The program runs successfully after following the instructions in `Installation.md`.