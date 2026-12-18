# Pandas graded assignment

A Jupyter notebook working through pandas fundamentals ("The Mental Model").

- Loads a sample SaaS accounts dataset (`saas.xlsx`) with `pd.read_excel(..., dtype=str)` to inspect raw values, such as duplicate accounts and mixed timestamp formats.
- **Q1:** index alignment. Adding two Series with partly overlapping indices returns the union of labels, with `NaN` where a label exists in only one Series.

**Tools:** Python, pandas, Jupyter.

The dataset `saas.xlsx` is in this folder, so the notebook runs as is.
