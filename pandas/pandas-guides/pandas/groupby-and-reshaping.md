# groupby, aggregation and reshaping

Read when: code uses `groupby`/`resample`/`pivot_table`/`agg`/`transform`/`apply`, `value_counts`, `concat`, `stack`, reductions with `axis=None`, or `pct_change`.

## NumPy and builtin functions are no longer swapped for pandas methods **[silent]**
2.x replaced `np.sum`, `np.mean`, `np.std`, `np.var`, `max`, `min`, ... passed to `agg`/`transform`/`apply` with the pandas method. 3.x calls the function you pass. Most give the same number, but **`np.std` and `np.var` use `ddof=0`** while pandas uses `ddof=1`:

```python
import numpy as np
import pandas as pd

df = pd.DataFrame({"k": ["a", "a", "a"], "v": [1.0, 2.0, 3.0]})
df.groupby("k").v.agg(np.std).tolist()      # 2.3: [1.0]   3.1: [0.816...]
df.groupby("k").v.transform(np.std).tolist()
df[["v"]].agg(["std", np.std]).v.tolist()    # 3.1: [1.0, 0.816...]
df.set_index(pd.date_range("2024", periods=3, freq="h")).v.resample("D").agg(np.std).tolist()  # same change

df.groupby("k").v.agg("std")                # fix: string name, same on every version
```
Also slower: a Python-level NumPy call per group instead of the vectorised groupby kernel. Use strings: `"sum"`, `"mean"`, `"median"`, `"std"`, `"var"`, `"min"`, `"max"`, `"count"`, `"nunique"`, `"first"`, `"last"`. `rolling(...).apply(np.std)` always called NumPy (unchanged).

## `observed=True` is the default for categorical groupers **[silent]**
```python
import pandas as pd

df = pd.DataFrame({"k": pd.Categorical(["a", "a"], categories=["a", "b"]), "v": [1, 2]})
df.groupby("k").v.sum().to_dict()          # 2.3: {'a': 3, 'b': 0} (+FutureWarning)   3.1: {'a': 3}
df.pivot_table(index="k", values="v", aggfunc="sum")   # 'b' row dropped too
df.groupby("k", observed=False).v.sum()     # old result
```
Reports that must list every category (zero rows) need `observed=False`. With `observed=False` 3.x also fixed values for unobserved groups: `prod` -> 1, `all` -> `True`, `any` -> `False` (were NA), multi-key `apply` passes empty groups (0 instead of NaN), and `.groups` includes unobserved groups.

## `groupby(...).apply` excludes the grouping columns **[silent]**
```python
import pandas as pd

df = pd.DataFrame({"k": ["a", "b"], "v": [1, 2]})
df.groupby("k").apply(lambda g: g.columns.tolist())   # 2.3: ['k', 'v'] (+warning)   3.1: ['v']
```
Functions that read `g["k"]` inside `apply` now get `KeyError`. Use `g.name` for the key value, or select the columns explicitly: `df.groupby("k")[["k", "v"]].apply(f)` passes `k` again. Grouping by `df["k"]` instead of `"k"` does not help, and `include_groups=True` raises `ValueError`. Prefer `agg`/`transform` over `apply`.

## Other groupby changes
| Code | 2.3 | 3.1 |
|---|---|---|
| `groupby(...).idxmax()` / `idxmin()` with an all-NaN group | NaN | `ValueError` **[raises]** |
| `s.idxmax(skipna=False)` / `argmax` with NaN | NaN + warning | `ValueError` **[raises]** |
| `df.groupby(pd.Series(..., name="key"), as_index=False).sum()` (grouper not a column) | key dropped | `key` column included **[silent]** |
| `groupby(["k"]).groups` keys | scalars | scalars + `Pandas4Warning` (tuples in 4.0) **[warns]** |
| `for key, g in df.groupby(["k"])` | `('a',)` tuples | `('a',)` (unchanged since 2.0) |
| `SeriesGroupBy.agg({"name": func})` | renamed output | `SpecificationError` (use named aggregation) **[raises]** |
| `groupby(..., axis=1)`, `.grouper`, `.fillna`, `.dtypes` | warnings | removed |
| `DataFrameGroupBy.sum/mean` on float with sorted keys | Kahan sum | last digits may differ (3.1, faster algorithm) |
| `agg(func)` where `func` returns a 1-element Series | unpacked to scalar | unpacked + `Pandas4Warning` (3.1) **[warns]** |
| `groupby(...).sum/mean/min/max/std/var/...` | no `skipna` | accept `skipna=` |

