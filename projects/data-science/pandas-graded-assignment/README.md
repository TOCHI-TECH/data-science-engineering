# Pandas graded assignment

A Jupyter notebook working through pandas fundamentals ("The Mental Model").

- Loads a sample SaaS accounts dataset (`saas.xlsx`) with `pd.read_excel(..., dtype=str)` to inspect raw values, such as duplicate accounts and mixed timestamp formats.
- **Q1:** index alignment. Adding two Series with partly overlapping indices returns the union of labels, with `NaN` where a label exists in only one Series.

**Tools:** Python, pandas, Jupyter.

> The source Excel file is not in this repo, so the first cells need it placed next to the notebook to re-run.
