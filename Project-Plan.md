# KU Polls Project Plan

## Statement of Work

The project will produce a web application for conducting polls and surveys that satisfies 
the requirements as specified in [[Requirements]].  The application will be written in Python and runnable
on Windows, Linux, or MacOS hosts containing the required software.

## Development Process

The development will use an iterative process with 4 iterations. Each iteration has a length of one week starting on Monday and ending on Sunday.

## Project Documents

Project documents and technical documents are stored in the project wiki on GitHub.

Project documents include:
- [[Project Plan]]
- [[Requirements]]
- [Vision and Scope](https://github.com/BioB3/ku-polls/wiki/Vison-and-Scope) statement 
- Iteration Plan for each iteration
- Summary of Retrospectives
- Software design documents

Tasks and other work for each iteration are recorded in a GitHub Project attached to the repository. The GitHub Project contains a Task Board for each iteration. 

GitHub issue tracker is used to record defects and other issues. 

## Workflow

Each iteration starts on Monday and ends on Sunday. 

- At the start of each iteration, the Vision, Project Plan, and Requirements are reviewed and updated. 
- A goal for the iteration and at least 1 milestone is/are defined and written in the Iteration Plan.
- Major work for the iteration is defined and recorded in the Iteration Plan.
- The application design is reviewed and revised (if needed) for new features to be added. 
- The Iteration Plan, including the goal, milestone(s), and major work, is added to the wiki.
- Tasks are defined and written in the Project Backlog on GitHub.
- A GitHub *Task Board* for this iteration is created to track work in this iteration.
- *GitHub Flow* is used to manage code. 
  - For each iteration a new branch is created from `main` and work is committed to that branch.
  - At the end of the iteration, after the work is tested a Pull Request is opened to initiate a final review.  
  - When the work is satisfactory, the branch is merged into `main` and the Pull Request is closed. 
    - *Note: GitHub can do both of these in one click.*
- Defects and other issues are recorded in a GitHub *Issue Tracker*.
  - *Note: GitHub can automatically add Tasks to the issue tracker too.*

## Technology and Tools

- The application is written in Python using the Django web framework.
- GitHub Wiki for project documents.
- GitHub Project for backlog, task planning, and iteration task boards.
- Visual Studio Code IDE for coding and running tests.


## Timeline

|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Learn the fundamentals of creating a web application using Django. |
|           | App displays a list of recent poll questions. |
|           | The detail page for each poll question displays the question and a list of choices.|
|           | Visitors can choose a poll question and submit a "vote" on it. His/her selection is counted toward the total.|
|           | The poll questions, responses, and vote count are saved in a database.|
|           | A UML class diagram of the domain model is added to the project wiki. |
|     2     | Apply page styling using CSS. |
|           | Separate sensitive configuration data from source code.|
|           | Each poll may have an end date that is the final date for submitting a choice. |
|           | Improved Navigation. Can navigate between pages without voting and without using the browser "back" button. |
|           | Unit tests and code coverage are run automatically when new code is pushed to Github. |
|     3     | Add authentication in order to vote. A visitor must authenticate ("log in") to submit a choice. |
|           | An authenticated visitor(user) can view and change his/her previous "vote". |
|           | Unauthenticated visitors can view polls and results, but cannot vote. |
|           | Add navigation bar with links to "Login", "Logout", and "Sign-up". |
|           | Previously selected choices are shown for users. |
|           | Each user is only allowed one vote per poll question but the vote can be changed. |
|     4     | Create data fixtures to initialize users and polls data.|
|           | Ensure the application is runnable on different operating systems. |
|           | Create and test installation instructions. |
|           | Review, document, and cleanup all code. |

### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | The application displays a list of active poll questions and detail pages with the choices available for each question. |
|           | A visitor can select and submit a choice ("vote") for a poll question. |
|           | The application correctly shows the total "votes" for each choice in each poll. The results are persistent across app restarts. |
|           | Domain model established and recorded in wiki as a UML diagram. |
|     2     | Navigation links allow access to any page without using the browser "back" button. |
|           | A visitor can view poll results without voting. |
|           | Sensitive configuration parameters and secrets can be modified without changing the source code. |
|     3     | Revised domain class model that includes User and Votes owned by a User is recorded on the wiki. |
|           | Username-password authentication works. |
|           | Users are required to authenticate in order to vote. |
|           | Previously selected choices are shown correctly for users. |
|           | Modifying the vote is possible for users. |
|     4     | The application runs on platforms meeting the software requirements. |
|           | Installation includes data to easily create initial user credentials and poll questions. |