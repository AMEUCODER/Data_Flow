# Cheatsheet - Basics

## Create
| Task | Code |
|------|------|
| Series | `pd.Series([1, 2, 3], index=["a", "b", "c"])` |
| DataFrame from dict | `pd.DataFrame({"a": [1, 2], "b": [3, 4]})` |

## Read / write
| Task | Code |
|------|------|
| Read CSV | `pd.read_csv("f.csv", sep=",", usecols=[...], nrows=100, parse_dates=["date"])` |
| Read Excel | `pd.read_excel("f.xlsx", sheet_name="Sheet1")` |
| Read JSON | `pd.read_json("f.json")` |
| Write CSV | `df.to_csv("out.csv", index=False)` |
| Write Parquet | `df.to_parquet("out.parquet")` |

## Inspect
| Task | Code |
|------|------|
| First / last / random rows | `df.head()`, `df.tail()`, `df.sample(5)` |
| Structure | `df.info()`, `df.shape`, `df.dtypes`, `df.columns` |
| Summary stats | `df.describe()` |
| Missing values | `df.isna().sum()` |

## Select
| Task | Code |
|------|------|
| One column (Series) | `df["a"]` |
| Several columns | `df[["a", "b"]]` |
| By label | `df.loc[row, col]` |
| By position | `df.iloc[row, col]` |
| Row slice | `df.iloc[0:5]` (end excluded) / `df.loc["x":"y"]` (end included) |

## Filter
| Task | Code |
|------|------|
| Condition | `df[df["a"] > 5]` |
| Several conditions | `df[(df["a"] > 5) & (df["b"] == "x")]` |
| In a list | `df[df["a"].isin([1, 2])]` |
| Range | `df[df["a"].between(1, 5)]` |
| Query | `df.query("a > 5 and b == 'x'")` |

## Sort / index
| Task | Code |
|------|------|
| Sort | `df.sort_values(["a", "b"], ascending=[True, False])` |
| Top n | `df.nlargest(5, "a")` |
| Set / reset index | `df.set_index("a")`, `df.reset_index(drop=True)` |

## Stats
| Task | Code |
|------|------|
| Mean / median / sum | `df["a"].mean()`, `.median()`, `.sum()` |
| Counts | `df["a"].value_counts(normalize=True)` |
| Unique | `df["a"].unique()`, `df["a"].nunique()` |
| Correlation | `df.corr(numeric_only=True)` |

## Types
| Task | Code |
|------|------|
| Cast | `df["a"].astype("float")` |
| To datetime | `pd.to_datetime(df["d"], errors="coerce")` |
| To numeric | `pd.to_numeric(df["a"], errors="coerce")` |
| Category | `df["a"].astype("category")` |

## Gotchas
- `df["a"]` is a Series, `df[["a"]]` is a DataFrame.
- Use `&`, `|`, `~` with parentheses, not `and`, `or`, `not`.
- `loc` slices include the end, `iloc` slices exclude it.
