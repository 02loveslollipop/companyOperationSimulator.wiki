# Error Handling and Best Practices

## Error Handling

The application includes error handling for common issues:

1.  **JSON Parsing Errors (`JsonParsingError`)**: If the input JSON file is malformed or missing required fields, the CLI and Streamlit app will report specific errors, often indicating the problematic section or line.
2.  **Calculation Errors (`ResourceEvaluationError`)**:
    *   **Division by Zero**: Attempting to divide by zero in a formula.
    *   **Undefined Variables**: Referencing a global or preprocessed variable that hasn't been defined or calculated yet.
    *   **Invalid Syntax**: Malformed expressions in `calculation_function`.
    *   **Type Errors**: Attempting operations on incompatible types (e.g., adding a string to a number).
    *   **Missing Cases**: If a `cases` structure is used and no case condition matches the input.
    *   **Circular References**: If preprocessed variables depend on each other in a loop.
    *   Errors during `$random` function execution (e.g., min > max).
    *   Errors within `exec` blocks.
3.  **File Errors**: Issues reading the input JSON file.

Errors are typically logged, and in the Streamlit app, they are displayed to the user along with tracebacks and logs where available.

## Best Practices

1.  **Variable Naming**: Use clear, descriptive names (snake_case recommended) for global and preprocessed variables. Avoid reserved keywords.
2.  **JSON Structure**: Keep the JSON well-organized. Use comments in your source control if needed, as JSON itself doesn't support comments.
3.  **Default Cases**: When using `cases`, always include a final, general case (e.g., `"case": "True"`) to catch any unexpected conditions and prevent errors, or ensure your conditions cover all possibilities.
4.  **Zero Handling**: Be mindful of potential division by zero. Use conditional logic (`cases`) or add small offsets (e.g., `max(1, global.users)`) if necessary.
5.  **Growth Models**: Choose appropriate growth models (`linear`, `logistic`, `increment`). Ensure parameters (`k`, `r`, `values`) are reasonable. Logistic growth handles zero initial values gracefully, but check if the starting behavior (0.1% of K) is appropriate.
6.  **Randomization**: Set sensible `min`, `max`, and `mean` values for the `$random` function. Ensure `min <= mean <= max`.
7.  **Preprocessing**: Use the `preprocess` block to break down complex calculations into smaller, named steps. This improves readability and maintainability.
8.  **Testing**: Test your JSON configuration with both single reports and simulations using the CLI or Streamlit app to verify calculations and growth patterns.
9.  **Numeric Precision**: Be aware that calculations use floating-point numbers. While generally sufficient, avoid calculations that are highly sensitive to tiny precision errors if possible.
10. **Modularity**: Define distinct costs and income sources as separate resources rather than combining too much logic into one resource.
