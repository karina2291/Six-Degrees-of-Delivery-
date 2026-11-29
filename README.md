# Six-Degrees-of-Delivery-
Business Analytics &amp; AI Final Project — UTSA Fall 2026
## Data load

The data comes from the course Olist PostgreSQL database. The query is in
[`sql/olist_analysis_data.sql`](sql/olist_analysis_data.sql).

The query returns one row per delivered order, using the most recently
answered review. It keeps orders with both delivery dates and a recorded
freight value for every item. Reviews with 1–2 stars are coded as
`negative_review = 1`. Reviews with 3–5 stars are coded as `0`.

The current query was verified in DBeaver. It returns 95,824 unique orders,
including 12,272 with a negative review (12.8%).
# Six-Degrees-of-Delivery-BAN 5003
Business Analytics & AI Final Project — UTSA Fall 2026

### Putting this here for Tej. Will remove afterwards.


## Title & Summary
> (NEED AGREEMENT) - What Factors Best Predict Negative Reviews?
> (NEED AGREEMENT) - This project analyzes Olist order and shipping data using logistic regression to identify the strongest predictors of negative reviews (1–2 stars) so at-risk orders can be flagged for proactive customer support.
  
## Install
> [TBD - How to install dependencies - requirements.txt]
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
> [TBD - How to load the data SQL pulls (.sql file names, how to run them, row counts]

SQL queries used to extract data are located in notebooks/sql/olist_analysis_data.sql 

## Run the Analysis
> [TBD - How to run the analysis end-to-end]
  Open the Jupyter notebook in notebooks/
  Select the appropriate Python kernal
  Run all cells in order
  Review generated results in outputs/
>
A random seed of 42 is used in the analysis to make random results identical everytime.
```python
import numpy as np
np.random.seed(42)
```
 The parameter random_state= 42 is used

 Python dependencies were generated using:
```bash
pip freeze > requirements.txt
```
## Where the Results Live
> [TBD - How to find each result in the write-up]

  data/ — raw inputs (gitignored if >50MB)
  src/ or notebooks/ — all analysis code
  outputs/ — generated results and charts
