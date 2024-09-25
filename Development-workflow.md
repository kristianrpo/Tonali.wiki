# Development workflow
The project follows a `branch-based workflow`. Each branch represents a specific `user story`, `feature`, `bug fix`, or other code changes. Developers will create separate branches for each task to ensure isolation and maintain clean code.

# Branch Structure
The main branch contains the `production-ready`, stable code. All merges into the main branch must undergo a `review process`. Each feature or task is developed in its own branch, `named` according to a `predefined convention` (you can see the convention below). Additionally, `commits` made within the branches must follow the established `commit conventions` to ensure clarity and consistency in the project's history.

# Code Review Process
Before a branch can be merged into the main branch, it must `pass a code review`. A reviewer will ensure that `code guidelines`, `programming rules` and `best practices` are followed. The main branch is `protected`, meaning no direct commits or merges are allowed without review and approval. Once `approved`, the branch is merged into the `main branch`, ensuring a stable and functional codebase.

# Pull Request Template
All pull requests `(PRs)` must adhere to a standardized PR template, which will appear automatically when creating a new PR. This template includes fields where developers must:

- Provide a clear `description` of the changes made in the PR.
- Fill out a `checklist` to ensure that the necessary best practices, coding guidelines and other aspects have been followed.
- Add any `additional information` relevant to the PR, such as references to related issues, or screenshots.

The template ensures consistency in the review process and provides reviewers with the necessary context to evaluate the code changes effectively.

# Automated Notifications With P.A.
To improve the development workflow, As an additional tool to support the review process, a Power Automate workflow has been set up externally. This workflow sends notifications to Microsoft Teams when the following events occur:
- When a pull request (PR) is opened or closed and you are assigned as the reviewer.
These notifications are sent to the inbox of the reviewer's, ensuring that reviewers are immediately informed when they need to review code or when the pull request is finalized. This automation keeps the team updated without manual intervention, enhancing communication and efficiency during the review process.

<div align="center">
<img src= "https://github.com/user-attachments/assets/291e69fb-7600-45fe-90af-9a1a3372e468" width = "800px" />
</div>



# Branch Guidelines
A `correct nomenclature` of the `branches` makes it easier to find them and to relate them to the user stories established in the corresponding backlog or to the task in general.

### Types of branches
In the same idea of the conventional commits, the naming of the branch will depend on the intentionality of the change in the code of the branch. 

- **feat:** A new `feature` or `functionality`.
- **fix:** A bug `fixed`.
- **refactor:** A code `change` that neither corrects a `bug` nor adds a `feature`.
- **style:** `Changes` that do not affect the `meaning` of the code (blank spaces, formatting, missing semicolons, etc).
- **test:** Add missing `tests` or correct existing tests.
- **docs:** `Changes` in `documentation`.
- **reverts:** `Reverts` a previous `commit`.
- **build:** `Changes` that affect the `compilation system` or `external dependencies` (e.g. changes in composer.json).

### Create branch

For the `naming` of the branches, the following structure is followed:

    git branch [type-of-branch]/[short-description]

### Example
    branch: feature/add-authentication

# Commit Guidelines
[Conventional Commit][1] is a `naming standard` for `commit messages` in Git. This standard defines a structured format for commit messages that helps to `clearly` and `concisely` understand what has been changed in the repository.

### Types of commits
- **feat:** A new `feature` or `functionality`.
- **fix:** A bug `fixed`.
- **refactor:** A code `change` that neither corrects a `bug` nor adds a `feature`.
- **style:** `Changes` that do not affect the `meaning` of the code (blank spaces, formatting, missing semicolons, etc).
- **test:** Add missing `tests` or correct existing tests.
- **docs:** `Changes` in `documentation`.
- **reverts:** `Reverts` a previous `commit`.
- **build:** `Changes` that affect the `compilation system` or `external dependencies` (e.g. changes in composer.json).

### Write commits
- Is a `mandatory` part of the format.
- Use a `type` for the commit message.
- If you want, you can use an `scope` for the commit message.
- Use the `imperative`, present tense: "change" not "changed" nor "changes" (think of This commit will... or This commit should...).
- Don't `capitalize` the first letter.
- No dot `(.)` at the end.

### Example

    docs(github): add pull request template and branch/commit naming guidelines

### Tools
There are tools that facilitate the creation of commits under the nomenclature established for the project, among them you can use [Commitlint][2], which allows to `structure` the commit message in a simple and fast way.

### More information
If you want to know other rules for creating commits or more types of commits, you can access to the [Conventional commits][1] page.

[1]: https://www.conventionalcommits.org/en/v1.0.0/
[2]: https://commitlint.io