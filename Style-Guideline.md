## Branch Guidelines
A correct nomenclature of the branches makes it easier to find them and to relate them to the user stories established in the corresponding backlog or to the task in general.

### Basic Concepts
#### Types of branches
In the same idea of the conventional commits, the naming of the branch will depend on the intentionality of the change in the code of the branch. 

- **feat:** A new feature or functionality.
- **fix:** A bug fixed.
- **refactor:** A code change that neither corrects a bug nor adds a feature.
- **style:** Changes that do not affect the meaning of the code (blank spaces, formatting, missing semicolons, etc).
- **test:** Add missing tests or correct existing tests.
- **docs:** Changes in documentation.
- **reverts:** Reverts a previous commit.
- **build:** Changes that affect the compilation system or external dependencies (e.g. changes in composer.json).

#### Create branch

For the naming of the branches, the following structure is followed:

    git branch [type-of-branch]/[short-description]

#### Example
    branch: feature/add-authentication

## Commit guideline
[Conventional Commit][1] is a naming standard for commit messages in Git. This standard defines a structured format for commit messages that helps to clearly and concisely understand what has been changed in the repository.

### Basic Concepts

#### Types of commits
- **feat:** A new feature or functionality.
- **fix:** A bug fixed.
- **refactor:** A code change that neither corrects a bug nor adds a feature.
- **style:** Changes that do not affect the meaning of the code (blank spaces, formatting, missing semicolons, etc).
- **test:** Add missing tests or correct existing tests.
- **docs:** Changes in documentation.
- **reverts:** Reverts a previous commit.
- **build:** Changes that affect the compilation system or external dependencies (e.g. changes in composer.json).

#### Write commits
- Is a mandatory part of the format.
- Use a type for the commit message.
- Use an scope for the commit message.
- Use the imperative, present tense: "change" not "changed" nor "changes" (think of This commit will... or This commit should...).
- Don't capitalize the first letter.
- No dot (.) at the end.

#### Example

    docs(github): add pull request template and branch/commit naming guidelines

#### Tools
There are tools that facilitate the creation of commits under the nomenclature established for the project, among them you can use "[Commitlint][2]", which allows to structure the commit message in a simple and fast way.

### More information
If you want to know other rules for creating commits or more types of commits, you can access to the "[Conventional commits][1]" page.




## Code guideline

This project follows the [PSR-12][3] standard for PHP and guidelines established for the project. Below are the main aspects of PSR-12 that should be followed to ensure consistent and high-quality code.

### Basic Rules

#### Naming
- File names must be in PascalCase.
- Class names must be in PascalCase.
- Method names must be in camelCase.
- Variable names must be in camelCase.

#### Control Structures
- There MUST be one space after the control structure keyword.
- There MUST NOT be a space after the opening parenthesis.
- There MUST NOT be a space before the closing parenthesis.
- There MUST be one space between the closing parenthesis and the opening brace.
- The structure body MUST be indented once.
- The body MUST be on the next line after the opening brace.
- The closing brace MUST be on the next line after the body.

#### Methods and Functions
- Visibility MUST be declared on all methods.
- Method and function names MUST NOT be declared with space after the method name. The opening brace MUST go on its own line, and the closing brace MUST go on the next line following the body. There MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis.
- In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.
- Method and function arguments with default values MUST go at the end of the argument list.
- When present, the abstract and final declarations MUST precede the visibility declaration.
- When present, the static declaration MUST come after the visibility declaration.
- When making a method or function call, there MUST NOT be a space between the method or function name and the opening parenthesis, there MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis. In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.

#### Files
- All PHP files MUST use the Unix LF (linefeed) line ending only.
- All PHP files MUST end with a non-blank line, terminated with a single LF.
- The closing ?> tag MUST be omitted from files containing only PHP.

#### Lines
- There MUST NOT be a hard limit on line length.
- The soft limit on line length MUST be 120 characters.
- Lines SHOULD NOT be longer than 80 characters; lines longer than that SHOULD be split into multiple subsequent lines of no more than 80 characters each.
- There MUST NOT be trailing whitespace at the end of lines.
- Blank lines MAY be added to improve readability and to indicate related blocks of code except where explicitly forbidden.
- There MUST NOT be more than one statement per line.

#### Indenting
- Code MUST use an indent of 4 spaces for each indent level, and MUST NOT use tabs for indenting.

### More rules
If you want to know more rules related to the standard, go to [PSR-12][3] documentation.

[1]: https://www.conventionalcommits.org/en/v1.0.0/ 
[2]: https://commitlint.io
[3]: https://www.php-fig.org/psr/psr-12/