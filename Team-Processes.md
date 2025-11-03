## Workflow
* You pick a new task and assign it to yourself
* Move it to "In Progress" when you start working on it
* When you finish it, prepare the pull request, write on #code-review to ask for review
* Move it to "In Review"
* When you do the quick test: WRITE A COMMENT IN THE TICKET WITH THE TESTED SCENARIOS! Test with both valid and invalid data(CRUD operations)
* After you get the code review and everything went fine during the test, we merge the code
* Move it in "Done"

## Branching strategy
* Main branch - production branch; do not touch, the final rebase will be from develop into main
* Develop branch - working branch; here we will rebase your branch
* Feature branch - we will create a new feature branch from develop each time we work on a new ticket; - naming convention: <first-name>/#<ticket-number>/<ticket-summary>; - ticket-number represents the number with # in front in your ticket title