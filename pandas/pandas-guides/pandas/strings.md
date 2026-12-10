# Strings: the default `str` dtype

Read when: code touches text columns, checks dtypes, compares with `None`, calls `astype(str)`, uses `.str` methods, or serialises text columns (dict/JSON/SQL).

## What changed (3.0)
- Text inferred anywhere (constructors, `read_csv`, `read_parquet`, `read_sql`, `json_normalize`, `apply`/`map` returning strings, `astype(str)`, index and column labels) gets dtype **`str`** instead of `object`.
- `str` is `pd.StringDtype(na_value=np.nan)`: PyArrow storage if `pyarrow` is installed (`dtype.storage == "pyarrow"`), else Python storage. Same behaviour, different speed and memory (100k short strings: 5.5 MB as `object`, 1.4 MB as `str` with PyArrow).
- It holds only strings and missing values. The missing value is always `NaN` (`float`), whatever you put in (`None`, `pd.NA`, `np.nan`).
- Mixed columns (`["a", 1]`), bytes, and columns with no inferrable values stay `object`. `pd.Series([])` is still `object`.
- Not to be confused with the opt-in `"string"` dtype (`pd.StringDtype()`, missing value `pd.NA`) and `pd.ArrowDtype(pa.string())`: see pyarrow-backend.md.

## Rules
- Detect text columns with `pd.api.types.is_string_dtype(col.dtype)` or `col.dtype == "str"` (3.x only). `col.dtype == object` is **false** for text in 3.x.
- Select them with `df.select_dtypes(include=["object", "string"])` (both versions) or `include="str"` (3.x only; raises `TypeError` on 2.x).
- Test for missing with `pd.isna(x)` / `s.isna()`, never `x is None` or `x == np.nan`.
- Use `s.map(str)` if you really want `"nan"` strings; `s.astype(str)` now keeps missing values missing.
- Need Python objects (`None`, mixed types, dicts) in a column? Make it `object` explicitly first: `s = s.astype(object)`.
- Turning results into JSON/dicts for an API: use `df.to_json()` (writes `null`), or convert missing to `None` on an `object` copy (see "Getting `None` back").

## Silent changes
| Code | 2.3 | 3.1 |
|---|---|---|
| `s.dtype == object`, `s.dtype == "O"`, `is_object_dtype(s)` | `True` | `False` **[silent]** |
| `df.dtypes == object` loops to find text columns | finds them | finds nothing (or only mixed columns) **[silent]** |
| `pd.Series([1.5, np.nan]).astype(str)` | `['1.5', 'nan']` | `['1.5', nan]` **[silent]** |
| `pd.Series(["a", None], dtype=object).astype(str)` | `['a', 'None']` | `['a', nan]` **[silent]** |
| `(s.astype(str) == "nan").sum()` | counts missing | 0 **[silent]** |
| `pd.Series(["a", None])[1] is None` | `True` | `False` (it is `nan`) **[silent]** |
| `[x is None for x in s]`, `s.tolist()` | `None` in output | `nan` in output **[silent]** |
| `s.isin([np.nan])` | `False` for missing | `True` **[silent]** |
| `s.str.contains("a")` with missing values | `[True, None]` (`object`) | `[True, False]` (`bool`) **[silent]** |
| `s[s.str.contains("a")]` with missing values | raises `ValueError` | works; missing rows dropped **[silent]** |
| `s[~s.str.contains("a")]` with missing values | raises `TypeError` | works; **missing rows included** **[silent]** |
| `df.to_dict("records")` / `s.to_dict()` | `None` | `nan` **[silent]** |
| `json.dumps(df.to_dict("records"))` | `{"a": null}` | `{"a": NaN}` (invalid JSON) **[silent]** |
| `df.where(df.notna(), None)` on a text column | `None` | still `nan` **[silent]** |
| `s.to_numpy()` | `['a', None]` | `['a', nan]` **[silent]** |
| `read_sql(...)` text column with NULL | `None` | `nan` **[silent]** |
| `s.memory_usage(deep=True)` | large | ~4x smaller (PyArrow) |
| `pd.Series(["a", "b"]).values` | `numpy.ndarray` | `ArrowStringArray` (use `.to_numpy()`) |
| `pd.Categorical` `astype(str)` with NaN | `'nan'` string | `nan` |
| `s.str.decode("utf8")` | `object` | `str` |

