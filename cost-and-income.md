# Cost and Income Categories

Costs and income are defined in the `cost` and `income` sections of the JSON, respectively. They share a similar structure.

## Cost Structure

Costs are grouped into categories (e.g., `client`, `driver`, `backend`). Each category has a `description` and a list of `resource` objects.

```json
"cost": {
  "client": {
    "description": "Costs related to the client-side application.",
    "resource": [
      { ... resource object ... },
      { ... resource object ... }
    ]
  },
  "driver": { ... },
  "backend": { ... }
}
```

## Income Structure

The `income` section directly contains a `description` and a list of `resource` objects representing income sources.

```json
"income": {
  "description": "Sources of revenue for the company.",
  "resource": [
    { ... resource object ... },
    { ... resource object ... }
  ]
}
```

## Resource Object Structure

Each resource object within `cost` or `income` defines a specific item and how its value is calculated:

```json
{
  "name": "Resource Name (e.g., Mapbox SDKs)",
  "use_case": "Description of how this resource is used or generated.",
  "calculation_method": "High-level description (e.g., 'Per user per month')",
  "billing_method": "Detailed explanation of the billing structure.",
  "unit": "Billing unit (e.g., 'USD')",
  "calculation_function": { ... calculation logic ... } // See [[Calculation Functions|calculation-functions]]
}
```
