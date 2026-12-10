# Copy-on-Write: writes never propagate between objects

Read when: code assigns into a DataFrame/Series, uses `inplace=True`, writes into a column it selected, mutates NumPy arrays obtained from pandas, or relied on `SettingWithCopyWarning`.

## The rule (3.0)
Every object you get from another one (a column `df["a"]`, a slice, `df[mask]`, `df.loc[...]`, a row from `iterrows()`, the result of any method) **behaves as a copy**. Writing to it never changes the parent, and writing to the parent never changes it. pandas shares memory underneath and copies lazily on the first write, so this is not slower. The only way to change `df` is to write to `df` itself in one step: `df.loc[rows, cols] = value`, `df["col"] = new_series`, `df.iloc[i, j] = value`.

`SettingWithCopyWarning` is gone, `mode.copy_on_write` no longer does anything, and defensive `.copy()` calls are no longer needed (they still work; they just copy eagerly).

## Rules
- Update a subset of a column: `df.loc[mask, "col"] = value`. By position: `df.iloc[i, df.columns.get_loc("col")] = value`.
- Replace a column with a method result: `df["col"] = df["col"].fillna(0)`. Not `df["col"].fillna(0, inplace=True)`.
- Several columns at once with `inplace`: call it on the DataFrame: `df.fillna({"a": 0, "b": 1}, inplace=True)`, `df.replace({"a": {1: 5}}, inplace=True)`.
- Functions that modify a column must **return** it and the caller must assign: `df["a"] = clean(df["a"])`.
- Need a writable NumPy array? `arr = s.to_numpy(copy=True)` (or `.copy()`); arrays from `to_numpy()`/`.values` are read-only when they share memory.
- Don't keep extra references to intermediate frames you'll write to; reassign (`df = df.reset_index()`) so pandas can skip the copy.
- Prefer reassignment over `inplace=True`; in 3.1 `inplace` is deprecated on methods that never worked in place.

## Silent changes
| Code | 2.3 | 3.1 |
|---|---|---|
| `s = df["a"]; s.iloc[0] = 100` | `df` changed too | `df` unchanged; **no warning** **[silent]** |
| `def f(col): col.iloc[0] = 0` then `f(df["a"])` | `df` changed | unchanged, no warning **[silent]** |
| `for i, row in df.iterrows(): row["a"] = 0` | `df` changed (single-dtype frames) | unchanged, no warning **[silent]** |
| `sub = df[:2]; sub.iloc[0, 0] = 99` | `df` changed, `SettingWithCopyWarning` | unchanged, no warning **[silent]** |
| `arr = np.array([1, 2, 3]); s = pd.Series(arr); arr[0] = 100` | `s` changed | `s` unchanged (constructors copy NumPy input) **[silent]** |
| `df["a"].attrs["unit"] = "m"` | kept on later `df["a"]` | lost: each `df["a"]` is a new object **[silent]** |
| `df.fillna(0, inplace=True)` return value | `None` | `df` itself (also `replace`, `ffill`, `bfill`, `interpolate`, `where`, `mask`, `clip`) |

The first three are the dangerous ones: the old code relied on a view and nothing tells you it stopped working. The `copy_on_write = "warn"` mode in pandas 2.3 is the only automated way to find them (upgrade-workflow.md).

## Chained assignment: no effect, but a warning
These do nothing in 3.x. pandas prints `ChainedAssignmentError` (a `Warning`, shown by default; the code continues):

| Code | 2.3 | 3.1 |
|---|---|---|
| `df["foo"][df["bar"] > 5] = 100` | updates `df` (+`FutureWarning`) | `df` unchanged |
| `df["foo"].iloc[0] = 100` | updates | unchanged |
| `df.loc["x"]["a"] = 50` | updates | unchanged |
| `df["foo"].fillna(0, inplace=True)` (also `replace`, `clip`, `update`, `interpolate`, ...) | updates | unchanged |

Fixes:
```python
import pandas as pd

df = pd.DataFrame({"foo": [1, 2, 3], "bar": [4, 5, 6]}, index=["x", "y", "z"])

df.loc[df["bar"] > 5, "foo"] = 100                 # was df["foo"][df["bar"] > 5] = 100
df.iloc[0, df.columns.get_loc("foo")] = 100        # was df["foo"].iloc[0] = 100
df.loc["x", "bar"] = 50                            # was df.loc["x"]["bar"] = 50
df["foo"] = df["foo"].clip(upper=50)               # was df["foo"].clip(upper=50, inplace=True)
df.fillna({"foo": 0}, inplace=True)                # inplace on the frame itself is fine
df["foo"] = df["foo"].where(df["bar"] < 6, 0)      # conditional replace of a whole column
```
To make the warning an error everywhere (recommended in tests): `warnings.filterwarnings("error", category=pd.errors.ChainedAssignmentError)`.

## Read-only arrays **[raises]**
```python
import numpy as np
import pandas as pd

s = pd.Series([1, 2, 3])
arr = s.to_numpy()
arr.flags.writeable            # False in 3.x (True in 2.x)
# arr[0] = 9                   # ValueError: assignment destination is read-only

arr = s.to_numpy(copy=True)    # independent, writable
arr[0] = 9

df = pd.DataFrame({"a": [1.0, 2.0]})
# np.multiply(df["a"].values, 2, out=df["a"].values)   # ValueError: output array is read-only
df["a"] = df["a"] * 2          # do it the pandas way
```
`df.values` / `df.to_numpy()` is read-only when the frame is a single block of one dtype; mixed-dtype frames already return a fresh copy. In 3.1 `Index.values` and `Index.array` are read-only for every dtype. Forcing `arr.flags.writeable = True` works but writes into the pandas object behind its back: don't.

## `inplace` in 3.1 **[warns]**
- Deprecated (emits `Pandas4Warning`, removed later): `drop`, `rename`, `rename_axis`, `reset_index`, `set_index`, `dropna`, `drop_duplicates`, `sort_values`, `sort_index`, `eval`, `query`. They always made a new object anyway. Write `df = df.dropna()`.
- Kept: `fillna`, `replace`, `ffill`, `bfill`, `interpolate`, `where`, `mask`, `clip`, `update` (they can really write in place). Since 3.0 they return the object instead of `None`.
- The `copy=` keyword of `astype`, `rename`, `reindex`, `merge`, `align`, `set_axis`, `transpose`, `tz_localize`, `tz_convert`, `infer_objects`, `truncate`, `swaplevel`, `to_period`, `to_timestamp`, `reindex_like` has no effect and is deprecated: delete it.
- `pd.options.mode.copy_on_write` and `mode.chained_assignment` are deprecated no-ops.