`.str.contains`/`startswith`/`endswith`/`match` on `str` return a plain `bool` Series with missing -> `False`. Pass `na=` to choose, and note `~` then turns missing into `True`:

```python
import pandas as pd

s = pd.Series(["ab", None, "cd"])                  # 3.x results; on 2.x the first three lines raise
s[s.str.contains("a")].tolist()              # ['ab']
s[~s.str.contains("a")].tolist()             # [nan, 'cd']   <- missing row kept
s[~s.str.contains("a") & s.notna()].tolist() # ['cd']
s.str.contains("a", na=True).tolist()        # [True, True, False]
```

## Changes that raise
| Code | 2.3 | 3.1 |
|---|---|---|
| `s[1] = 2.5` / `df.loc[0, "c"] = 1` into a `str` column | silently becomes `object` | `TypeError: Invalid value '2.5' for dtype 'str'` **[raises]** |
| `np.issubdtype(s.dtype, np.object_)` and other NumPy calls given `s.dtype` | works | `TypeError: Cannot interpret '<StringDtype(na_value=nan)>' as a data type` |
| `pd.Series(["\ud83d"])` (lone surrogate) | `object` | `UnicodeEncodeError` with PyArrow storage; pass `dtype=object` |
| `s.prod()` on strings | sometimes returns a string | `TypeError` |
| `select_dtypes(include="str")` | `TypeError` on 2.x | works on 3.x |

## Still works, but warns **[warns]**
- `select_dtypes(include="object")` still returns `str` columns too, with `Pandas4Warning` ("For backward compatibility, 'str' dtypes are included ..."). In 4.0 it will return only real `object` columns. Same for `exclude="object"` (3.1).
- `s.fillna(0)` on a `str` column returns an `object` column with `Pandas4Warning`; in 4.0 it will raise. Cast first: `s.astype(object).fillna(0)`.
- `pd.options.future.infer_string = False` restores `object` inference in 3.x, with a `Pandas4Warning`; the option is removed in 4.0. Use only as a temporary escape hatch.

## Unchanged (don't "fix" these)
- `s == "a"` with missing values gives `False`, `s != "a"` gives `True` (as before).
- `s + "x"`, `.str.upper()`, `.str.len()` (float64 with NaN), `.str.split()`, `.str.cat()`, groupby on text keys, `sum()` (concatenation), `astype(int)` of digit strings.
- `to_csv`, `to_json` and `to_sql` write missing text as empty field / `null` / SQL `NULL`, as before.
- Regex flavour: 3.0 with PyArrow storage briefly differed from Python's `re` (`\d`/`\w`/`\s` ASCII-only, `$` before newline, `\u` escapes). 3.1 restored `re` semantics for these. If you pin 3.0.x, test regexes with non-ASCII text.

## Getting `None` back (APIs, JSON, databases)
```python
import json
import numpy as np
import pandas as pd

df = pd.DataFrame({"name": ["x", None], "score": [1.5, None]})

# 1. Let pandas write JSON: missing -> null in every column
df.to_json(orient="records")                                   # '[{"name":"x","score":1.5},{"name":null,"score":null}]'

# 2. Python dicts with None (object copy first; str columns can't hold None)
records = df.astype(object).where(df.notna(), None).to_dict("records")
json.dumps(records)                                            # '[{"name": "x", "score": 1.5}, {"name": null, "score": null}]'

# 3. Same, shorter (also gives object columns)
records = df.replace({np.nan: None}).to_dict("records")
```

## Writing code that works on 2.x and 3.x
```python
import pandas as pd
from pandas.api.types import is_string_dtype

df = pd.DataFrame({"name": ["x", None], "n": [1, 2]})
text_cols = [c for c in df.columns if is_string_dtype(df[c].dtype)]   # ['name'] on 2.3 and 3.1
df.select_dtypes(include=["object", "string"]).columns.tolist()       # ['name'] on both
pd.Series([1.5, None]).map(str, na_action="ignore").tolist()          # ['1.5', nan] on both
pd.Series(["a", None], dtype="str").dtype                              # object on 2.x, str on 3.x
```
`dtype="str"` in a constructor is safe on 2.x (it means `object` there), but `astype("str")` on 2.x stringifies missing values; use `map(str, na_action="ignore")` when both versions must agree.
