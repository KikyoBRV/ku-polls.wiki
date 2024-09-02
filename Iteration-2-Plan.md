## Goal
Enhance the functionality by including an end date for polls, refining navigation and page layout, and introducing methods for querying polls rather than directly testing attributes. Another primary goal is to externalize configuration data to improve security and portability. Automated testing will also be implemented in this iteration.

## Milestone
1. End date feature added to polls
2. Improved navigation and user interface
3. Externalized configuration data for security
4. Tests running successfully

## Features
1. Add an end date for polls, ensuring that voting is only permitted during the specified voting period.
2. Visitors cannot vote or view poll questions until the polls are published.
3. If visitors try to vote or access unpublished poll questions, they will be redirected to the polls index page.
4. Navigation from the detail or results page back to the polls index page will be simplified for visitors. 

## Acceptance Criteria
1. The polls home page displays a list of active polls, featuring questions that are currently open for voting.
2. Visitors can select an active poll and cast their vote for a chosen option, ensuring their vote is recorded accurately.
3. All navigation links function properly without any errors.
4. All unit tests have passed successfully.
5. The CSS styling is well-applied, making the page text clear and easy to read.
6. All work has been thoroughly checked, reviewed, and committed to GitHub.

## Tasks
All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/KikyoBRV/projects/1/views/9)
