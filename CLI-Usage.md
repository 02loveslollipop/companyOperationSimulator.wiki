# CLI Usage

The cost calculator provides a command-line interface (`cli.py`) for generating reports and running simulations.

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Commands

The CLI tool provides two main commands:

1.  **Generate a single cost report**:
    Calculates costs and income for a single period based on the initial values in the JSON file, potentially overridden by command-line arguments.

    ```bash
    python cli.py single <your-input-file>.json [--variables NAME=VALUE...]
    ```
    *   **`<your-input-file>.json`**: Path to your input JSON configuration file.
    *   **`--variables NAME=VALUE`** or **`-v NAME=VALUE`**: Override the starting value of a global variable (const or variable). Can be used multiple times.

    **Examples:**
    ```bash
    # Basic usage
    python cli.py single input.json

    # Override 'users' and 'buses'
    python cli.py single input.json --variables users=50000 --variables buses=150

    # Short form override
    python cli.py single input.json -v users=100000 -v rides_per_user=3
    ```

2.  **Run a simulation over multiple periods**:
    Calculates costs and income over a specified number of periods, applying growth rates and increments defined for global variables.

    ```bash
    python cli.py simulate <your-input-file>.json [--periods NUMBER]
    ```
    *   **`<your-input-file>.json`**: Path to your input JSON configuration file.
    *   **`--periods NUMBER`** or **`-p NUMBER`**: The number of periods (e.g., months) to simulate. Defaults to 12 if not specified.

    **Examples:**
    ```bash
    # Simulate for default 12 periods
    python cli.py simulate input.json

    # Simulate for 24 periods
    python cli.py simulate input.json --periods 24

    # Simulate for 36 periods (short form)
    python cli.py simulate input.json -p 36
    ```

## Output

Both commands generate output files. See [[Output Files|Output-Files]].
