The application will be implemented in 4 iterations. The first 3 iterations have a duration of 1 week. The last iteration has a duration of 3 days.

## Timeline
| Iteration | Features|
|:---------:|---------|
|     1     | Display a list of the most recent poll questions.|
|           | Each poll question is linked to a page that displays the question and a list of choices.|
|           | Visitor can choose a poll question and vote on it. His/her vote is counted toward the total.|
|           | Visitor can see the total votes for each choice on a poll question after voting.|
|           | Every poll has a publication date (start date) and is only visible on or after that date.|
|           | The poll questions and responses are saved in a database.|
|           | The administrator has the ability to add or modify poll questions and choices.|
|     2     | A poll has an end date. There will be no voting after the end date.|
|           | Question has methods for `is_published` and `can_vote` with unit tests.|
|           | Navigation: From any page, the visitor can return to the polls list screen or view the results without voting.|
|           | Navigation: The polls index allows visitors to navigate directly to the poll results page.|
|           | If visitors enters the URL of an unpublished poll, they will be redirected to the polls list page.|
|           | Keep sensitive configuration data separate from code.|
|           | Automate running of unit tests. |
|           | Add code coverage to measure how well unit tests cover our code.|
|           | Improve the formatting of the poll detail and poll results pages. Sort things into columns.|
|     3     | To vote, the visitor must first authenticate (log in).|
|           | Unauthenticated visitors cannot vote, and poll detail page has a link to login page. |
|           | Anyone can view the list of polls and poll results (same as before) |
|           | Each visitor has only one vote per poll question. |
|           | The visitor can change his/her vote on a poll during the voting period, and his/her new vote replaces old vote. |
|           | If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected.|
|           | Add a link to “Login” or “Logout” to the polls index page. |
|     4     | Create data fixtures for the users and polls data.|
|           | Remove the database from git.|
|           | Write instructions for the visitor to install your app from Github.|
|           | Add “How to Run” instructions that include using the virtual env.|
|           | Code cleanup.|

### Milestones
| Iteration | Features|
|:---------:|---------|
|     1     | Application displays a list of active polls and allows voting on each poll.|
|           | Application shows total "votes" for each choice in a poll. The outcomes are persistent across restarts.|
|     2     | A poll's end date is enforced.|
|           | From any page, the user can easily return to the polls list. It is not necessary to use the browser's "Back" button.|
|           | If a URL to an unpublished poll is entered, the visitor is redirected to the polls list page.|
|     3     | Users can login and logout. |
|           | Logged-in users can vote, but allowed only 1 vote per poll. User can change his/her vote on a poll. |
|     4     | Data fixtures for the users and polls data.|
|           | Instructions for visitor in `README.md`|

## Technology and Tools
* `Python` - programming language for server-side web application.
* `Django` web framework used for the application.
* `Python extensions` as needed, such as `python-decouple` to externalize configuration.
* `Github` as source code repository, issue tracking, and automatic testing.
* `Github Wiki` for project documents.
* `Github Project` for backlog, tasks, and work management.
* `PyCharm` and `VSCode` for coding.
