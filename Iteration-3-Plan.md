## Goal
Enhance the functionality by including an end date for polls, refining navigation and page layout, and introducing methods for querying polls rather than directly testing attributes. Another primary goal is to externalize configuration data to improve security and portability. Automated testing will also be implemented in this iteration.

## Milestone
1. Ensure users can log in and log out successfully.
2. Implement functionality to allow each user to vote only once per poll and to change their vote.
3. Provide confirmation messages upon voting to notify users that their vote has been recorded.
4. Display previous votes when a user revisits a poll, with the selected choice indicated.
5. Ensure the user interface is consistent across all pages for a cohesive user experience.
6. Correctly log all specified events with relevant details.
7. Write unit tests to verify functionality and ensure that all tests pass successfully.

## Features
1. A visitor must log in to submit or change their vote.
2. An authenticated user is allowed only one vote per poll.
3. Users can modify their vote on a poll during the voting period; the new vote will replace the old one.
4. When revisiting a poll that the user has already voted on, the list of choices will indicate their previous selection. For example, their prior choice will be pre-selected, such as a radio button being checked.
5. Upon submitting a vote, the user receives visual confirmation, such as a message on the results page stating, “Your vote for [choice] has been recorded.”
6. Visitors have the option to log in and out of the system.

## Acceptance Criteria
1. Users must be able to log in and log out successfully.
2. Each user can vote only once per poll, but they can change their vote.
3. Users receive confirmation messages after submitting their vote.
4. Previous votes are shown when a user revisits a poll.
5. The user interface remains consistent across all pages.
6. All specified events are logged correctly with relevant details.
7. Unit tests are created and pass successfully.

## Tasks
All tasks were recorded on the [Project Board for Iteration 3](https://github.com/users/KikyoBRV/projects/1/views/10)
