# Six-Degrees-of-Delivery-BAN 5003
Business Analytics & AI Final Project — UTSA Fall 2026

### Putting this here for Tej. Will remove afterwards.


## Title & Summary
What Factors Best Predict Negative Reviews?

This project analyzes Olist order and shipping data using logistic regression to identify the strongest predictors of negative reviews (1–2 stars) so at-risk orders can be flagged for proactive customer support.
  
## Install
Clone the repository and open in VS code.

Create a virtual environment:
```bash
python -m venv .venv
```
Activate the virtual environment in Windows PowerShell:
```powershell
.\.venv\Scripts\Activate.ps1
```
Install the required Python libraries in the terminal using:
```bash
pip install -r requirements.txt
```
## Data Load
The notebook runs [`sql/olist_analysis_data.sql`](sql/olist_analysis_data.sql) against the course Olist PostgreSQL database. The verified SQL pull returned 95,824 unique delivered orders, including 12,272 with a 1–2 star review (12.8%).

For the standard course setup, open the notebook and run it directly. It uses local PostgreSQL on port 5432, database `BAN5003`, and your local username by default. You can override individual settings with `PGHOST`, `PGPORT`, `PGDATABASE`, or `PGUSER`.

For a custom connection URL, set `OLIST_DATABASE_URL` before launching VS Code or your notebook server. Use the format `postgresql+psycopg2://USER:PASSWORD@HOST:PORT/DATABASE` and URL-encode special characters in the username or password. Keep your actual credentials local.

**macOS (zsh)** (run from the repository root)

```bash
read -rs "OLIST_DATABASE_URL?Database URL: "
export OLIST_DATABASE_URL
code .
```

**Windows PowerShell** (run from the repository root)

```powershell
$env:OLIST_DATABASE_URL = Read-Host "Database URL" -MaskInput
code .
```

The macOS example uses zsh and the Windows example uses PowerShell 7. Launch a fresh VS Code session so the notebook kernel inherits the variable.

## Run the Analysis
Open `notebooks/logistic_regression.ipynb`, select the `.venv` kernel, and click **Restart & Run All**. The connection cell should print `Connected to PostgreSQL.` Check the data validation cell and confirm the CSVs appear in `outputs/`.

A random seed of 42 is used in the analysis to make random results identical everytime.
```python
import numpy as np
np.random.seed(42)
```
## Where the Results Live
  data/ — raw inputs (gitignored if >50MB)
  src/ or notebooks/ — all analysis code
  outputs/ — generated results and charts
