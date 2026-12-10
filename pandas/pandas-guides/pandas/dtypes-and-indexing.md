# Dtypes and indexing: no upcasting, no silent downcasting, label-based `[]`

Read when: code sets values into existing columns, relies on `replace`/`fillna`/`ffill` producing numbers, uses nullable dtypes (`Int64`, `Float64`), or indexes a Series with `s[0]`/`s[a:b]`.

## Setting a value of another dtype raises (PDEP-6) **[raises]**
In 2.x, writing an incompatible value into part of a column silently changed the column's dtype (with a `FutureWarning` in 2.1+). In 3.x it raises `TypeError: Invalid value ... for dtype ...`.

| Code | 2.3 | 3.1 |
|---|---|---|
| `s = pd.Series([1, 2, 3]); s[0] = 1.5` | becomes `float64` | `TypeError` |
| `df.loc[0, "a"] = "x"` (int column) | becomes `object` | `TypeError` |
| `df.loc[:, "a"] = [1.5, 2.5]` (int column) | becomes `float64` | `TypeError` |
| `s[1] = 2.5` (`str` column) | becomes `object` | `TypeError` |
| `s[0] = np.nan` (int column) | `float64` | `float64` (still allowed) |
| `df["a"] = [1.5, 2.5]` (whole-column assignment) | new dtype | new dtype (allowed: it replaces the column) |

Fix: cast first (`df["a"] = df["a"].astype("float64")`, `.astype(object)`), or assign the whole column. Exception kept: putting `NaN` into an int column still upcasts to `float64`.

Deprecated in 3.1 **[warns]**: the same silent upcasting when **adding** a new row/label (`s.loc["new"] = "x"` on an int Series), `reindex(fill_value=...)` and `shift(fill_value=...)`/`unstack(fill_value=...)` with a value the dtype can't hold, `fillna` with an incompatible value, and `s.at["missing_key"] = v` (use `.loc`).

## No more silent downcasting **[silent]**
2.x quietly converted `object` results back to numbers after `replace`, `fillna`, `ffill`, `bfill`, `where`, `mask`, `clip`, `interpolate`. 3.x keeps the dtype the operation produced.

```python
import pandas as pd

df = pd.DataFrame({"ans": ["yes", "no"], "n": [1, 2]})
df["ans"] = df["ans"].replace({"yes": 1, "no": 0})
df["ans"].dtype                          # 2.3: int64    3.1: object
df.select_dtypes("number").columns.tolist()    # 2.3: ['ans', 'n']   3.1: ['n']   <- column silently skipped
df.mean(numeric_only=True).index.tolist()     # 2.3: ['ans', 'n']   3.1: ['n']

raw = pd.Series(["yes", "no"])
raw.replace({"yes": 1, "no": 0}).infer_objects().dtype   # fix: int64 on both versions
raw.map({"yes": 1, "no": 0}).dtype                       # or map: int64 on both versions
```
Same for `pd.Series([1, None], dtype=object).fillna(0)` / `.ffill()`: `int64` in 2.3, `object` in 3.1. Add `.infer_objects()` or `.astype(...)` after any `replace`/`fillna`/`ffill` that is meant to produce numbers, then check `df.dtypes`. `object` numeric columns still sum, but are slow, are skipped by `numeric_only=True` and `select_dtypes("number")`, and break NumPy/sklearn code.

## `Series[...]` with integers is always by label **[raises]/[silent]**
| Code | 2.3 | 3.1 |
|---|---|---|
| `s = pd.Series([10, 20, 30], index=["a", "b", "c"]); s[0]` | `10` (positional fallback + warning) | `KeyError: 0` **[raises]** |
| `s[0]` with integer index `[2, 1, 0]` | `30` (label) | `30` (label, unchanged) |
| `s[1:2]` with float index `[1.0, 2.0, 3.0]` | label slice -> `[10, 20]` | **positional** slice -> `[20]` **[silent]** |
| `s[1:2]` with integer or string index | positional | positional (unchanged) |

Rule: use `s.iloc[0]` for positions and `s.loc[key]` for labels. Never `s[int]`.

Also gone: `int(s)`, `float(s)` on a 1-element Series (`TypeError`; use `int(s.iloc[0])`), `s.bool()` / `df.bool()`, `s.ravel()`, `s.view()`.

## `NaN` and `NA` in nullable and PyArrow dtypes **[silent]**
For `Float64`, `Int64`, `boolean` (NumPy-nullable) and all `[pyarrow]` dtypes, `NaN` is now treated as missing everywhere, including NaN produced by arithmetic:

```python
import numpy as np
import pandas as pd

s = pd.Series([0.0, np.nan], dtype="Float64")
(s / 0).tolist()          # 2.3: [nan, <NA>] and (s/0).isna() -> [False, True]
                          # 3.1: [<NA>, <NA>] and .isna() -> [True, True]
```
`pd.options.future.distinguish_nan_and_na = True` (experimental) restores a separate `NaN`. Plain `float64` columns are unaffected (`NaN` is their missing value).

## `.values`, `.array`, `.to_numpy()`
| Dtype | `.values` 3.1 |
|---|---|
| int/float/bool/`datetime64` (NumPy) | ndarray (read-only if shared, copy-on-write.md) |
| `str`, `category`, `Int64`, `[pyarrow]` | ExtensionArray (not ndarray) |
| tz-aware datetime, period, interval | ndarray as before, plus `Pandas4Warning`; in 4.0 the ExtensionArray **[warns]** |

Use `.to_numpy()` when you need NumPy and `.array` when you want the pandas array; avoid `.values`.

## Other indexing and constructor changes
| Code | 2.3 | 3.1 |
|---|---|---|
| `df.iloc[pd.Series([True, False])]` (boolean Series) | `NotImplementedError` | allowed (NumPy bool arrays worked on both) |
| `df[[True, False]]`-style mask passed to `df.filter(...)` | selects labels | selects labels + `UserWarning` (3.1); use `df.filter(cond=mask)` |
| `pd.DataFrame([[1, 2], [3]])` (ragged rows) | pads with NaN | pads + `Pandas4Warning` **[warns]** |
| tuple keys in `resample(...)[("a", "b")]` | selects columns | `Pandas4Warning`; use a list |
| logical ops with lists: `s & [True, False]` | works | `TypeError`; wrap in `np.array` or `pd.Series` |
| arithmetic with `tuple`/`range` (`s + (1, 2)`) | element-wise | element-wise + `Pandas4Warning` (3.1); use a list or array |
| `df.sum(axis=1)` with bool + numeric columns | object path | NumPy dtype (3.1): may overflow ints |
