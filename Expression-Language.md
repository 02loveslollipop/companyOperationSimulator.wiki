# Expression Language

The `calculation_function` fields in the JSON use a simple expression language based on Python syntax.

## Supported Features

1.  **Mathematical Operators**:
    *   `+` (Addition)
    *   `-` (Subtraction)
    *   `*` (Multiplication)
    *   `/` (Division)
    *   `**` (Exponentiation/Power)
    *   Parentheses `()` for grouping and order of operations.

2.  **Numeric Literals**:
    *   Integers (e.g., `100`)
    *   Floating-point numbers (e.g., `12.5`, `0.05`)
    *   Scientific notation (e.g., `1e-8` for `0.00000001`)

3.  **Variable Access**:
    *   **Global Variables**: Accessed using the `global.` prefix (e.g., `global.users`, `global.rides_per_user`). See [[Global Variables|global-variables]].
    *   **Preprocessed Variables**: Accessed directly by name within their calculation function scope (e.g., `active_users`). See [[Calculation Functions|calculation-functions]].
    *   **For-loop Counter**: Accessed as `i` (1-based index) within the `exec` block of a `for` loop.

4.  **Comparison Operators** (primarily used in `case` conditions):
    *   `==` (Equal to)
    *   `!=` (Not equal to)
    *   `>` (Greater than)
    *   `<` (Less than)
    *   `>=` (Greater than or equal to)
    *   `<=` (Less than or equal to)

5.  **Logical Operators** (primarily used in `case` conditions):
    *   `and` (Logical AND)
    *   `or` (Logical OR)
    *   Conditions can be combined using parentheses.

6.  **Special Functions**:
    *   `$random(min, max, mean)`: Generates a skewed random number. See [[Randomization and Simulation|Randomization-and-Simulation]].

## Reserved Keywords

The following names have special meaning and should generally not be used as names for preprocessed variables:

*   `global`
*   `result` (Used for assignment in `exec` blocks and `for` loops)
*   `i` (Used as the loop counter in `for` loops)
*   `and`, `or` (Logical operators)
*   `random` (Part of the `$random` function call)

## Evaluation

Expressions are evaluated using Python's `eval()` mechanism within a controlled context containing the relevant global and local (preprocessed, loop) variables.

See [[Calculation Functions|calculation-functions]] for how expressions are used in different structures.
