# Moving to PyArrow-backed dtypes

Read when: switching data to PyArrow dtypes (`dtype_backend="pyarrow"`, `ArrowDtype`, `"int64[pyarrow]"`), or debugging code that behaves differently on PyArrow columns.

## What "PyArrow backend" means in 3.1
Three different things, often confused:

| What | How you get it | Missing value | Status |
|---|---|---|---|
| Default `str` dtype | automatic for text in 3.x | `NaN` | PyArrow storage when `pyarrow` is installed; otherwise Python objects. All other columns stay NumPy |
| `ArrowDtype` columns: `int64[pyarrow]`, `double[pyarrow]`, `bool[pyarrow]`, `string[pyarrow]`/`large_string[pyarrow]`, `timestamp[us][pyarrow]`, `date32[day][pyarrow]`, `decimal128(p, s)[pyarrow]`, `list<...>[pyarrow]`, ... | `dtype_backend="pyarrow"`, `convert_dtypes(dtype_backend="pyarrow")`, `astype("int64[pyarrow]")`, `pd.ArrowDtype(pa.int64())` | `pd.NA` | opt-in; what this page is about |
| `"string"` / `pd.StringDtype("pyarrow")` | `dtype="string"`, `convert_dtypes()` | `pd.NA` | opt-in nullable string; results are NumPy-nullable (`boolean`, `Int64`) |

There is **no global option** to make every column PyArrow-backed (`pd.options` only has `mode.string_storage` for the `"string"` dtype). You opt in per reader call or per conversion. `pyarrow` must be installed (>= 16): `pip install "pandas[pyarrow]"`.

The three string dtypes are different dtypes: `str` != `"string"` != `ArrowDtype(pa.string())`, `.equals()` between them is `False`, and their `.str` methods return different result dtypes:

| | `str` | `"string"` | `string[pyarrow]` (`ArrowDtype`) |
|---|---|---|---|
| missing value | `nan` | `<NA>` | `<NA>` |
| `.str.contains()` | `bool` (missing -> False) | `boolean` | `bool[pyarrow]` |
| `.str.len()` | `float64` | `Int64` | `int32[pyarrow]` |

## Rules
- Opt in at the boundary: `pd.read_parquet(p, dtype_backend="pyarrow")`, `pd.read_csv(f, engine="pyarrow", dtype_backend="pyarrow")`, `read_json`/`read_sql`/`read_excel`/`to_numeric(..., dtype_backend="pyarrow")`, or `df.convert_dtypes(dtype_backend="pyarrow")` once after loading.
- **Keep datetime columns you index, resample or slice by date as NumPy `datetime64`** (see "Datetimes" below). Use PyArrow for ints/floats/bools with missing values, strings, decimals, lists, structs, dictionaries.
- Missing values are `pd.NA`: never branch on a value that may be `NA` (`if x > 0:` raises); fill or test with `pd.isna(x)` first.
- Combine masks knowing `NA` is "unknown": `df[mask]` and `df[~mask]` **both** drop rows where the mask is `NA`. Decide explicitly: `mask.fillna(False)` / `mask.fillna(True)`.
- Keep both sides of a merge/join/concat on the same backend and the same string type; check `df.dtypes` after merges.
- Hand NumPy-only libraries (scikit-learn, SciPy, matplotlib, numba) explicit arrays: `df[cols].to_numpy(dtype="float64", na_value=np.nan)`.
- After `astype`/`fillna`/`__setitem__` of floats into an `int64[pyarrow]` column, check the values: non-integral floats are **truncated silently** (bug, see below).
- Verify with `df.dtypes` after every step of a pipeline the first time; several operations quietly return NumPy dtypes.

