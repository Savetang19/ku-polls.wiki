## Goal
Improve the navigation and page layout, add an end date to a poll, and add some useful methods so that views can query a poll using methods rather than directly testing attributes.

## Features
1. A poll has an end date. There will be no voting after the end date.
2. Question has methods for `is_published` and `can_vote` with unit tests.
3. Navigation: From any page, the visitor can return to the polls list screen or view the results without voting.
4. Navigation: The polls index allows visitors to navigate directly to the poll results page.
5. If visitors enters the URL of an unpublished poll, they will be redirected to the polls list page.
6. Keep sensitive configuration data separate from code.
7. Improve the formatting of the poll detail and poll results pages. Sort things into columns.

## Milestone
1. A poll's end date is enforced.
2. From any page, the user can easily return to the polls list. It is not necessary to use the browser's "Back" button.
3. If a URL to an unpublished poll is entered, the visitor is redirected to the polls list page.

## Tasks
All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/Savetang19/projects/2/views/3).

## Retrospective Summary
### What went right?
The polls app can run the server normally and has some additional features to improve the visitor experience. 
### What went wrong?
During the work, I took longer than expected to implement some features because I had to relearn about django stuff.
### What have I learned?
I've learned more about UI (HTML & CSS) and how to deal with errors.