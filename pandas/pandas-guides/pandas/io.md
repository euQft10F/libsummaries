# I/O: readers and writers

Read when: code reads or writes CSV, Parquet, JSON, SQL, Excel, HTML, or compares written files between versions.

## What every reader now returns
- Text columns: `str` (was `object`); missing text is `NaN` (was `None` from `read_sql`, `read_json`, `read_parquet`). See strings.md.
- Parsed datetimes: `datetime64[us]` (was `ns`); Parquet keeps the unit stored in the file. See datetimes.md.
- Numbers and bools: unchanged (`int64`, `float64`, `bool`; a bool column with blanks is still `object`).
- `dtype_backend="pyarrow"` or `"numpy_nullable"` work as in 2.x (pyarrow-backend.md).

## `read_csv`
| Code | 2.3 | 3.1 |
|---|---|---|
| `read_csv(f, dtype="category")` on numeric-looking codes (`01234`) | string categories `'01234'` | **integer** categories `1234` (leading zeros lost) (3.1) **[silent]** |
| `read_csv(f, delim_whitespace=True)` | warning | `TypeError`: use `sep=r"\s+"` **[raises]** |
| `parse_dates=[["d", "t"]]` / `{"dt": ["d", "t"]}` (combine columns) | warning | `TypeError`: read, then `pd.to_datetime(df["d"] + " " + df["t"])` **[raises]** |
| `date_parser=`, `infer_datetime_format=`, `keep_date_col=`, `verbose=` | warning | `TypeError`: use `date_format=` **[raises]** |
| `read_table(...)` `parse_dates` default | `False` | `None` (same as `read_csv`) |
| `delimiter=None` together with `sep` | ignored | `ValueError` (3.1) |
| `float_precision=` | ok | deprecated (3.1), all modes now the same, more precise parser |
| speed | - | 2-3x faster single-threaded; files >= 5 MB parsed in parallel (3.1) |

Keep identifiers as text: `dtype={"zip": "str"}`, then `.astype("category")` if needed. The parallel reader (3.1) uses up to `min(CPUs, 6)` threads; set `pd.set_option("mode.max_threads", 1)` inside web workers or other already-parallel code.

```python
import io
import pandas as pd

csv = "zip,city\n01234,A\n02345,B\n"
pd.read_csv(io.StringIO(csv), dtype="category").zip.cat.categories.tolist()   # 3.1: [1234, 2345]
pd.read_csv(io.StringIO(csv), dtype={"zip": "str"}).zip.tolist()              # ['01234', '02345'] on both
pd.read_csv(io.StringIO("a b\n1 2\n"), sep=r"\s+").shape                       # (1, 2), was delim_whitespace=True
```

## Literal data must be wrapped **[raises]**
`read_json`, `read_html`, `read_xml` and `read_excel` no longer accept the data itself as a string/bytes. `pd.read_json('[{"a":1}]')` now looks for a **file** with that name (`FileNotFoundError`). Wrap it: `pd.read_json(io.StringIO(text))`, `pd.read_excel(io.BytesIO(content))`.

## Writers
| Code | 2.3 | 3.1 |
|---|---|---|
| `df.to_csv(path, ";")`, `df.to_excel(path, "Sheet")` (positional args after path) | warning | `TypeError` (keyword only: `sep=";"`, `sheet_name=`) **[raises]** |
| `to_json()` with datetimes, default `date_format` | epoch ms | epoch ms + `Pandas4Warning` (default becomes `"iso"` in 4.0); pass `date_format=` explicitly **[warns]** |
| `to_json()` with `Decimal` | float | string |
| `to_excel()` header styling | bold, borders | plain (use `df.style.to_excel` for styling) **[silent]** |
| `to_csv(float_format="{:.2f}")` | writes the literal text `{:.2f}` in every cell | formats the numbers (`1.23`); `"%.2f"` works on both |
| `to_parquet()` datetime columns | stored as `ns` | stored as `us` |
| `to_hdf(format="table")` | - | files can't be read by pandas <= 3.0 (3.1) |
| `to_sql(if_exists="delete_rows")` | - | new: delete then insert |
| `json.dumps(df.to_dict(...))` with text NaN | `null` | `NaN` (invalid JSON) **[silent]** (strings.md) |

CSV output of the same data is unchanged (missing text and numbers are empty fields). SQL writes of missing text are still `NULL`.

## Parquet / Arrow
- `read_parquet` text columns are `str` (PyArrow-backed). With `dtype_backend="pyarrow"` they are `large_string[pyarrow]` in 3.x (were `string[pyarrow]`) (pyarrow-backend.md).
- `engine="fastparquet"` and `engine="auto"` are deprecated (3.1); use the default PyArrow engine.
- `use_nullable_dtypes=` removed: use `dtype_backend=`.
- New: `to_pandas_kwargs=` forwarded to `pyarrow.Table.to_pandas`; `pd.DataFrame.from_arrow(obj)` and `df.__arrow_c_stream__` (Arrow PyCapsule) for zero-copy exchange with Polars, DuckDB etc.

## Other readers
- `read_excel`: `xlrd` and `pyxlsb` engines deprecated (use `engine="calamine"`); with `python-calamine` installed, not passing `engine` for `.xlsx` warns (default will move to calamine). `ExcelFile.parse` deprecated.
- `read_sql`: errors are now `pandas.errors.DatabaseError`; `read_sql(..., parse_dates={"col": "%Y..."})` on numeric columns deprecated.
- `read_json(convert_dates=, keep_default_dates=)` deprecated (3.1).
- `read_gbq`/`to_gbq` removed: use `pandas_gbq`. `pandas.io.sql.execute` removed.
- New: `read_iceberg` / `to_iceberg`.
- Pickles from pandas < 1.0 and Python 2 pickles/HDF files are no longer supported.
