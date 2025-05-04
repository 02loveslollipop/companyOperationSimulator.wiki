# Randomization and Simulation

The tool supports Monte Carlo-style simulation using the `$random(min, max, mean)` function within calculation formulas. This function leverages a skewed random generator (`SkewedRandomGenerator` class in `pkg/utils/`) for realistic variability.

## Usage in JSON

Use the `$random()` function directly in your `calculation_function` expressions:

```json
"calculation_function": {
  "preprocess": {
    "request_count": "global.companies * global.average_requests_per_company"
  },
  "for": {
    "iterator": "request_count",
    "aggregation": "sum",
    "exec": [
      "random_depth = $random(global.min_depth_of_query, global.max_depth_of_query, global.average_depth_of_query)",
      "result = global.request_base_price * ((10**(-8) * random_depth**2) + (0.00015 * random_depth))"
    ]
  }
}
```

- `min_value`: The minimum possible random value.
- `max_value`: The maximum possible random value.
- `mean_value`: The target average for the generated values.

## Simulation Mode

When running in simulation mode (see [[CLI Usage|CLI-Usage]] or [[Streamlit Dashboard|Streamlit-Dashboard]]), the `$random()` function will be called in each period where applicable, introducing variability over time.

Global variables with defined `growth_rate` or `increment` will also evolve according to their rules in each simulation period.
