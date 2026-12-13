# Data_Flow

Data flow from zero to mastery: process, clean, transform, filter, merge and analyse data with pandas.

## What's inside

| Folder | Content |
|---|---|
| [`01_basics/`](01_basics/) | 13 introductory pandas notebooks (`01_what_is_pandas.ipynb` to `13_mini_project.ipynb`), `cheatsheet_basics.md`, `exercises/`, and `solutions/` |
| [`02_basics/`](02_basics/) | Data cleaning lessons (planned) |
| [`03_transforming/`](03_transforming/) | Data transformation lessons (planned) |
| [`09_projects/titanic analysis/`](09_projects/titanic%20analysis/) | Titanic survival analysis notebook (`Data_Flow.ipynb`), dataset (`Titanic.csv`), and `requirements.txt` |

### Titanic analysis

The notebook (comments in French) walks through a complete exploratory analysis:

1. Load the CSV and explore it (`head`, `shape`, `info`, `describe`)
2. Find missing values and duplicates, fill missing ages with the median, drop duplicates
3. Select columns and filter rows with combined conditions, then sort
4. Create a `FamilySize` column and compute survival rates per class
5. Plot results with seaborn: survival by class and sex, age distribution, fare by class

## Run it

```bash
pip install -r "09_projects/titanic analysis/requirements.txt"
jupyter notebook "09_projects/titanic analysis/Data_Flow.ipynb"
```

## To do

- [x] Add a `requirements.txt`
- [ ] Add the remaining lesson folders leading up to `09_projects` (`02_basics`, `03_transforming`, aggregation, combining, time series)
- [ ] Add pandas cheatsheets across all modules (`01_basics/cheatsheet_basics.md` is included)
- [ ] Add exercises with solutions for each remaining lesson
- [ ] Add more projects, for example retail data cleanup
- [ ] Add a short English summary / conclusion to the Titanic notebook with the main findings
