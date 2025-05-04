# Calculation Functions

Each resource uses a `calculation_function` field to determine its value. This field defines the logic using one of the following structures:

1.  **Direct Formula (String)**: A simple mathematical expression using global variables.
    ```json
    "calculation_function": "global.users * global.cost_per_user"
    ```

2.  **Case-based Object**: Allows conditional logic using an array of `case`/`result` pairs. The first matching case is used.
    ```json
    "calculation_function": {
      "cases": [
        { "case": "global.users <= 10000", "result": "0.0" },
        { "case": "global.users > 10000", "result": "(global.users - 10000) * 0.05" }
      ]
    }
    ```

3.  **Preprocessing**: Defines intermediate variables before the main calculation (which can be cases, a for-loop, or a direct result).
    ```json
    "calculation_function": {
      "preprocess": {
        "active_users": "global.users * global.activity_rate",
        "requests": "active_users * global.requests_per_user"
      },
      "result": "requests * global.cost_per_request" // Or use cases/for loop here
    }
    ```

4.  **For-loop**: Performs iterative calculations and aggregates the results.
    ```json
    "calculation_function": {
      "preprocess": {
        "iterations": "global.companies * global.average_requests_per_company"
      },
      "for": {
        "iterator": "iterations", // Expression for number of loops
        "aggregation": "sum", // sum | average | max | min
        "exec": [
          "random_value = $random(1, 10, 5)", // Use special functions
          "cost_per_item = random_value * global.base_cost",
          "result = cost_per_item" // Last statement assigns to result for aggregation
        ]
      }
    }
    ```

5.  **Exec Block**: Executes a sequence of statements, with the last assigning to `result`.
    ```json
    "calculation_function": {
      "exec": [
        "intermediate = global.value_a + global.value_b",
        "result = intermediate / 2"
      ]
    }
    ```

See [[Expression Language|Expression-Language]] for details on formula syntax and available functions like `$random`.
