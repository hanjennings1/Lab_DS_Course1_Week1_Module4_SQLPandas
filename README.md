# SQL-Style Syntax with Pandas

A lab exploring three ways to filter and query a pandas DataFrame — boolean slicing, `.query()` / `.eval()`, and SQL via `pandasql` — using the Titanic passenger dataset.

## Scenario

Acting as a data analyst for a cruise line, the goal is to look at which factors affected passenger survival on the Titanic, to inform a safety-focused marketing campaign.

## What's covered

| Part | Technique | Task |
|---|---|---|
| 1 | `pd.read_csv` | Load `titanic.csv` into a DataFrame |
| 2 | Boolean slicing | Split passengers into women & children vs. adult males, and first class vs. everyone else; compare survival with histograms |
| 3 | `.query()` | Filter by `PassengerId`; rebuild the women & children slice with a query string |
| 4 | `.eval()` | Create an `Age_x_Fare` column |
| 5 | `pandasql` | Run SQL `SELECT` / `WHERE` / `LIMIT` queries directly against the DataFrame |
| 6 | SQL `GROUP BY` | Count female survivors and casualties by passenger class |

## Key findings

- Women and children survived at a much higher rate than adult men.
- First-class passengers were more likely to survive than not; other classes were more likely not to.
- Among women, class mattered a lot: nearly all first- and second-class women survived, while third-class women died about as often as they survived.

## Data notes

- `Pclass` is stored as text (`'1'`, `'2'`, `'3'`), and 49 rows have `'?'` for an unknown class, so comparisons use strings (e.g. `Pclass == '1'`).
- Some passengers have no recorded `Age`, so they appear as `NaN` in age-based results.

## Files

- `SQLPandasLab.ipynb` — the completed notebook
- `titanic.csv` — the dataset

## Requirements

`pandas`, `numpy`, `matplotlib`, `pandasql`

```bash
pip install pandas numpy matplotlib pandasql
```