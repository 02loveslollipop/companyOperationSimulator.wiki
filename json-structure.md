# JSON Structure

The tool expects an input JSON file (e.g., `input.json`) with the following top-level structure:

```json
{
  "global": { ... },
  "cost": { ... },
  "income": { ... }
}
```

- **global**: Defines constants and variables used in calculations. See [[Global Variables|global-variables]].
- **cost**: Contains categories (client, driver, backend) with resources and their calculation logic. See [[Cost and Income Categories|cost-and-income]].
- **income**: Defines income sources and their calculation logic. See [[Cost and Income Categories|cost-and-income]].

See the `cost_json_documentation.md` file in the repository root for full details on the schema.
