# Output Files

Both the CLI tool and potentially future extensions generate output files summarizing the results of calculations or simulations.

## Naming Convention

Output files follow this pattern:
`{input_filename_base}_{report_type}_{timestamp}.{format}`

- **`{input_filename_base}`**: The name of your input JSON file (e.g., `input`).
- **`{report_type}`**: Either `single` or `simulation`.
- **`{timestamp}`**: The date and time of the run (e.g., `YYYYMMDD_HHMMSS`).
- **`{format}`**: Either `json` or `csv`.

**Example:** `input_simulation_20250503_103000.csv`

Files are saved in the same directory as the input JSON file.

## File Formats

1.  **JSON Format (`.json`)**
    *   Contains the full, detailed report data.
    *   Includes all global variables used (initial values for single reports, potentially evolved values for simulations).
    *   Structured breakdown of costs by category and resource.
    *   Structured breakdown of income by resource.
    *   Total cost, total income, and net result.
    *   For simulations, this structure might be nested per period or represent the final state depending on implementation.
    *   Useful for programmatic analysis.

2.  **CSV Format (`.csv`)**
    *   Provides a human-readable, tabular format.
    *   Easy to open in spreadsheet software (Excel, Google Sheets, etc.).
    *   **Single Report**: Rows for each cost/income resource, columns for Type, Category, Resource, Value, Use Case, Unit, Calculation Method, Billing Method.
    *   **Simulation Report**: Similar rows, but includes columns for each period (`Period 1`, `Period 2`, etc.) showing the value of each resource in that period. Also includes summary rows for Total Cost, Total Income, and Net Result per period.
