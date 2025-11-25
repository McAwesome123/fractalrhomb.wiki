This page includes documentation for the quiz builder in `src.quiz`.

Last updated for v0.13.0.

## Quiz Format

Quizzes are stored in json format. The bot looks for the `quiz` folder and, if found, enables the quiz cog. It will then try to read through every file in the `quiz` folder and, if it's in json format, it attempts to load it as a quiz. If the quiz has accompanying images, they should be located in a subfolder with the same name as the quiz file. A quiz file should only contain a single quiz.

A quiz file can be tested by using `python -m src.quiz <path to file>`. If any issues are encountered, they will be logged to the console. Note that this will only show syntax errors (such as a question missing answers, or a parameter having an incorrect value type) and not logical errors (such as being possible to finish with no eligible results, or a result being unreachable).

### Quiz

The main Quiz object that contains everything. It has the following parameters:

- **name** _\<string\>_ - The identifying name of the quiz. MUST be unique.
- **title** _\<string\>_ - The name shown when starting the quiz.
- **description** _\<string\>_ - The description shown when starting the quiz.
- **questions** _\<array of [[Question|Quiz-Documentation#Question]]\>_ - The questions that the quiz has. A quiz must contain at least 1 question.
- **results** _\<array of [[Result|Quiz-Documentation#Result]]\>_ - Possible results from the quiz. A quiz must contain at least 1 result. There should always be at least 1 eligible result, otherwise an error message will be given at runtime. If there are 2 or more eligible results, the result given is always the first in definition order.
- **variables** _\<object (optional)\>_ - Variables and the values they should be set to. Each key should be a string and each value should be a number. Only numeric variables are allowed.
- **show_variables** _\<array of string | boolean (optional)\>_ - Can be a boolean or an array of variable names to be shown at the end. Default is false.
  - If set to `true` then allows showing variables at the end of the quiz. If set to `true` in the result as well, then all defined variables are shown.
  - If set to `false` then prevents showing variables at the end of the quiz. This cannot be overridden.
  - If set to an array of strings, each named variable is shown at the end of the quiz. If set to an array of strings in the result as well, those variables are appended.
- **prev_text** _\<string (optional)\>_ - The text that the bot should show for the previous question button. Default is "Previous".
- **next_text** _\<string (optional)\>_ - The text that the bot should show for the next question button. Default is "Next".
- **clear_text** _\<string (optional)\>_ - The text that the bot should show for the clear answer button. Default is "Clear Answer".
- **submit_text** _\<string (optional)\>_ - The text that the bot should show for the submit answers button. Default is "Submit".
- **results_title** _\<string (optional)\>_ - The large text shown when receiving a result. Default is "Quiz Results:".
- **results_subtitle** _\<string (optional)\>_ - The text shown before the result name (i.e: "You are [result]"). If not blank, it should contain a whitespace character at the end. Default is an empty string.

### Question

A question within a quiz. Allows for picking one answer.

- **prompt** _\<string\>_ - The prompt shown for the question.
- **options** _\<array of [[Option|Quiz-Documentation#Option]]\>_ - Possible answers for the question. A question must contain at least 1 option.
- **required** _\<boolean (optional)\>_ - Whether answering the question is required. Default is false.

### Option

A possible answer for a question.

- **text** _\<string\>_ - The text shown for the option.
- **effects** _\<array of [[Effect|Quiz-Documentation#Effect]] (optional)\>_ - Effects for picking the option.

### Effect

Effects that affect quiz variables.

- **type** _\<enum (optional)\>_ - Must be one of the following: `ADD` (a + b), `SUB` (a - b), `MULT` (a * b), `DIV` (a / b), `EXP` (a^b), `ROOT` (a^(1/b)), `SET` (a = b). Default is `ADD`.
- **variable** _\<string\>_ - The variable name that should be changed.
- **value** _\<number or string\>_ - The value with which the variable should be changed. Can be the name of a variable. If type is set to `DIV` or `ROOT`, the value must not be 0.
- **requirements** _\<array of [[Requirement|Quiz-Documentation#Requirement]] (optional)\>_ - Conditions for the effect to be executed. If defined, the effect will only be executed if ALL requirements evaluate to `true`.
- **priority** _\<integer (optional)\>_ - The priority for the effect. Higher priority effects are executed first. Effects with the same priority are executed in the order they're defined (e.g: priority 5, question 3 > priority 0, question 1 > priority 0, question 5, effect 1 > priority 0, question 5, effect 2). Default is 0.

### Requirement

A condition for something that needs to be fulfilled.

- **type** _\<enum\>_ - Must be one of the following: `ALWAYS_YES`, `ALWAYS_NO`, `VARIABLES`, `COUNT`, `NOT`, `AND`, `NAND`, `OR`, `NOR`, `XOR`, `XNOR`.
  - `ALWAYS_YES` and `ALWAYS_NO` will always evaluate as `true` or `false` respectively.
  - `VARIABLES` compares two variables.
  - `COUNT` compares the amount of fulfilled requirements to a number.
  - `NOT` inverts the requirement given. Should not be given more than 1 requirement.
  - `AND` and `NAND` evaluate as `true` if all or not all of the requirements are `true` respectively.
  - `OR` and `NOR` evaluate as `true` if any or none of the requirements are `true` respectively.
  - `XOR` and `XNOR` evaluate as `true` if an odd or even amount of the requirements are `true` respectively.
- **comparison** _\<enum (optional)\>_ - Must be one of the following: `EQUAL` (a == b), `NOT_EQUAL` (a != b), `GREATER` (a > b), `GREATER_EQUAL` (a >= b), `LESS` (a < b), `LESS_EQUAL` (a <= b). Required if type is `VARIABLES` or `COUNT`.
- **variable_left** _\<string or number (optional)\>_ - The left-hand side value. Can be a variable name or a number. Required if type is `VARIABLES`.
- **variable_right** _\<string or number (optional)\>_ - The right-hand side value. Can be a variable name or a number. Required if type is `VARIABLES`.
- **requirements**_\<array of [[Requirement|Quiz-Documentation#Requirement]] (optional)\>_ - Requirements to be evaluated. Required if type is `COUNT`, `NOT`, `AND`, `NAND`, `OR`, `NOR`, `XOR`, or `XNOR`.
- **count** _\<integer (optional)\>_ - Compared with the amount of requirements that evaluate as `true`. Required if type is `COUNT`.

### Result

- **name** _\<string\>_ - The name of the result that's displayed.
- **description** _\<string\>_ - The description of the result.
- **image** _\<string (optional)\>_ - Name of an image file that should be shown with the result. When used with the bot, the image is expected to be in a subfolder that has the same name as the quiz file.
- **show_variables** _\<array of string | boolean (optional)\>_ - Can be a boolean or an array of variable names to be shown at the end. Default is true.
  - If set to `true` then allows showing variables at the end of the quiz. If set to `true` in the quiz as well, then all defined variables are shown.
  - If set to `false` then prevents showing variables at the end of the quiz. This cannot be overridden.
  - If set to an array of strings, each named variable is shown at the end of the quiz. If set to an array of strings in the quiz as well, these variables are appended.
- **requirements** _\<array of [[Requirement|Quiz-Documentation#Requirement]] (optional)\>_ - A list of requirements that must be fulfilled for the result to be eligible.

## Quiz Instance Methods

Various methods available in the various quiz objects.

### Quiz

> [!IMPORTANT]\
> The quiz's state is not reset when running `finish()`. Quiz objects should not be reused.

- `get_num_questions() -> int` - Gives the amount of questions in the quiz.
- `get_question(which: int) -> Question` - Gives the question corresponding to the given question number.
- `get_question_options(which: int) -> list[Option]` - Gives the options corresponding to the given question number.
- `pick_answer(question: int, answer: int) -> None` - Picks the given answer for the given question.
- `clear_answer(question: int) -> None` - Clears the selected answer for the question.
- `finish() -> list[tuple[Result, dict[str, float]]]` - Finishes the quiz by executing the effects defined in the selected options and gives a list of eligible results along with the variables that should be shown alongside them.
- `format_title() -> str` - Formats the quiz title and description into discord text.
- `format_result(results: list[tuple[Result, dict[str, float]]]) -> tuple[str, Path | None]` - Formats the results given by `finish()` into discord text along with a path to an image (if one is defined). If there is no eligible result, the returned string will be an error message.

### Result

- `requirements_met(variables: dict[str, float]) -> bool` - Checks if all of the result's requirements are met. Used by the quiz when finishing.
- `format() -> tuple[str, str, Path | None]` - Formats the result's name and description into discord text. Gives a tuple containing the name, the description, and a path to the image (if specified).

### Question

- `format(question_num: int | None) -> str` - Formats the question prompt into discord text along with a question number, if specified.

### Option

- `format(option_num : str | None) -> str` - Formats the option text into discord text along with an option number, if specified.

### Effect

- `run(variables: dict[str, float]) -> None` - Runs the effect on the given variables. Used by the quiz when finishing.

### Requirement

- `is_met(variables: dict[str, float]) -> bool` - Evaluates the requirement using the given variables. Returns `true` or `false` depending on if it's met. Used by the quiz when finishing.