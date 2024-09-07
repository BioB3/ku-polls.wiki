## Goal
The goal of this iteration is to add authentication to the polls. Only authenticated visitors(users) are allowed to vote on poll questions. They receive one vote per poll question that can be viewed and modified as long as the poll question is available for voting. Results pages are available to all visitors.
## Milestones
1. A navigation bar with login and logout buttons is added.
2. Users can vote but visitors cannot.
3. Redirect visitors to the login page when they attempt to vote.
4. Display the previously selected choice when a user revisits a poll question they've already voted on.
## Features
1. A visitor must authenticate in order to submit a vote or change his/her vote(s).
2. An authenticated user gets only 1 vote per poll.
3. A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
4. If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected.
5. A message is shown on the results page after the user submits a vote.
6. Navigation links for “Login” and “Logout” are added and shown on all pages.
7. Add logging for important events such as login, logout, and failed login.
## Acceptance Criteria
1. A visitor can login and logout.
2. Visitors are redirected correctly when they attempt to vote.
3. Votes are limited to 1 per poll question for users but they can be modified.
4. An appropriate message is shown every time a user submits/changes their vote.