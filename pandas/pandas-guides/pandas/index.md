# pandas 3.1 guide: migrating from 2.x, and the PyArrow backend

Read this file, then **only** the file(s) your task needs. Versions checked 2026-12-10. Every behaviour marked here was run on pandas 2.3.3 and 3.1.2 side by side (Python 3.13, NumPy 2.5.5, PyArrow 26.0.1).

## Target versions
| Package | Version |
|---|---|
| `pandas` | 3.1.2 (PyPI, 2026-11-30; Python >= 3.11) |
| `numpy` | >= 2.0.2 required by 3.1 (NumPy 1.x dropped in 3.1) |
| `pyarrow` | >= 16.0.0 for 3.1. **Optional**, not installed with pandas: `pip install "pandas[pyarrow]"` or add `pyarrow` yourself |
| `python-dateutil` | >= 2.9.0 |
| `pytz` | no longer a dependency (3.0); `pandas[timezone]` if code still imports it |

Release dates: 2.3.0 2025-06, 2.3.3 2025-09, **3.0.0 2026-01-21**, 3.0.6 last 3.0.x, **3.1.0 2026-10-22**, 3.1.2 2026-11-30.

Check the project's lock file first. If it pins pandas 2.x, follow it and say so; don't upgrade unasked. Code here that must also run on 2.x says so.

## Labels used in this guide
- **[silent]** runs without error or default-visible warning but gives a different result than on 2.x. These are the dangerous ones.
- **[raises]** 2.x warned with `FutureWarning`; 3.x raises. Loud, easy to find with tests.
- **[warns]** still works on 3.1 but emits `Pandas4Warning` (a `DeprecationWarning`, **hidden by default** outside `__main__`); will change in 4.0.

## Always
1. Strings are `str` dtype, not `object`. Never test `dtype == object` to find text columns; use `pd.api.types.is_string_dtype(s.dtype)` (true for `object` on 2.x and `str` on 3.x; pass the dtype, not the Series). Missing values in `str` columns are `NaN`, never `None` (strings.md).
2. Never assign through two indexers (`df["a"][mask] = v`, `df.loc[i]["a"] = v`, `df["a"].fillna(..., inplace=True)`): it **never** updates `df` in 3.x. Use one `df.loc[rows, "a"] = v` or reassign the column (copy-on-write.md).
3. A Series/DataFrame you got from another one is an independent copy for writing. Modifying it, or a row from `iterrows()`, never changes the parent. Write to the object you want changed.
4. Datetimes default to microsecond (`us`) unit. Never convert datetimes with `astype("int64")` and assume nanoseconds; use `(s - pd.Timestamp("1970-01-01")) // pd.Timedelta("1s")` or `s.dt.as_unit("ns").astype("int64")` (datetimes.md).
5. Use string names for aggregations: `agg("std")`, `agg("sum")`, never `agg(np.std)`/`agg(np.sum)`/`agg(max)`. NumPy functions now run as NumPy (`np.std` gives ddof=0) (groupby-and-reshaping.md).
6. Setting a value of another type into an existing column (`s[0] = 1.5` into int64, `df.loc[0, "c"] = 1` into `str`) raises. Cast the column first, or assign the whole column.
7. Reassign instead of `inplace=True`: `df = df.reset_index()`. In 3.1 `inplace` is deprecated on `drop`, `rename`, `reset_index`, `set_index`, `dropna`, `drop_duplicates`, `sort_values`, `sort_index`, `eval`, `query`.
8. Read the pandas warnings in tests: run pytest with `-W error::pandas.errors.PandasChangeWarning -W error::pandas.errors.ChainedAssignmentError` (upgrade-workflow.md).
9. Pass `observed=` explicitly when grouping by a categorical, and `sort=` explicitly to `concat` of `DatetimeIndex` objects.
10. Wrap literal JSON/HTML/XML/Excel data in `io.StringIO`/`io.BytesIO` before `read_json`/`read_html`/`read_xml`/`read_excel`; pass every `to_*` writer argument after the path by keyword.
11. With the PyArrow backend, missing values are `pd.NA`: comparisons give `NA`, `if x == y:` raises, and `df[~mask]` drops the missing rows. Fill or handle `NA` before branching (pyarrow-backend.md).
12. Before finishing a migration, run the test suite on 3.1 **and** compare key outputs (row counts, dtypes, a few aggregates, written files) against the 2.x run. Silent changes don't fail tests that never looked.

