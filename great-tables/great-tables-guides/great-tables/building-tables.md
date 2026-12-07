# Building a table: data, structure, selection

Read when: creating a new table; adding a header, stub, row groups, spanners, labels, footnotes, source notes or summary rows; selecting columns or rows for any method.

## Rules
- `GT(data, rowname_col=None, groupname_col=None, auto_align=True, id=None, locale=None)`. `data` is a Polars `DataFrame`, pandas `DataFrame` or PyArrow `Table`. Shape and filter the data **before** `GT()`: GT formats and lays out, it doesn't compute (except summary rows).
- Each method returns a new `GT`. Order mostly doesn't matter, except: later `fmt_*()` calls on the same cells win; `sub_*()` applies after formatting; `opt_*`/`tab_options` calls merge.
- Column names in `cols_label(...)` etc. are the **data** names, not the labels.
- Don't hand-build HTML strings for headers, footnotes or labels. Use the method, with `md()` or `html()` when you need markup.
- Bundled datasets: `from great_tables import data` then `data.pl.gtcars` (Polars) or `data.pd.gtcars` (pandas); `data.load_dataset(...)` [1.0]. `islands` and `airquality` are deprecated [1.1].

## Parts of a table (top to bottom)
| Part | Method |
|---|---|
| Header: title, subtitle | `tab_header(title, subtitle=None, preheader=None)` |
| Stubhead (label above the stub) | `tab_stubhead(label)` |
| Spanners (labels over several columns) | `tab_spanner(label, columns=None, spanners=None, level=None, id=None, gather=True, replace=False)`, `tab_spanner_delim(delim=".")` |
| Column labels | `cols_label(cases=None, **kwargs)`, `cols_label_with(columns, fn)`, `cols_label_rotate()` |
| Stub (row labels) and row groups | `GT(rowname_col=…, groupname_col=…)` or `tab_stub(…)`; `row_group_order(groups)`, `tab_stub_indent(rows, indent)` |
| Body | the data, via `fmt_*`, `sub_*`, `cols_*` |
| Summary rows | `summary_rows(fns=…, fmt=…, columns=…, groups=…, side="bottom")`, `grand_summary_rows(…)` |
| Footer: footnotes, then source notes [1.2 order] | `tab_footnote(footnote, locations=None, placement="auto")`, `tab_source_note(note)` |

Remove parts with `rm_header()`, `rm_stubhead()`, `rm_spanners()`, `rm_footnotes()`, `rm_source_notes()`.

## A complete report table
```python
import polars as pl
import polars.selectors as cs
from great_tables import GT, loc, md, vals

sales = pl.DataFrame(
    {
        "region": ["North", "North", "South", "South"],
        "store": ["Leeds", "York", "Bath", "Exeter"],
        "rev_q1": [120_500.0, 98_250.0, 143_900.0, None],
        "rev_q2": [131_000.0, 101_400.0, 139_250.0, 88_100.0],
        "growth": [0.087, 0.032, -0.032, None],
    }
)

table = (
    GT(sales, rowname_col="store", groupname_col="region", id="sales-h1")
    .tab_header(title="Revenue by store", subtitle=md("First half, **2026**"))
    .tab_stubhead(label="Store")
    .tab_spanner(label="Revenue (GBP)", columns=cs.starts_with("rev_"))
    .cols_label(rev_q1="Q1", rev_q2="Q2", growth="Q1→Q2")
    .fmt_currency(columns=cs.starts_with("rev_"), currency="GBP", decimals=0)
    .fmt_percent(columns="growth", decimals=1, force_sign=True)
    .sub_missing(missing_text="–")
    .summary_rows(
        fns={"Total": pl.col("rev_q1", "rev_q2").sum()},
        fmt=lambda x: vals.fmt_currency(x, currency="GBP", decimals=0),
        missing_text="",
    )
    .tab_footnote("Exeter opened in April.", locations=loc.stub(rows=["Exeter"]))
    .tab_source_note("Source: finance ledger, 2026-07-01.")
)
html = table.as_raw_html()
```
- `summary_rows` needs row groups (`groupname_col=`), else `ValueError`; `grand_summary_rows` works without. Both compute from the **raw** data: `fns` maps a row label to a Polars expression, or for pandas a callable `lambda df: …` per group. `fmt` takes a `vals.fmt_*` function (or a lambda calling one); without it the raw numbers show.
- Summary cells for columns not covered by `fns` show `missing_text` (default `"---"`). `columns=` raises `NotImplementedError` in 1.2.0: limit columns through the expressions in `fns`.
- `grand_summary_rows` summarises all rows, below everything.

