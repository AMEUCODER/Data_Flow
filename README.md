# Data_Flow

Data flow from zero to mastery: process, clean, transform, filter, merge and analyse data with pandas.

## What's inside

| Folder | Content |
|---|---|
| [`09_projects/titanic analysis/`](09_projects/titanic%20analysis/) | Titanic survival analysis notebook (`Data_Flow.ipynb`) and its dataset (`Titanic.csv`) |

### Titanic analysis

The notebook (comments in French) walks through a complete small analysis:

1. Load the CSV and explore it (`head`, `shape`, `info`, `describe`)
2. Find missing values and duplicates, fill missing ages with the median, drop duplicates
3. Select columns and filter rows with combined conditions, then sort
4. Create a `FamilySize` column and compute survival rates per class
5. Plot results with seaborn: survival by class and sex, age distribution, fare by class

## Run it

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook "09_projects/titanic analysis/Data_Flow.ipynb"
```

## To do

- [ ] Add the lesson folders that lead up to `09_projects` (loading, selecting, transforming, merging, grouping and so on)
- [ ] Add a `requirements.txt`
- [ ] Add pandas cheatsheets
- [ ] Add exercises with solutions for each lesson
- [ ] Add more projects, for example retail data cleanup
- [ ] Add a short conclusion to the Titanic notebook with the main findings
