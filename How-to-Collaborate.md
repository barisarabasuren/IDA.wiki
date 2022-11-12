# Collaboration Guidelines

## Issue Tracking

* We use [Jira](https://interior-design-app.atlassian.net/jira/software/projects/IDA/boards/1) for issue tracking and project management. 
* The issues on `to do` column are ready to be developed.
* You can create a ticket on the backlog to be refined and implemented later. 

## Git

* We follow git flow development approach. We create new feature branches with the issue number from `develop` and once the feature is ready, we merge it to the `develop`.

* While the feature branch is being implemented, if there are changes on develop branch, we should merge develop into the feature branch before merging it.

* Changes on the `develop` branch trigger updating the docker image for staging. 

* Changes on the `production` branch trigger updating the docker image for production. A few minutes later, the `production` branch will be automatically live.

* Each non-draft pull request has to be approved and pass the checks before it can be merged to develop. 

## Code Reviews

Code reviews should look at:

* Design: Is the code well-designed and appropriate for our system?
* Functionality: Does the code behave as the author likely intended? Is the way the code behaves good for its users?
* Complexity: Could the code be made simpler? Would another developer be able to easily understand and use this code when they come across it in the future?
* Tests: Does the code have correct and well-designed automated tests?
* Naming: Did the developer choose clear names for variables, classes, methods, etc.?
* Comments: Are the comments clear and useful?
* Style: Does the code follow our style guides?
* Documentation: Did the developer also update relevant documentation?

(taken from [Google's Code Review Developer Guide](https://google.github.io/eng-practices/review/))

## Commit messages

Commits should follow these rules:

* Separate subject from body with a blank line
* Limit the subject line to 50 characters
* Capitalize the subject line
* Do not end the subject line with a period
* Use the imperative mood in the subject line
* Wrap the body at 72 characters
* Use the body to explain what and why vs. how

(taken from [cbeams](https://chris.beams.io/posts/git-commit/))

## Testing

* We use `Jest` testing framework with `Supertest`.
* Each brach should contain relevant tests.