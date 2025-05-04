Global variables are defined in the `global` section of the input JSON. They are used throughout all calculations.

## Structure

```json
"global": {
  "const": {
    "variable_name": value, ...
  },
  "variable": {
    "variable_name": {
      "start": initial_value,
      "growth_rate": { "type": "linear|logistic|exponential|polynomial", "values": ... },
      "period": update_frequency_in_months, // Optional, defaults to 1
      "max": maximum_value, // Optional
      "increment": value_to_add_each_period // Optional, simpler than growth_rate
    }, ...
  }
}
```

- **const**: Defines fixed values used throughout calculations (e.g., `rides_per_user`, `days_of_use`).
- **variable**: Defines values that can evolve over simulation periods and support growth models (e.g., `users`, `companies`, `month_from_startup`).
  - `start`: Initial value for period 1.
  - `growth_rate`: Defines how the variable changes over time. Supported types:
     - `linear`: Simple percentage growth with values as a single growth rate
     - `logistic`: S-curve growth with values containing "k" (carrying capacity) and "r" (growth rate)
     - `exponential`: Rapid growth using formula N(t) = N0 * e^(rt) with values as growth coefficient r
     - `polynomial`: Complex growth patterns with values as an array of coefficients [a,b,c,...,n] for a*t^n + b*t^(n-1) + ... + c
  - `period`: How often the growth is applied (e.g., 1 for monthly).
  - `max`: An optional ceiling for the variable's value.
  - `increment`: A simpler way to increase a variable by a fixed amount each period (e.g., for `month_from_startup`).

## Accessing Global Variables

Global variables are accessed in formulas using the `global.` prefix, e.g., `global.users` or `global.rides_per_user`.

## Overriding Variables

Initial values for global variables can be overridden:
- Via the CLI using the `--variables` or `-v` flag. See [[CLI Usage|CLI-Usage]].
- Via the Streamlit dashboard sidebar inputs. See [[Streamlit Dashboard|Streamlit-Dashboard]].
