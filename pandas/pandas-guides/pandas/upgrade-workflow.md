# Upgrade workflow: pandas 2.x -> 3.1

Read when: planning or carrying out the upgrade, or deciding how to find what broke.

## Rules
- Go through **2.3.3 first**. 2.3 has `FutureWarning`s and opt-in flags for most 3.0 changes; 3.0 removed those warnings together with the old behaviour, so on 3.x the old code just behaves differently.
- On 2.3, fix every pandas `FutureWarning` before jumping. Each one is a line whose behaviour changes or that raises on 3.x.
- Then switch on the 3.0 behaviour in 2.3 with the three flags below and re-run the tests. Only then install 3.1.
- On 3.1, make pandas warnings errors in tests: deprecations are now `DeprecationWarning`s, which Python hides outside `__main__` (so in your modules, in notebooks' imported code and in libraries).
- Tests are not enough: list the outputs that matter (row counts, sums, written CSV/JSON/Parquet files, database writes, plots) and diff them between the 2.3 and 3.1 runs. Most items marked **[silent]** in this guide don't fail tests.
- Keep NumPy >= 2.0.2, Python >= 3.11. Install `pyarrow` explicitly if you want the fast `str` dtype: pandas no longer pulls it in, and without it `str` columns are stored as Python objects (same semantics, slower).

## Step 1: on pandas 2.3.3
```bash
pip install "pandas==2.3.3"
python -W error::FutureWarning -m pytest      # or: pytest -W error::FutureWarning
```
Fix what fails (each message names the replacement). Typical ones: `'M' is deprecated ... use 'ME'`, `Setting an item of incompatible dtype`, `Downcasting ... is deprecated`, `The default of observed=False is deprecated`, `DataFrameGroupBy.apply operated on the grouping columns`, `The provided callable <function sum> is currently using ...`, `ChainedAssignmentError: behaviour will change in pandas 3.0`, `Series.__getitem__ treating keys as positions is deprecated`.

## Step 2: opt in to 3.0 behaviour on 2.3.3
Put this at the top of `conftest.py` (or the app entry point) and re-run:

```python
import pandas as pd

pd.options.mode.copy_on_write = "warn"     # first pass: warns wherever a write would behave differently
pd.options.future.infer_string = True      # str dtype for text, NaN for missing, astype(str) keeps NaN
pd.options.future.no_silent_downcasting = True
```

- `copy_on_write = "warn"` is the only tool that finds the **silent** CoW cases (modifying a Series taken from a DataFrame, `iterrows` rows, views): it emits `FutureWarning: Setting a value on a view: behaviour will change in pandas 3.0`. It is noisy; fix real cases, then switch to `copy_on_write = True` to test the real 3.0 semantics.
- `infer_string = True` makes 2.3 infer the same `str` dtype as 3.x (needs `pyarrow` for the fast storage).
- These options are no-ops/deprecated on 3.x (`mode.copy_on_write` has no effect; `future.infer_string` emits `Pandas4Warning`). Remove them after the upgrade.

## Step 3: on pandas 3.1.2
```bash
pip install "pandas==3.1.2" pyarrow
pytest -W error::pandas.errors.PandasChangeWarning -W error::pandas.errors.ChainedAssignmentError
```
Or in `pyproject.toml`:
```toml
[tool.pytest.ini_options]
filterwarnings = [
    "error::pandas.errors.PandasChangeWarning",   # all pandas deprecations (Pandas4Warning, Pandas5Warning)
    "error::pandas.errors.ChainedAssignmentError",
]
```
- `pandas.errors.PandasChangeWarning` is the base class of every pandas change warning in 3.x; `Pandas4Warning` (changes in 4.0) derives from it and from `DeprecationWarning`. Python only shows `DeprecationWarning` when it is triggered directly in `__main__`; a call inside your package is silent unless you add a filter. Verified: `select_dtypes(include="object")` in an imported module printed nothing; the same line in the main script printed the warning.
- `ChainedAssignmentError` is a plain `Warning` subclass and is always shown (it is not an exception, despite the name). It means the assignment did nothing.
- `pandas.errors.PandasChangeWarning` does not exist on 2.x: guard the filter if the same config runs on both.

## Step 4: grep for the silent patterns
Run these on the code base; each hit needs a look (the regexes are approximate). In the Markdown source of this table `\|` is an escaped table pipe: type it as `|` (regex alternation).

| Pattern (ripgrep) | Why | Read |
|---|---|---|
| `dtype\s*==\s*['"]?(object\|O)['"]?\|is_object_dtype\|select_dtypes\(.*object` | text columns are `str` now | strings.md |
| `astype\((str\|"str"\|'str')\)` | missing values stay missing | strings.md |
| `is None\|== None\|isin\(\[None` on text columns, `where\(.*None\)`, `to_dict\(` | `None` became `NaN` in text columns | strings.md |
| `\]\[.*\]\s*=[^=]` (two brackets then `=`), `\.(loc\|iloc)\[.*\]\[.*\]\s*=[^=]` | chained assignment | copy-on-write.md |
| `\["\w+"\]\.\w+\(.*inplace=True` | inplace method on a column | copy-on-write.md |
| `iterrows\(\)` followed by assignment to the row | never writes back | copy-on-write.md |
| `astype\(['"]?(int64\|int)['"]?\)` on datetimes, `10\*\*9`, `1e9`, `\.view\(` | unit is `us` now | datetimes.md |
| `\.tz\.zone\|\.localize\(\|import pytz` | `zoneinfo`, not `pytz` | datetimes.md |
| `agg\(np\.\|transform\(np\.\|apply\(np\.\|agg\((sum\|max\|min)\)` | NumPy funcs used as-is | groupby-and-reshaping.md |
| `groupby\(` on categorical columns, `pivot_table\(` | `observed=True` default | groupby-and-reshaping.md |
| `\.replace\(\{` mapping strings to numbers, `fillna\(\|ffill\(\|bfill\(` on object columns | no more silent downcast | dtypes-and-indexing.md |
| `[a-z_]+\[\d+\]` on Series with non-integer index | integer keys are labels | dtypes-and-indexing.md |
| `freq="?(M\|Q\|Y\|H\|T\|S\|L\|U\|N\|A)"?\b`, `resample\("(M\|Q\|Y\|H\|T)` | aliases removed (raises) | datetimes.md |

## Step 5: compare outputs
- Diff `df.dtypes` of the important frames between runs: expect `object` -> `str`, `datetime64[ns]` -> `datetime64[us]`; anything else is worth a look.
- Diff files the code writes. CSV/Parquet text is usually identical; Parquet timestamp columns are now stored as microseconds; JSON from `json.dumps(df.to_dict(...))` may now contain `NaN` (strings.md).
- Diff counts after filters on text columns (`str.contains` with missing values now gives `False`, see strings.md) and after groupby on categoricals.

## Compatibility helpers for code that must run on 2.x and 3.x
```python
import pandas as pd
from pandas.api.types import is_string_dtype

df = pd.DataFrame({"name": ["x", None], "n": [1, 2]})
s = df["name"]
ts = pd.to_datetime(pd.Series(["2024-01-01"]))

PANDAS3 = int(pd.__version__.split(".")[0]) >= 3

text_cols = [c for c in df.columns if is_string_dtype(df[c].dtype)]    # any object column on 2.x, str/string on 3.x
# not is_string_dtype(df[c]): on 2.x, passing the Series inspects values and gives False when there is a None/NaN
df.select_dtypes(include=["object", "string"])                          # text columns on both; "str" raises on 2.x
s.map(str, na_action="ignore")                                          # stringify, keep missing, both versions
s.astype(object if not PANDAS3 else "str")                              # dense text column on both
epoch_s = (ts - pd.Timestamp("1970-01-01")) // pd.Timedelta("1s")       # unit-independent epoch seconds
```
