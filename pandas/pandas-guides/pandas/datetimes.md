# Datetimes: units, time zones, offsets, parsing

Read when: code converts datetimes to/from integers, depends on `datetime64[ns]`, uses `pytz` objects, adds `Day` offsets across DST, uses frequency strings, or parses dates.

## Resolution: microseconds by default
In 2.x almost every datetime/timedelta was `datetime64[ns]`. In 3.x pandas infers a unit:

| Input | 2.3 | 3.1 |
|---|---|---|
| strings (`to_datetime`, `read_csv(parse_dates=)`, `Timestamp("...")`) | `ns` | `us`; `ns` only if the string has 7-9 fractional digits |
| `datetime.datetime` objects, `pd.Series([dt])` | `ns` | `us` |
| `np.datetime64` values | `ns` | their own unit (capped to `s`..`ns`) |
| numbers with `unit=` (`to_datetime(x, unit="s")`, `to_timedelta`) | `ns` | `us` (3.1; 3.0 used the input unit). Floats can still give `ns` |
| integers without `unit` (`to_datetime(1700000000000000000)`) | `ns` | `ns` (they are nanoseconds) |
| `date_range`, `timedelta_range` | `ns` | inferred from start/end/freq, usually `us` |
| `read_parquet` | `ns` | the unit stored in the file: `us` for files written by 3.x, `ns` for files written by 2.x |

Benefit: dates outside 1677-2262 now work (`pd.to_datetime(["2300-01-01"])` raised `OutOfBoundsDatetime` in 2.x).

### What breaks silently: integer conversion **[silent]**
```python
import pandas as pd

s = pd.to_datetime(pd.Series(["2024-01-01"]))       # datetime64[us] in 3.x
s.astype("int64").tolist()        # 2.3: [1704067200000000000]   3.1: [1704067200000000]  (us, not ns)
(s.astype("int64") // 10**9).tolist()   # 2.3: [1704067200]      3.1: [1704067]  <- wrong epoch seconds
```
Same for `DatetimeIndex.asi8`, `s.to_numpy()` (now `datetime64[us]`), `Timestamp._value`, `Period.end_time` (`...59.999999` instead of `...59.999999999`), sub-microsecond `Timedelta` arithmetic on `us` data (`to_timedelta([1], unit="s") / 3` gives `0.333333` s, not `0.333333333`).

Unit-independent replacements (same result on 2.x and 3.x):
```python
import pandas as pd

s = pd.to_datetime(pd.Series(["2024-01-01"]))
epoch_s  = (s - pd.Timestamp("1970-01-01")) // pd.Timedelta("1s")     # [1704067200]
epoch_ms = (s - pd.Timestamp("1970-01-01")) // pd.Timedelta("1ms")
epoch_ns = s.dt.as_unit("ns").astype("int64")                         # force the unit first
secs     = s.astype("datetime64[s]").astype("int64")
pd.Timestamp("2024-01-01").value                                      # .value is always ns
pd.Timestamp("2024-01-01").timestamp()                                # float seconds
```
To keep `ns` everywhere (e.g. to match stored data or another system): `s.dt.as_unit("ns")`, `pd.to_datetime(x).as_unit("ns")`, `pd.date_range(..., unit="ns")`. `Series.view("int64")` was removed (use `astype`).

### Mixed units are fine
Merging/joining/comparing `datetime64[us]` with `datetime64[ns]` works (keys match); `concat` gives the finer unit. Exact `dtype` checks are not fine: `df.t.dtype == "datetime64[ns]"` is now `False`. Use `pd.api.types.is_datetime64_any_dtype(s.dtype)`. In 3.1 `select_dtypes(include="datetime64[ns]")` selects **only** `ns` columns; use `"datetime64"` or `"datetime"` for all.

## Time zones: `zoneinfo`, not `pytz`
| Code | 2.3 | 3.1 |
|---|---|---|
| `pd.Timestamp("2024-01-01", tz="Europe/Berlin").tz` | `pytz` object | `zoneinfo.ZoneInfo('Europe/Berlin')` |
| `ts.tz.zone` | `'Europe/Berlin'` | `AttributeError` (use `str(ts.tz)` or `ts.tz.key`) **[raises]** |
| `ts.tz.localize(naive_dt)` | works | `AttributeError` (use `pd.Timestamp(naive).tz_localize(tz)` or `naive.replace(tzinfo=ZoneInfo(...))`) **[raises]** |
| ambiguous/nonexistent DST times | `pytz` exceptions | `ValueError` |
| `"UTC"` | `pytz.UTC` / `datetime.timezone.utc` | `datetime.timezone.utc` |

`pytz` is no longer installed with pandas; `import pytz` fails in a fresh environment unless you depend on it. Passing `pytz` objects to pandas still works. `dateutil` zones (`"dateutil/US/Pacific"`) need pandas >= 3.1.1 with python-dateutil >= 3.0.

