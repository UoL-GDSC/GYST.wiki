# Overview
Contributing to this repository is accepted only if it follows the following guidelines:

1. Fork the repository or make a branch (if you have the necessary rights)
2. Perform the changes in your fork/branch
3. Create a pull request with your changes and reference the issue(s) you're working on

Your pull request will undergo a review and if approved will be merged. All checks for the pull request should pass before a pull request is merged. If it is a minor change a review may not be mandatory, however the checks still are.

In order to perform all the necessary checks before pulling your changes in, you need to run

    npm install (npm i)
    npm run test

# Workflow
We have created a number of status labels in order to communicate well what the current status of a single issue/pull request is. The statuses are as follows:

## Development - applicable to issues

### Statuses
1. `review` this is the initial status of an issue. If the label is not placed, go ahead and place it.
2. `open` this status indicates that the issue is ready to be worked on.
3. `development` this is the status once you start working on an issue. Assign the issue to yourself if it hasn't been assigned already and remove the previous status and assign it an in development status.
4. `by-design` this is the status of an issue that has been reviewed and has been determined that the current design of the feature is such that the issue describes the correct behavior as incorrect. Remove other statuses and place this status if you've reviewed the issue.
5. `not-to-fix` this is the status of issues that derive from our code, but have been decided to leave as is. This is done when fixes require general design and/or architecture changes and are very risky.
6. `already-fixed` this status indicates that the issue is already fixed in the source code. When setting this status assign the person that logged the issue so that he can verify the issue is fixed in the respective development branch. Remove other statuses and place this status if you've reviewed the issue.
7. `cannot-reproduce` this status indicates that you cannot reproduce the issue in the source code. A reason may be because the issue is already fixed. When setting this status assign the person that logged the issue so that he can respond with more details on how to reproduce it.
8. `not a bug` this is the status of an issue that you reviewed and concluded that it's not a bug. You should comment explaining the reasons why you think the issue is not a bug.
9. `resolved` this is the status of an issue that has been fixed and there are active pull requests related to it.

Example status workflows:

`in-review` => `in-development` => `resolved` (PR is created)

`in-review` => `by-design` (Issue can be closed)

`in-review` => `third-party-issue` (Issue can be closed)

`in-review` => `not-to-fix` (Issue can be closed)


### Severity
When logging issue you should assign `severity:` label. If you cannot determine the issue severity use the `severity: medium` as initial label and a developer will re-evaluate it when doing investigation.

1. `severity: low` the issue is unnoticeable or barely noticeable in uncommon interactions with the feature. The issue does not affect end-user experience, or any of the general functionalities of the feature. The feature works fine if the issue persists to exist.
2. `severity: medium` the issue is noticeable, but only in certain scenarios, which are not commonly anticipated. The issue affects end-user experience to a lesser degree, but does not affect the general functionalities of the feature. The feature behaviors may be affected by this issue when new behaviors are added, or new integration scenarios are developed.
3. `severity: high` the issue is noticeable in common interaction scenarios. The issue affects the end-user experience significantly, and affects one or more of the general functionalities of the feature. The feature behaviors are affected by the issue, causing one or more of the behaviors to malfunction.
4. `severity: critical` the issue appears in a core interaction scenarios (80% use-cases). The issue is immediately noticeable by end-users and stops their interaction flow (an exception is thrown which prevents the user to continue their work with the UI, or breaks the UI completely). The issues affects one or more of the core functionalities of the feature causing them or the entire feature to stop functioning.

### Triaging
Issues that block other issues completion are marked with `triage: blocking` status.

### Priority
Issues that need to be addressed immediately are marked with `priority: high` status.

## Testing - applicable to pull requests
1. `awaiting-test` this is the initial status of pull requests. If you're performing the pull request, please place this status on it. Pull requests are accepted if and only if all status checks pass, review is performed, and the pull request has been tested and contains `verified`.
2. `in-test` place this status once you pick up the pull request for testing.
3. `verified` place this status once you've tested the pull request, have verified that the issue is fixed, and have included all necessary automated tests for the issue.
4. `not-fixed` place this status once you've tested the pull request and you are still able to reproduce the issue it's attempting to fix. Then assign the developer back on the pull request.

Example status workflows:

`awaiting-test` => `in-test` => `verified` (PR can be merged if all prerequisites are met)

`awaiting-test` => `in-test` => `not-fixed` => `in-development` => `awaiting-test`


# Commit message conventions
When committing a message you need to follow this template convention:
`<type>(<scope>): <subject> <issue|optional>`

1. `<type>` - The type is the conventional type of the commit message. All possible choices you can find [here](https://github.com/pvdlg/conventional-commit-types#commit-types).
2. `<scope>` - The scope is the context on which you are worked on. It could be the current page, component etc.
	If you are unable to determine your working context you can leave it as "(*)".
3. `<subject>` - The subject (first line of the Commit message) is the most critical. So be sure you have clear and easy understandable description about the commit.
	The limit of the subject is at least `15` characters.
4. `<issue>` - The issue is the reference of the GitHub task you have. Be aware that you are able to link more than one issue. For instance `(#123 #456)`.
5. The limits you have per line is `80` characters.
### example: "fix(login): form submission"

# Fixing a bug
When fixing a bug you need to follow these guidelines:

1. Write unit tests that cover your change. The test should fail prior to your change and pass after it. Make sure that it really fails when it should!
2. Run lint and tests and make sure they all pass
3. Pull request your changes and reference the issue. Use the enforced commit message format with applicable type, scope, etc.
4. Don't forget to make the necessary status updates, as described in the workflow section.

# New feature development
In order to contribute code to a new feature, you need to follow these guidelines.

1. Work on implementation in your fork/branch.
2. Follow a test-driven development process (TDD) to ensure full code coverage.
3. Document all newly added public methods, inputs, outputs and properties.
4. Make sure all static code analysis and tests pass before opening a pull request.
5. Test the page/component with screen reader and browser tools for accessibility compliance.
6. Reference the issue you've been working on in your commit message and pull request title/description.
7. Don't forget to make the necessary status updates, as described in the workflow section.

**In all cases, once your new pull request has been merged, you should delete your remote and local branches and then pull the changes from `master/upstream` branch**

# Testing a PR
In order to test a pull request that is awaiting test, perform the following actions.

1. Checkout the `master` branch locally. *Depending on the PR target this can also be a different branch.*
2. Verify that the issue describes correctly the current behavior of the feature.
3. If you reproduce the issue, checkout the pull request locally.
4. Verify that the expected behavior is observed with the changes in the pull request.
5. Return the pull request in a not fixed state if you're still reproducing the issue.
6. Don't forget to make the necessary status updates, as described in the workflow section.

# Code Style Conventions
1. When creating public members, all of them must be documented.
2. Use CRLF as new line separator.
3. Use spaces and not tabs for indentation, modern text editors can insert spaces when hitting the `TAB` key.
4. For code style guidelines you can refer to - [Google's JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html) for JavaScript code and [Google's C# Style Guide](https://google.github.io/styleguide/csharp-style.html) for your C# code.