## Turning it on
```python
import io
import pandas as pd
import pyarrow as pa

csv = "i,f,s,b,d\n1,1.5,x,True,2024-01-01\n,,,,\n3,2.5,z,False,2024-01-03\n"

df = pd.read_csv(io.StringIO(csv), dtype_backend="pyarrow")
# i int64[pyarrow], f double[pyarrow], s string[pyarrow], b bool[pyarrow], d string[pyarrow]

df = pd.read_csv(io.StringIO(csv), engine="pyarrow", dtype_backend="pyarrow")
# same, but d is date32[day][pyarrow] (PyArrow's CSV reader detects dates); faster on big files

df = pd.read_csv(io.StringIO(csv), dtype_backend="pyarrow", parse_dates=["d"])
# d is NumPy datetime64[us] (3.x; it stayed text in 2.3)

df = pd.DataFrame({"i": [1, None], "s": ["x", None]}).convert_dtypes(dtype_backend="pyarrow")
# i int64[pyarrow] (the float NaN column becomes int again), s string[pyarrow]

s = pd.Series([1, None], dtype="int64[pyarrow]")
s = pd.Series([1.5, None], dtype=pd.ArrowDtype(pa.decimal128(10, 2)))
t = pa.table({"s": ["a", None], "i": [1, None]})
t.to_pandas(types_mapper=pd.ArrowDtype)   # all ArrowDtype; pd.DataFrame.from_arrow(t) gives default (NumPy/str) dtypes
```
`engine="pyarrow"` does not support every `read_csv` option (`nrows`, `skipfooter`, ... raise `ValueError: The 'nrows' option is not supported with the 'pyarrow' engine`). `engine="pyarrow"` **without** `dtype_backend` returns NumPy/`str` dtypes. `read_parquet(dtype_backend="pyarrow")` gives `large_string[pyarrow]` text columns in 3.x (2.3: `string[pyarrow]`), which matters for merges (below). `dtype="category"` with `dtype_backend="pyarrow"` and the C engine still gives NumPy `category`.

## `NA` semantics: what silently differs from NumPy columns
```python
import numpy as np
import pandas as pd

df = pd.DataFrame({"x": pd.array([1, None, 3], dtype="int64[pyarrow]")})
m = df.x > 1                      # bool[pyarrow]: [False, <NA>, True]
df[m].x.tolist()                  # [3]
df[~m].x.tolist()                 # [1]          <- the NA row is in neither half
df[~m.fillna(False)].x.tolist()   # [1, <NA>]    <- explicit

np_df = pd.DataFrame({"x": [1, np.nan, 3]})   # NumPy float for comparison
np_df[~(np_df.x > 1)].x.tolist()  # [1.0, nan]  (NaN > 1 is False, so ~ is True)
```

| Operation | NumPy `float64` with `NaN` | `[pyarrow]` with `NA` |
|---|---|---|
| `s > 1` at a missing value | `False` | `<NA>` |
| `df[~mask]` | includes missing rows | **drops** them **[silent]** |
| `s == None`, `s == np.nan` | all `False` | all `<NA>` |
| `if s.iloc[i] > 0:` / `bool(x)` on a missing value | `False` | `TypeError: boolean value of NA is ambiguous` |
| `np.where(s > 1, a, b)` with missing | works | `TypeError` |
| `np.select([s > 2], ...)` | works | `TypeError: invalid entry 0 in condlist` |
| `[x > 0 for x in s]` | works | `TypeError` at the missing element |
| `s.sum()` / `s.mean()` all missing | `0.0` / `nan` | `0` / `<NA>` |
| `s.all(skipna=False)` with missing | `True` | `<NA>` |
| `int` column with a missing value | becomes `float64` | stays `int64[pyarrow]` |
| `s.isin([np.nan])` / `s.isin([pd.NA])` | `True` for NaN | `False` / `True` |
| element type `s.iloc[0]`, `s.tolist()` | `np.float64` | Python `int` / `NA` |
| `0.0 / 0` | `NaN` | `<NA>` (3.0+; was `NaN` in 2.x) |
| `s.to_numpy()` numeric with missing | float ndarray | `float64` with `nan` |
| `df.to_numpy()` mixed PyArrow columns | `float64` | `object` (pass `dtype="float64", na_value=np.nan`) |
| `to_dict()` / `to_json()` missing | `nan` / `null` | `None` / `null` (`json.dumps` gives valid `null`) |

Safe idioms:
```python
import numpy as np
import pandas as pd

s = pd.Series([1, None, 3], dtype="int64[pyarrow]")
labels = np.where((s > 1).fillna(False), "big", "small")      # decide what NA means
labels = (s > 1).map({True: "big", False: "small"})            # NA stays NA (object result)
X = s.to_numpy(dtype="float64", na_value=np.nan)               # for NumPy/sklearn
for x in s:
    if pd.isna(x):
        continue
    ...
```

## Silent truncation into `int64[pyarrow]` (bug in 3.1.2 and 2.3.3)
```python
import pandas as pd

s = pd.Series([1, 2], dtype="int64[pyarrow]")
s[0] = 2.7                     # no error, no warning
s.tolist()                     # [2, 2]   <- 2.7 truncated to 2
pd.Series([1, None], dtype="int64[pyarrow]").fillna(2.7).tolist()   # [1, 2]
pd.Series([1, 2], dtype="Int64")   # NumPy-nullable raises TypeError for the same s[0] = 2.7
pd.Series([2.7]).astype("int64[pyarrow]")   # raises ArrowInvalid (astype is safe)
```
Cast the column to `double[pyarrow]` before writing non-integral values.

