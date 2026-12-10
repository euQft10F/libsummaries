# Open questions, limits of this guide, known bugs

Read when: something in your project contradicts this guide, or you need to know what was not verified.

## How this guide was checked
- Every behaviour in a table or code block was run on pandas 2.3.3 and 3.1.2 side by side (Python 3.13, NumPy 2.5.5, PyArrow 26.0.1, python-dateutil 4.0.0), plus 3.1.2 without PyArrow for the `str` fallback. Rows that cite release notes without a probe are limited to removed keywords and dependency versions.
- Sources: the 3.0.0-3.1.2 release notes and the "Migration guides" (copy-on-write, string dtype) and "PyArrow functionality" pages of the user guide at tag `v3.1.2` (commit `c00460c`, 2026-11-30).

## Not verified here
- Excel (`openpyxl`, `calamine`), HTML/XML (`lxml`), HDF5, SPSS, Stata, Iceberg, SQLAlchemy/ADBC drivers other than `sqlite3`, cloud filesystems (`fsspec`, `s3fs`, `gcsfs`).
- Plotting (matplotlib) with `str`, PyArrow or `us` datetime data.
- Third-party libraries on pandas 3: scikit-learn, statsmodels, seaborn, plotly, pandera, Dask, Modin, xarray, pandas-stubs. Many had to adapt to `str` and copy-on-write; check each one's changelog and minimum version.
- Performance figures: only memory for short strings was measured; speed claims (CSV 2-3x, parallel reads) are from the release notes.
- Free-threaded Python builds; Windows/ARM-specific behaviour (3.0.1 fixed a Windows-only PyArrow merge bug with NaN keys).
- Python 3.14: `ChainedAssignmentError` detection relies on reference counts; the release notes mention fixes for newer Pythons. Verified only on 3.13.

## Known bugs and surprises found while testing 3.1.2
- Assigning or `fillna`-ing a non-integral float into an `int64[pyarrow]` column truncates silently (`2.7` -> `2`), also on 2.3.3. `Int64` raises instead; `astype` raises `ArrowInvalid`. Not found in the 3.1.2 release notes.
- `set_index` on a `timestamp[...][pyarrow]` column gives a generic `Index`; date-string selection (`df.loc["2024-01"]`) raises `KeyError`. Convert to `DatetimeIndex`.
- Merging `str`/`string[pyarrow]`/`large_string[pyarrow]` keys of different string types works but leaves an `object` key column; `concat` of `large_string` and `string` columns gives `object`.
- `pd.Series(...).str.contains()` on the default `str` dtype returns `False` (not missing) for missing values, so `~` selects them.
- `pd.api.types.is_string_dtype(series)` on 2.x returns `False` for an object column of strings that contains a missing value; pass `series.dtype`.
- 2.3 `to_csv(float_format="{:.2f}")` writes the literal format string into every cell instead of raising.
- `Timedelta` units `"H"` and `"S"` still work with a `Pandas4Warning` in 3.1 although the 3.0 notes list them as removed; `"T"`, `"L"`, `"U"`, `"N"` raise.
- Regex behaviour with PyArrow string storage changed in 3.0 and was mostly restored in 3.1/3.1.1 (`\d`, `\w`, `\s`, `\b`, `$`, `\u` escapes). Pin >= 3.1.1 if regexes over non-ASCII text matter.
- 3.0.x patch releases fixed several copy-on-write leaks for PyArrow-backed columns (`ffill`/`bfill` sharing memory, full-slice `.loc` assignment, `RangeIndex`, `eval`). Use >= 3.1.1.

## Upstream state
- The default branch of pandas is ahead of 3.1.2; its docs may describe 3.2 features. This guide covers only released 3.1.2.
- Deprecations marked `Pandas4Warning` become errors or new behaviour in pandas 4.0 (no date announced as of 2026-12-10).
