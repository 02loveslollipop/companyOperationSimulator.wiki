# Example input.json

This page shows a snippet of the `input.json` file provided in the repository root. It demonstrates the structure for defining global variables, costs, and income.

Refer to the actual `input.json` file for the complete example.

```json
{
  "global": {
    "const": {
      "rides_per_user": 2,
      "days_of_use": 30,
      "user_recurrence": 0.5,
      "averga_ride_time": 30,
      "bus_operation_time": 12,
      "bus_route_update_recurrence": 1,
      "min_depth_of_query": 5,
      "max_depth_of_query": 900,
      "average_depth_of_query": 400,
      "average_requests_per_company": 100,
      "request_base_price": 12,
      "averga_route_calculation_time": 0.5,
      "buses": 100,
      "cache_percentage": 0.05,
      "geocode_refresh_percentage": 0.10,
      "stored_geocodes": 0
    },
    "variable": {
      "users": {
        "start": 1000,
        "growth_rate": { "type": "linear", "values": 0.1 },
        "period": 1,
        "max": 1000000
      },
      "month_from_startup": {
        "start": 1,
        "increment": 1
      },
      "companies": {
        "start": 10,
        "max": 1000,
        "growth_rate": { "type": "linear", "values": 0.4 }
      },
      "stored_geocodes": {
        "start": 0,
        "growth_rate": { "type": "logistic", "values": { "k": 1000000, "r": 0.1 } },
        "period": 1
      }
    }
  },
  "cost": {
    "client": {
      "description": "The client is the user of the app, this section includes all the costs related to the client side application",
      "resource": [
        {
          "name": "Mapbox Map SDKs for mobile",
          "use_case": "For the users app to show the map",
          "calculation_method": "Monthly Active Users (MAU)",
          "billing_method": "Tiered pricing based on MAUs. Free up to 50,000 MAUs, then $5 per 1,000 MAUs.",
          "unit": "USD",
          "calculation_function": {
            "cases": [
              { "case": "global.users <= 50000", "result": "0.0" },
              { "case": "global.users > 50000", "result": "(global.users - 50000) / 1000 * 5" }
            ]
          }
        },
        // ... other client resources ...
      ]
    },
    // ... other cost categories (driver, backend) ...
  },
  "income": {
    "description": "Income sources for the company",
    "resource": [
      {
        "name": "Microsegmentation Data Sales",
        "use_case": "Selling anonymized microsegmentation data to companies.",
        "calculation_method": "Per Request",
        "billing_method": "Price per request based on query depth using a quadratic formula.",
        "unit": "USD",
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
      }
      // ... other income resources ...
    ]
  }
}
```
