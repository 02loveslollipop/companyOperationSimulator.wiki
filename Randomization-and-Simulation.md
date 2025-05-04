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

## Growth Patterns for Variables

The simulator supports several growth models for global variables, which can be specified in the JSON configuration:

### Linear Growth

```json
"growth_rate": {
  "type": "linear", 
  "values": 0.1
}
```

Applies compound growth using the formula: `base_value * (1 + rate)^period`

### Exponential Growth

```json
"growth_rate": {
  "type": "exponential",
  "values": 0.1
}
```

Creates faster, exponential growth using the formula: `N0 * e^(rt)` where:
- `N0` is the initial value
- `r` is the growth rate coefficient
- `t` is the time period

Useful for modeling rapid early-stage growth scenarios.

### Polynomial Growth

```json
"growth_rate": {
  "type": "polynomial",
  "values": [0.1, 0.2, 0.3]
}
```

Applies a polynomial function of the form: `a*t^n + b*t^(n-1) + ... + c` where:
- `t` is the time period
- The array represents coefficients from highest to lowest degree
- Example: `[0.1, 0.2, 0.3]` means `0.1*t^2 + 0.2*t + 0.3`

This model is useful for complex growth patterns with multiple inflection points.

### Logistic Growth

```json
"growth_rate": {
  "type": "logistic",
  "values": {
    "k": 1000000,
    "r": 0.1
  }
}
```

Models S-shaped growth with a carrying capacity using the formula: `K / (1 + ((K-N0)/N0) * e^(-r*t))`

For all growth patterns, you can set a `max` property to establish an upper limit on the variable's value.