## Labels and text
- `cols_label(rev_q1="Q1")` or `cols_label(cases={"rev q1": "Q1"})` for names that aren't identifiers.
- Plain strings are escaped. `md("**bold**")` renders Markdown, `html("<abbr title='…'>GBP</abbr>")` raw HTML (trusted).
- Units notation in labels: `"Density ({{people km^-2}})"` renders a superscript −2; `{{…}}` is parsed in `cols_label`, `tab_spanner` and `fmt_units`.
- `cols_label_with(fn=str.title)` relabels many columns with a function.

## Stub and groups
- `rowname_col="store"` moves that column into the stub (rendered `<th scope="row">`). A list of columns gives a hierarchical stub [1.1]; repeated outer values merge (`scope="rowgroup"`).
- `groupname_col="region"` makes group heading rows in data order; reorder with `row_group_order(["South", "North"])`. `tab_options(row_group_as_column=True)` puts the group label in a column.
- `tab_stub_indent(rows=[…], indent=2)` indents row labels (an integer level, or `"increase"`/`"decrease"`).
- Rows with a missing group value form a group with an empty heading: fill them first (`pl.col("region").fill_null("Other")`).

## Columns
`cols_hide(columns)`, `cols_unhide`, `cols_move(columns, after="x")`, `cols_move_to_start`, `cols_move_to_end`, `cols_reorder`, `cols_align(align="left"|"center"|"right", columns)`, `cols_align_decimal(columns)` [1.1], `cols_width(cases={"col": "120px"})` (px or %), `cols_merge(columns, pattern="{1} ({2})")`, `cols_merge_range(col_begin, col_end)`, `cols_merge_uncert`, `cols_merge_n_pct`. Hidden columns stay usable in `rows=` expressions and `from_column()`.

`auto_align=True` right-aligns numbers and dates, left-aligns text. An unknown column name raises (`The table has no column named 'x'`).

## Column selection (`columns=`)
| Form | Example |
|---|---|
| name or list of names | `"growth"`, `["rev_q1", "rev_q2"]` |
| Polars selectors (Polars data) | `cs.numeric()`, `cs.starts_with("rev_")`, `cs.by_dtype(pl.Date)` |
| index or list of indexes | `0`, `[1, 2]` |
| callable on the name | `lambda name: name.startswith("rev_")` [1.2 for Polars] |
| `None` | all columns (for most methods) |

Stub and group columns are excluded from selections [1.1]; target the stub with `loc.stub()`.

## Row selection (`rows=`)
| Form | Example |
|---|---|
| Polars expression | `rows=pl.col("growth") < 0` |
| pandas callable | `rows=lambda df: df["growth"] < 0` |
| row indexes | `rows=[0, 2]` |
| stub row names | `rows=["Leeds", "York"]` (needs `rowname_col`) |
| `None` | all rows |

Missing values in a mask count as not selected [1.2].

## Locations (`loc.*`) for `tab_style`, `tab_footnote`, `text_transform`
`loc.header()`, `loc.title()`, `loc.subtitle()`, `loc.stubhead()`, `loc.column_header()`, `loc.column_labels(columns)`, `loc.spanner_labels(ids)`, `loc.row_groups(rows)`, `loc.stub(rows)`, `loc.body(columns, rows, mask=None)`, `loc.summary(groups, columns, rows)`, `loc.summary_stub(…)`, `loc.grand_summary(…)`, `loc.grand_summary_stub(…)`, `loc.footer()`, `loc.footnotes()`, `loc.source_notes()`. `loc.body(mask=pl.col(...) > 0)` (Polars only) selects cells across columns at once.

## Reusable building blocks
```python
import polars as pl
from great_tables import GT


def house_style(gt: GT) -> GT:
    return gt.opt_table_font(stack="system-ui").opt_row_striping().tab_options(table_font_size="14px")


table = GT(pl.DataFrame({"a": [1, 2]}), id="a").pipe(house_style)
```

## Sources
- https://posit-dev.github.io/great-tables/reference/ (GT, tab_header, tab_spanner, summary_rows, loc)
- User Guide "Header, Footer and Stub", "Column Labels", "Summary Rows", "Column Selection", "Row Selection", "Location Selection" (repo tag `v1.2.0`)
- Release PR titles v0.24.0..v1.2.0 (hierarchical stub, footer order, selection changes)
- Local check: great_tables 1.2.0 with Polars 2.2.0 and pandas 3.1.2
