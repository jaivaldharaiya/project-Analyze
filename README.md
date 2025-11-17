# Python Data Processor with CI/CD

## Summary
This project demonstrates a Python application that processes tabular data from a CSV file (`data.csv`), aggregates it by specific criteria, and outputs the result as a JSON file (`result.json`). The entire process, from linting to data generation and publication, is automated through a GitHub Actions workflow, which deplys the `result.json` file to GitHub Pages for easy access.

## Setup
To run this project locally or understand its structure:

1.  **Clone the Repository:**
    bash
    git clone https://github.com/your-username/your-repository-name.git
    cd your-repository-name
    
2.  **Prerequisites:**
    -   Python 3.11+
    -   Pandas 2.3
    -   Ruff (for linting)
3.  **Local Environment Setup (Optional, but recommended):**
    bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows, use `.\.venv\Scripts\activate`
    pip install pandas==2.3 ruff
    
4.  **Data File:**
    Ensure `data.csv` is present in the root directory alongside `execute.py`. This file serves as the input for the Python script.

## Usage
### Local Execution
To generate `result.json` locally:

1.  Navigate to the project root.
2.  Run the Python script:
    bash
    python execute.py > result.json
    
    This command will execute `execute.py`, which reads `data.csv`, processes it, and prints the aggregated JSON output to standard output. The `> result.json` redirects this output into a new file named `result.json`.

### CI/CD Automation (GitHub Actions)
The project includes a GitHub Actions workflow that automates the entire process:

-   **Trigger:** Pushing changes to the `main` branch or opening a pull request targeting `main`.
-   **Steps:**
    1.  Checks out the repository.
    2.  Sets up Python 3.11.
    3.  Installs `pandas==2.3` and `ruff`.
    4.  Runs `ruff check` on `execute.py` to ensure code quality.
    5.  Executes `execute.py` and generates `result.json`.
    6.  Uploads `result.json` as a GitHub Pages artifact.
    7.  Deploys the `result.json` to GitHub Pages, making it publicly accessible at `https://your-username.github.io/your-repository-name/result.json`.

## Code Explanation
-   **`execute.py`**: This Python script is the core logic. It utilizes the `pandas` library to:
    -   Read `data.csv` into a DataFrame.
    -   Group the data by the `'name'` column.
    -   Calculate the sum of the `'value'` for each group.
    -   Convert the aggregated result into a JSON array of objects and print it to standard output.
    -   Includes basic error handling for `FileNotFoundError` and other unexpected exceptions.
-   **`data.csv`**: This CSV file is the input dataset for `execute.py`. It contains `id`, `name`, and `value` columns.
-   **`.github/workflows/ci.yml`**: This YAML file defines the GitHub Actions workflow for continuous integration and deployment. It orchestrates the linting, script execution, and deployment to GitHub Pages. Notably, `result.json` is generated during this CI step and *not* committed to the repository.

## License
This project is licensed under the MIT License. See the repository for full license text.