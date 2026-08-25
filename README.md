# Disability Employment by State

This repository contains state-level statistics on employment among people with disabilities in the United States.

## Dataset

The dataset is stored in:

`disability_employment_by_state.csv`

It contains 15 state-level records and five variables describing disability employment and population statistics for 2023.

## Columns

- `state` — U.S. state name
- `year` — Year the data refers to
- `labor_force_participation_rate` — Percentage of working-age people with disabilities who are participating in the labor force
- `employment_rate` — Percentage of working-age people with disabilities who are employed
- `population_with_disability` — Estimated number of people with a disability in the state

## Example

The dataset can be loaded in Python with pandas:

```python
import pandas as pd

df = pd.read_csv("disability_employment_by_state.csv")

print(df.head())
