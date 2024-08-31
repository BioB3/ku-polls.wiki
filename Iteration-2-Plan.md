## Goal
This iteration aims to add an end date to polls, improve the navigation and page layout, and add some useful methods so that viewers can query a poll using methods instead of testing attributes directly. Another goal is to externalize data for security and portability.
## Milestones
1. Navigation links allow access to any page without using the browser "back" button.
2. A visitor can view poll results without voting.
3. Voting is allowed only before the end date of polls.
## Features
1. Each poll has an end date that is the final date for submitting a choice.
2. Implement the `is_published` method to check whether the question is published, and the `can_vote` method to check whether voting is allowed for the question.
3. Redirect visitors to the index page with an error message if they navigate to a poll detail page when voting is not allowed.
4. Redirect visitors to the index page if they navigate to the base URL of the website.
5. Add links to navigate between pages.
6. Externalize configuration data in `settings.py`.
## Acceptance Criteria
1. Visitors can't vote on a poll after the end date (result can be viewed).
2. All pages can be accessed using navigation links.
3. Visitors are redirected correctly when accessing an invalid poll detail page and the base URL of the website.
4. All unit tests for new methods are added and tested.
5. Use an externalized configuration setting.