## `Day` is a calendar day across DST **[silent]**
```python
import pandas as pd

ts = pd.Timestamp("2025-03-08 08:00", tz="US/Eastern")
ts + pd.offsets.Day(1)      # 2.3: 2025-03-09 09:00-04:00   3.1: 2025-03-09 08:00-04:00
ts + pd.Timedelta(days=1)   # both: 2025-03-09 09:00-04:00  (exact 24 h)
```
Use `Timedelta(hours=24)` for elapsed time, `Day`/`"D"` for wall-clock days. `Day(1) == Hour(24)` is now `False`, and adding `Day` can land on a nonexistent/ambiguous local time and raise.

## Frequency aliases removed **[raises]**
`ValueError: Invalid frequency: M` and similar. Rename:

| Removed | Use | Removed | Use |
|---|---|---|---|
| `M` | `ME` (month end) | `H` | `h` |
| `Q` | `QE` | `BH`, `CBH` | `bh`, `cbh` |
| `Y`, `A` | `YE` | `T` | `min` |
| `BM`, `SM`, `CBM` | `BME`, `SME`, `CBME` | `S` | `s` |
| `BQ`, `BY`, `BA` | `BQE`, `BYE`, `BYE` | `L` | `ms` |
| `AS`, `BAS` | `YS`, `BYS` | `U`, `N` | `us`, `ns` |

`MS`, `QS`, `YS`, `D`, `W`, `B` are unchanged. Lowercase `d`, `w`, `b` warn (use upper case). As `Timedelta`/`to_timedelta` units, `"T"`, `"L"`, `"U"`, `"N"` raise and `"H"`, `"S"` still work with a `Pandas4Warning`; use `"h"`, `"min"`, `"s"`, `"ms"`, `"us"`, `"ns"`. These apply to `resample`, `date_range`, `asfreq`, `to_period`, `Grouper(freq=)`, `rolling("...")`.

## Parsing
| Code | 2.3 | 3.1 |
|---|---|---|
| `to_datetime([...], errors="ignore")` | returns input | `ValueError` (use `errors="coerce"` or try/except) **[raises]** |
| strings with different UTC offsets | `object` Index + warning | `ValueError: Mixed timezones detected` (pass `utc=True`) **[raises]** |
| `to_datetime(["1700000000"], unit="s")` (numeric strings) | epoch seconds | parsed as a date string -> error (convert with `pd.to_numeric` first) **[raises]** |
| `read_csv(..., date_parser=f)`, `infer_datetime_format=`, `keep_date_col=`, `parse_dates=[["d", "t"]]` | warnings | `TypeError` (use `date_format=`, or combine columns then `to_datetime`) **[raises]** |
| `pd.Timestamp(datetime(2020,12,31), hour=5)` | silently ignored `hour` | `ValueError` (3.1) **[raises]** |
| `pd.Timedelta("3:25:00 PM")` | 3 h 25 min (PM dropped) | `ValueError` (3.1) **[raises]** |
| unrecognised time zone in a string | silently local | `ValueError` |

Unchanged: the format is still inferred from the **first** non-missing value; mixed formats raise unless `format="mixed"` or `format="ISO8601"`.

## Other datetime changes
| Code | 2.3 | 3.1 |
|---|---|---|
| `s.dt.to_pydatetime()` | `ndarray` | `Series` of `datetime` |
| `pd.Timedelta(nanoseconds=999).total_seconds()` | `0.0` | `9.99e-07` (3.1) |
| `tz_aware_series.values` | `datetime64` ndarray in UTC | same, plus `Pandas4Warning`; use `.dt.tz_convert(None).to_numpy()` or `.array` **[warns]** |
| `pd.infer_freq(...)`, `idx.inferred_freq` | `'D'` | `'D'` + `Pandas4Warning` (will return an offset; set `pd.set_option("future.infer_freq_returns_offset", True)`) **[warns]** |
| slicing a `DatetimeIndex` with `datetime.date` | works | works + `Pandas4Warning` (use `pd.Timestamp(d)`) **[warns]** |
| `df.to_json()` with datetimes | epoch ms | epoch ms + `Pandas4Warning` (pass `date_format="iso"` or `"epoch"` explicitly) **[warns]** |
| `Timestamp.utcnow()`, `utcfromtimestamp()` | ok | deprecated: `Timestamp.now("UTC")`, `Timestamp.fromtimestamp(t, "UTC")` |
| `dayofweek`, `dayofyear`, `daysinmonth`, `weekday` properties | ok | deprecated (3.1): `day_of_week`, `day_of_year`, `days_in_month` |
| `"2014Q2"` parsed as a date | ok | deprecated (3.1): use `pd.Period("2014Q2")` |
| `DataFrame.first("1D")` / `.last(...)` | warning | removed: `df.loc[df.index < df.index[0] + pd.Timedelta("1D")]` |
| `resample(kind=...)`, `rolling(axis=...)`, `groupby(axis=...)` | warning | `TypeError` |