## `value_counts(sort=False)` keeps input order **[silent]**
```python
import pandas as pd

df = pd.DataFrame({"a": [2, 2, 1], "b": [1, 1, 3]})
df.value_counts(sort=False).index.tolist()   # 2.3: [(1, 3), (2, 1)]  (sorted by label)   3.1: [(2, 1), (1, 3)]
```
`Series.value_counts(sort=False)` already kept input order. With `groupby(...).value_counts(sort=False)`, non-grouping columns keep input order within each group. Add `.sort_index()` if you need label order.

## `concat`
| Code | 2.3 | 3.1 |
|---|---|---|
| `pd.concat([df1, df2], axis=1, sort=False)`, all `DatetimeIndex` | **sorted** anyway | not sorted (respects `sort=False`) **[silent]** |
| same, no `sort=` argument | sorted | sorted + `Pandas4Warning` (will stop sorting) **[warns]**: pass `sort=True` |
| `pd.concat([...], keys=k)` with `len(keys) != len(objs)` | truncates | `ValueError` |
| `ignore_index=True` with `keys=` | keys ignored | `ValueError` |
| empty or all-NA frames in the list | ignored when picking the result dtype | count (result may become `object`/`float`) |

New in 3.1: `pd.concat(..., union_categories=True)` keeps `category` dtype when categories differ.

## Reshaping and reductions
| Code | 2.3 | 3.1 |
|---|---|---|
| `df.stack()` | drops NaN rows (`dropna=True`) | keeps them (`future_stack=True` is the only behaviour; `dropna`/`sort` args not allowed) **[silent]** |
| `np.sum(df)`, `df.sum(axis=None)` (also `prod`, `std`, `var`, `sem`) | per-column Series | **scalar** over both axes **[silent]** |
| `s.pct_change()` with NaN gaps | forward-fills first (+warning) | no fill: NaN around gaps **[silent]**; to keep old: `s.ffill().pct_change()` |
| `s.agg(lambda x: x * 2)` | elementwise via `apply` (+warning) | still elementwise (Series.agg falls back) |
| `df.applymap(f)` | warning | `AttributeError`: use `df.map(f)` |
| `Series.replace(1)` without `value` | pad-fill (+warning) | `ValueError` |
| `df.interpolate(method="pad")`, interpolate on `object` | warning | `ValueError`/`TypeError`: use `ffill()` |
| `rolling(...).quantile(quantile=0.5)` | warning | `TypeError`: `q=0.5` |
| `df.join(..., lsuffix=, rsuffix=)` | ok | `Pandas4Warning` (3.1): `suffixes=("_l", "_r")` **[warns]** |
| `merge(..., how="left_anti")` / `"right_anti"` | `ValueError` | new anti-joins |
| `Index.join`/`merge(how="left")` on keys of different dtypes | common dtype (often `object`) | keeps the left index dtype (3.1) |

## New conveniences (3.0/3.1)
- `pd.col("a")` expressions instead of lambdas: `df.assign(c=pd.col("a") + pd.col("b"))`, `df.loc[pd.col("a") > 1]`.
- `df.select("a", "b", c=pd.col("a") * 2)` (3.1): select and compute columns.
- `df.filter(cond=mask)` / `df.filter(pd.col("a") > 1)` (3.1): boolean filtering in chains.
- `groupby(...).transform` accepts lists/dicts and `pd.NamedFunc` (3.1).
