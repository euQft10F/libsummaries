# Removed and renamed APIs (loud failures)

Read when: code fails after the upgrade with `AttributeError`, `TypeError: unexpected keyword argument`, `ValueError: Invalid frequency` or similar. All of these warned on 2.3 (run it with `-W error::FutureWarning` to find them before upgrading).

## Methods and attributes
| Removed | Replacement |
|---|---|
| `df.applymap(f)`, `Styler.applymap` | `df.map(f)`, `Styler.map` |
| `df.first("3D")`, `df.last("3D")` | `df.loc[df.index < df.index[0] + pd.Timedelta("3D")]` |
| `df.swapaxes`, `s.swapaxes` | `df.T` / `transpose` |
| `df.bool()`, `s.bool()` | `bool(s.iloc[0])` / `s.item()` |
| `int(s)`, `float(s)` on a 1-element Series | `int(s.iloc[0])`, `s.item()` |
| `s.ravel()` | `s.to_numpy().ravel()` |
| `s.view("int64")` | `s.astype("int64")` (mind the datetime unit, datetimes.md) |
| `pd.value_counts(x)` | `pd.Series(x).value_counts()` |
| `Index.format()` | `idx.astype(str)` / `idx.map(fmt)` |
| `Index.is_numeric()`, `.is_integer()`, `.is_boolean()`, `.is_floating()`, `.is_object()`, `.is_categorical()`, `.is_interval()`, `.holds_integer()` | `pd.api.types.is_numeric_dtype(idx)` etc. |
| `pd.api.types.is_interval`, `is_period` | `isinstance(x, pd.Interval)` / `pd.Period` |
| `Categorical.to_list()` | `.tolist()` |
| `df._data`, `s._data` | `df._mgr` is private; use public API |
| `DataFrameGroupBy.grouper`, `.fillna`, `.dtypes`; `Resampler.fillna` | `gb.ffill()`/`bfill()`; `df.dtypes` |
| `GroupBy.quantile` on bool | cast to int first |
| `Tick.delta`, `DateOffset.is_anchored()` | `pd.Timedelta(offset)` |
| `pd.read_gbq`, `df.to_gbq` | `pandas_gbq` |
| `pandas.io.sql.execute` | use the DB connection directly |
| `pd.arrays.PandasArray` | `pd.arrays.NumpyExtensionArray` |
| `DataFrame.from_records(df)` | pass the DataFrame directly |

## Keyword arguments
| Removed | Replacement |
|---|---|
| `axis=` in `groupby`, `rolling`, `resample`, and all groupby methods | transpose first, or `df.T.groupby(...)` |
| `fillna(method="ffill")` | `ffill()` / `bfill()` |
| `replace(..., method=, limit=)`; `replace(to_replace)` without `value` | `ffill()`; pass `value` |
| `interpolate(method="pad"/"ffill"/"bfill")`, interpolate on `object` | `ffill()`/`bfill()` |
| `pct_change(limit=)`; `pct_change(fill_method="pad")` | `s.ffill().pct_change()` |
| `align(method=, limit=, fill_axis=, broadcast_axis=)` | fill after aligning |
| `resample(kind=)` | `.to_period()`/`.to_timestamp()` on the result |
| `stack(dropna=, sort=)` | `stack()` (new implementation); `dropna()` after |
| `groupby(...).apply(..., include_groups=True)` | select the columns you need explicitly |
| `Series.apply(convert_dtype=)` | `.astype(...)` after |
| `to_datetime/to_timedelta/to_numeric(errors="ignore")` | `errors="coerce"` or try/except |
| `read_csv(delim_whitespace=, date_parser=, infer_datetime_format=, keep_date_col=, verbose=)`, nested `parse_dates` | `sep=r"\s+"`, `date_format=`, combine after reading |
| `read_parquet(use_nullable_dtypes=)` | `dtype_backend=` |
| `Rolling.quantile(quantile=)` | `q=` |
| `DatetimeIndex(closed=, normalize=)`, `TimedeltaIndex(closed=, unit=)`, `PeriodIndex(ordinal=, year=, month=, ...)` | `date_range(...)`, `pd.to_timedelta(..., unit=)`, `PeriodIndex.from_fields/from_ordinals` |
| `Categorical(fastpath=)`, `Series(fastpath=)` | - |
| positional args after the path in `to_csv`, `to_excel`, `to_json`, ...; positional args in `Series.to_dict`, `Index.sort_values`, `Index.rename` (except `name`) | keywords |
| `SeriesGroupBy.agg({"new_name": func})` | `gb.agg(new_name=func)` |
| `shift(freq=..., fill_value=...)` together | one or the other |
| `concat(keys=...)` with wrong length; `ignore_index=True` with `keys` | fix the call |
| option `mode.use_inf_as_na` | `df.replace([np.inf, -np.inf], np.nan)` |

## Frequency and unit strings
`M`, `Q`, `Y`, `A`, `BM`, `BQ`, `BY`, `BA`, `SM`, `CBM`, `AS`, `BAS`, `H`, `BH`, `CBH`, `T`, `S`, `L`, `U`, `N` as offsets raise; see the table in datetimes.md.

## Deprecated in 3.0/3.1, still working (fix now to avoid 4.0 breakage)
`inplace=` on non-inplace methods; `copy=` keyword; `select_dtypes(include/exclude=object)` matching `str`; `fillna` with incompatible values; setting a new key with `.at`; `Series.map(arg=...)` (use `func=`); `set_index(verify_integrity=)`; `DataFrame.join(lsuffix=, rsuffix=)`; `Timestamp.utcnow`/`utcfromtimestamp`; `dayofweek`/`dayofyear`/`daysinmonth`/`weekday`; `infer_freq` returning strings; `to_json` default `date_format`; `ExcelFile.parse`; `read_excel` `xlrd`/`pyxlsb` engines; `read_parquet(engine="fastparquet")`; `read_csv(float_precision=)`; `convert_dtypes(infer_objects=, convert_string=, convert_integer=, convert_boolean=, convert_floating=)`; `DataFrame.from_dict` with a list; `DataFrame.from_records` with a dict; ragged list-of-lists in `DataFrame(...)`; `set_eng_float_format`; `future.infer_string` and `mode.copy_on_write` options; `Period(int)` meaning a year; `.values` on tz-aware/period/interval data; `GroupBy.nth[...]` with brackets; `Index.join` with non-Index argument. Run with `-W error::pandas.errors.PandasChangeWarning` to list them (upgrade-workflow.md).
