The application includes an interactive web dashboard built with Streamlit (`app.py`).

## Online Access

The dashboard is available online at:
```
https://costsimulator.02loveslollipop.uk/
```

**Important notes about the online version:**
* If the webpage isn't used for 15 minutes, the server will automatically shut off and your simulation will be lost
* When accessing after server shutdown, the power-up process takes approximately 30-60 seconds
* For professional use, longer simulations, or higher performance, it's recommended to run the dashboard locally as described below

## Running the Dashboard Locally

Ensure you have installed dependencies (`pip install -r requirements.txt`). Then run:

```bash
streamlit run app.py
```

This will open the dashboard in your web browser.

## Features

1.  **File Upload**: Upload your `input.json` configuration file.
2.  **Parameter Adjustment (Sidebar)**:
    *   Modify the initial values of global constants and variables defined in your uploaded JSON.
    *   Changes here act as overrides for the simulation run.
3.  **Forecast Periods**: Set the number of periods (months) for the simulation.
4.  **Run Calculation/Simulation**: Based on the number of periods set:
    *   **Single Period**: Displays a summary and detailed breakdown of costs and income for one period using the (potentially overridden) initial values.
    *   **Multi-Period Simulation**: Runs the simulation for the specified number of periods, applying growth rates. Displays:
        *   Overall simulation summary (total income, cost, net result).
        *   An interactive plot showing Total Cost, Total Income, and Net Result over time.
        *   Detailed breakdowns available in tabs:
            *   **Select Period**: Choose any period to see its detailed report.
            *   **Final Period Accumulated**: Shows the state at the end of the simulation.
            *   **Initial Period**: Shows the state at the beginning of the simulation.
5.  **Detailed Reports**: DataFrames showing the breakdown of costs and income by category and resource, including use case, calculation method, and billing method.
6.  **Calculation Logs**: An expandable section shows logs generated during the calculation process, useful for debugging.
7.  **Error Handling**: Displays errors encountered during JSON parsing or calculation, along with tracebacks.
8.  **Caching**: Simulation results are cached in the session. If you don't change the input file, forecast periods, or global overrides, the dashboard will use the cached results instead of re-running the simulation.
