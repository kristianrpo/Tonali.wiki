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

# Code Guidelines
### Laravel Pint
`Laravel Pint` is an automatic code formatting and styling tool developed by the Laravel community. It is designed to consistently apply a set of coding style rules to the PHP files in a project, ensuring that the code is readable, maintainable, and adheres to recommended coding standards.

### Standards Followed

`Laravel Pint` is based on PHP-CS-Fixer, a popular PHP code formatter, and it follows the `PSR-12` ([PHP Standard Recommendation 12][3]) guidelines. This standard is widely accepted in the PHP community and defines how code should be `formatted` to maintain `consistency` and `clarity`.
The main rules include:
- **Indentation:** Use of 4 spaces for indentation.
- **Line Length:** Keeping lines of code to a maximum of 120 characters.
- **Spacing:** Spaces around operators, after commas, and around parentheses in control statements.
- **Braces:** Consistent placement of opening and closing braces in control statements and functions.
- **Variable Names:** Use of camelCase for variable and method names.
- **Namespace and Imports:** Consistent and ordered import of namespaces.

### Usage
To format the code in the project, `Laravel Pint` can be `run` with the following command on the root of the project:

    ./vendor/bin/pint

**Before pushing to the repository, be sure to use the corresponding Laravel pint command to follow the code style**.

### More information
If you want to know more information about [Laravel Pint][4] you can access to its `official documentation`.

[1]: https://www.conventionalcommits.org/en/v1.0.0/ 
[2]: https://commitlint.io
[3]: https://www.php-fig.org/psr/psr-12/
[4]: https://laravel.com/docs/11.x/pint