## Mixing PyArrow and NumPy/`str` columns
| Operation | Result |
|---|---|
| merge `int64[pyarrow]` key with NumPy `int64` key | matches; key `int64[pyarrow]` |
| merge `string[pyarrow]` key with `str` key, or `large_string[pyarrow]` with `string[pyarrow]` | matches, but the key column becomes **`object`** **[silent]** |
| merge NumPy `datetime64` key with `timestamp[...][pyarrow]` key | `ValueError: You are trying to merge on datetime64[us] and timestamp[us][pyarrow]` |
| `concat` of `int64[pyarrow]` with NumPy `int64`/`float64` | PyArrow dtype |
| `concat` / `+` of `large_string[pyarrow]` and `string[pyarrow]` | `+` keeps `large_string`; `concat` gives **`object`** |
| `df["b"] = df["a"] * 1.5` | stays PyArrow |
| `df["c"] = np.arange(n)`, `.rolling(...).mean()`, `.corr()`, `pd.crosstab` | NumPy `int64`/`float64` |
| `s.map(f)` / `s.apply(f)` | PyArrow (3.1; 2.3 returned NumPy) |
| `groupby(...).sum()`, `value_counts()`, `describe()`, `pivot`, `shift`, `cumsum`, `interpolate` | PyArrow |
| `pd.to_datetime(string[pyarrow] col)` | NumPy `datetime64[us]` |
| `s.astype(str)` | `str` (NaN for missing) |

Normalise string keys before joining: `df["k"] = df["k"].astype(pd.ArrowDtype(pa.string()))` on both sides (or `.astype("str")` on both).

## Datetimes
- `timestamp[us][pyarrow]` columns support `.dt` accessors, arithmetic (`duration[us][pyarrow]`), `tz_convert`, `resample` and `groupby`.
- But `set_index` on such a column gives a plain `Index`, **not** a `DatetimeIndex`: `df.loc["2024-01"]` (partial-string selection) raises `KeyError`, and `asfreq`/`between_time`/`tz_localize` on the index don't work. Convert: `df.index = pd.DatetimeIndex(df.index)`, or keep the column as `datetime64[us]` (`.astype("datetime64[us]")`).
- `date32[day][pyarrow]` (from `engine="pyarrow"` or `.dt.date`) can't be compared with a `Timestamp` or a string (`TypeError: Invalid comparison between dtype=date32[day][pyarrow] and Timestamp`); compare with `datetime.date` objects or convert with `pd.to_datetime`.
- `convert_dtypes(dtype_backend="pyarrow")` turns `datetime64` columns into `timestamp[...][pyarrow]`. Restore the ones you need as NumPy:

```python
import pandas as pd

def to_arrow_keep_datetimes(df: pd.DataFrame) -> pd.DataFrame:
    """PyArrow dtypes for everything except datetime64 columns (kept as NumPy for indexing/resampling)."""
    dt_cols = [c for c in df.columns if pd.api.types.is_datetime64_any_dtype(df[c].dtype)]
    out = df.convert_dtypes(dtype_backend="pyarrow")
    for c in dt_cols:
        out[c] = df[c]
    return out
```

## Type checks
`pd.api.types.is_numeric_dtype`, `is_integer_dtype`, `is_bool_dtype`, `is_string_dtype`, `is_datetime64_any_dtype` all return `True` for the matching PyArrow types, and `select_dtypes(include="number" / "datetime" / "string")` selects them. Exact comparisons don't: `df.i.dtype == "int64"` and `== np.int64` are `False` for `int64[pyarrow]`; compare with `"int64[pyarrow]"` or use `dtype.pyarrow_dtype` / `dtype.numpy_dtype`.

## Performance notes
- Text, group-by on strings, and I/O are faster and smaller with PyArrow; 3.1 runs groupby `min`/`max`/`sum` on PyArrow decimal, date and string columns natively.
- Row-wise Python (`apply(axis=1)`, loops) is not faster and may be slower (values are converted to Python objects).
- Operations without a PyArrow kernel fall back to NumPy/Python internally and may emit `PerformanceWarning`; `pd.set_option("mode.performance_warnings", False)` hides them.