## Task -> file
| Task | Read |
|---|---|
| Planning or doing the 2.x -> 3.1 upgrade: order of steps, flags to try on 2.3, warnings, what to grep for | [upgrade-workflow.md](upgrade-workflow.md) |
| String columns: `str` dtype, `object` checks, `None` vs `NaN`, `astype(str)`, `.str` methods, JSON/dict output | [strings.md](strings.md) |
| Chained assignment, views vs copies, `inplace`, read-only NumPy arrays, `SettingWithCopyWarning` removal | [copy-on-write.md](copy-on-write.md) |
| Datetime units (`us` vs `ns`), epoch/int conversion, `zoneinfo` vs `pytz`, `Day` offset and DST, frequency aliases (`M`->`ME`, `H`->`h`), parsing | [datetimes.md](datetimes.md) |
| Setting values of another dtype, silent downcasting removed, `NaN` vs `NA` in nullable dtypes, `Series[int]`, `.values` | [dtypes-and-indexing.md](dtypes-and-indexing.md) |
| groupby (`observed`, NumPy functions, `apply`, `idxmax`), `value_counts`, `concat`, `stack`, `axis=None`, `pct_change` | [groupby-and-reshaping.md](groupby-and-reshaping.md) |
| `read_csv`/`read_parquet`/`read_json`/`read_sql`, removed reader options, writers, JSON output | [io.md](io.md) |
| Moving to PyArrow-backed dtypes: `dtype_backend="pyarrow"`, `ArrowDtype`, the three string dtypes, `NA` pitfalls, merges, datetimes, interop | [pyarrow-backend.md](pyarrow-backend.md) |
| A removed or renamed API raised `AttributeError`/`TypeError` after the upgrade | [removed-apis.md](removed-apis.md) |
| Things not verified, known bugs | [open-questions.md](open-questions.md) |

## The ten silent changes most likely to bite
| # | Code that still runs | 2.x | 3.1 | File |
|---|---|---|---|---|
| 1 | `df["a"][mask] = 0`, `df["a"].fillna(0, inplace=True)` | updates `df` | `df` unchanged (warning shown) | copy-on-write.md |
| 2 | `s = df["a"]; s.iloc[0] = 0`; `for _, row in df.iterrows(): row["a"] = 0` | updates `df` | `df` unchanged, **no warning** | copy-on-write.md |
| 3 | `if df[c].dtype == object:` | true for text | false for text (`str`) | strings.md |
| 4 | `s.astype(str)` with missing values | `"nan"` / `"None"` strings | stays missing (`NaN`) | strings.md |
| 5 | `df.where(df.notna(), None)`, `to_dict()` on text | `None` | `NaN` (and `json.dumps` writes invalid `NaN`) | strings.md |
| 6 | `ts.astype("int64")`, `// 10**9` | ns since epoch | **us** since epoch (1000x smaller) | datetimes.md |
| 7 | `agg(np.std)`, `transform(np.std)` | pandas `std` (ddof=1) | NumPy `std` (ddof=0) | groupby-and-reshaping.md |
| 8 | `groupby(categorical)` | unobserved categories as rows (with warning) | dropped (`observed=True` default) | groupby-and-reshaping.md |
| 9 | `s.replace({"yes": 1, "no": 0})`, `fillna`/`ffill` on object | `int64` | `object` dtype; `select_dtypes("number")` skips it | dtypes-and-indexing.md |
| 10 | `s[0]` on an integer index; `s[1:2]` on a float index | sometimes positional | always label / always positional | dtypes-and-indexing.md |
