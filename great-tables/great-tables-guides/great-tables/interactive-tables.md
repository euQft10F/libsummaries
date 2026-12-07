# Interactive tables: `opt_interactive()`, `GTI`, the JS runtime

Read when: readers should sort, search, filter, page or select rows in the browser; several interactive tables on a page; Flask/Django/FastHTML pages with interactive tables; Shiny, Streamlit, marimo, Panel, Solara or Jupyter widgets.

## Rules
- Two entry points, one engine (the `<gt-table>` custom element, since 1.2): `GT(...).opt_interactive(...)` for a published table readers can browse; `GTI(...)` (a `GT` subclass with `i_*` methods) for a table that is a tool (filters per column, saved views, export, selection, linked tables).
- The table's own HTML is still the static GT table, inside `<gt-table>`; it reads fine before or without JavaScript.
- Every row is in the HTML (unless rows stay in Python with `i_scale()` in a widget or Shiny). Warnings fire above 3,000 rows, 10 MB of HTML, or 1,000 rows shown at once; filter or aggregate first, keep pagination on.
- Each `as_raw_html()` of an interactive table inlines the runtime (~260 KB of JS+CSS). One table per page: fine. Several, or a site: `runtime_tags()` once + `as_raw_html(runtime="none")` per table.
- Not for email, images, PDF or LaTeX. `GTI.gtsave()`, `.save()`, `.as_latex()` raise `TypeError`; `inline_css=True` is ignored with a warning. Use `opt_interactive(active=False)` or a plain `GT` there.
- `data_color()`, `tab_style()` and formats are computed on the full data and travel with rows when sorted or filtered.
- Sorting uses raw values, not formatted text; rows sort within their row groups.

## `opt_interactive()`
```python
import polars as pl
from great_tables import GT, data

cars = data.pl.gtcars.select(["mfr", "model", "year", "hp", "msrp"])

table = (
    GT(cars, id="cars")
    .cols_label(mfr="Make", model="Model", year="Year", hp="HP", msrp="MSRP")
    .fmt_integer(columns=["year", "hp"], use_seps=False)
    .fmt_currency(columns="msrp", decimals=0)
    .opt_interactive(
        use_search=True,
        use_filters=True,
        use_page_size_select=True,
        page_size_default=10,
        page_size_values=[10, 25, 50],
        pagination_type="numbers",   # "simple" | "full" | "jump"
    )
)
html = table.as_raw_html()
```
Arguments (defaults): `active=True`, `use_pagination=True`, `use_pagination_info=True`, `use_sorting=True`, `use_search=False`, `use_filters=False`, `use_resizers=False`, `use_highlight=False`, `use_compact_mode=False`, `use_text_wrapping=True`, `use_page_size_select=False`, `page_size_default=10`, `page_size_values=None`, `pagination_type="numbers"`, `height="auto"` (a number or CSS length scrolls the body with sticky labels; pair with `use_pagination=False`), `selection_mode=None` (`"single"`/`"multiple"`). Same options as R gt's `opt_interactive()`; also settable as `tab_options(ihtml_*)`.

## `GTI`
```python
import polars as pl
from great_tables import GTI, data

cars = data.pl.gtcars.select(["mfr", "model", "year", "hp", "msrp"])

table = (
    GTI(cars, id="explore-cars")
    .cols_label(mfr="Make", model="Model", year="Year", hp="HP", msrp="MSRP")
    .fmt_integer(columns=["year", "hp"], use_seps=False)
    .fmt_currency(columns="msrp", decimals=0)
    .i_cols_filter(columns="mfr", type="facet")
    .i_cols_filter(columns=["hp", "msrp"])           # type="auto": range for numbers
    .i_view(filter='hp >= 500', sort="-hp")           # initial view; query text or dict
    .i_pagination(page_size=25, page_sizes=[25, 50, 100])
    .i_export(["csv", "clipboard"], filename="cars")
    .i_view_state(url=True, storage=False)            # keep the reader's view in the URL
)
```
- `GTI(data, rowname_col, groupname_col, auto_align, id, locale, preset="report" | "explorer", order_by=None)`. Data may also be a Polars `LazyFrame`, DuckDB relation or Ibis table (collected when shown, or paged from Python with `i_scale()`).
- `GTI.from_gt(gt_table)` converts an existing `GT` (keeps `opt_interactive` settings); also works on Polars `df.style`.
- `preset="explorer"`: every column filterable/profiled/hideable, compact monospaced rows, CSV export; good for looking through data, not for publishing.
- Defaults: sorting, search and column resizing on; 10-row pages with a page-size picker (10/25/50/100); no filters, selection or export.

| Method | Purpose |
|---|---|
| `i_sorting(enabled)`, `i_search(enabled)`, `i_resizing(enabled)` | table-wide switches |
| `i_pagination(enabled, page_size=10, page_sizes=(10, 25, 50, 100), info=True)` | paging |
| `i_scroll(height)` | scrolling body, sticky labels, drag handle |
| `i_selection("single" or "multiple" or None)` | row selection |
| `i_cols_filter(columns, type="auto" or "text"/"facet"/"range"/"date"/"bool")` | per-column filters |
| `i_cols_controls(columns, sortable, searchable, resizable, hideable, reorderable, groupable, display, data_color)` | per-column permissions (`display=False`: query-only column; `data_color="recompute"` recolours from rows kept) |
| `i_cols_pin(columns, side="left")`, `i_cols_priority(columns, priority)` | wide tables; which columns drop first in narrow containers |
| `i_cols_profile(columns, plot="auto")` | mini distribution plots under labels |
| `i_responsive(mode="auto", stack_below=420)` | collapse to cards in narrow containers |
| `i_display(highlight, compact, wrap, monospace, parts)`, `i_inspect(...)` | look; row numbers/dtypes/status line |
| `i_view(filter, sort, hidden, group_by)` | initial view |
| `i_view_state(url=True, storage=False, undo=True)` | persist the reader's view; undo/redo |
| `i_export(formats=("csv", "clipboard"), filename=None)` | `"csv"`, `"tsv"`, `"json"`, `"clipboard"`, `"code"` |
| `i_row_details(content)` | expandable row content (callable on a row dict, or a column name) |
| `i_link(group, on=None)` | selecting rows in one table filters others in the same group |
| `i_scale(engine="auto")`, `i_as_widget()` | rows kept in Python (widgets/Shiny); Jupyter anywidget |

### Query text for `i_view(filter=…)`
Clauses: `name contains "text"`, `name matches /regex/i`, `name in ("A", "B")`, `name >= 10`, `when < "2023-05-08"`, `name top 10`, `name bottom 5`, `name is null`; combine with `and`, `or`, `not`, parentheses; `not in`, `not contains`, `is not null`. Non-identifier column names go in backticks. Each clause's column needs an `i_cols_filter` of a matching type, or rendering raises. A dict form (`{"and": [{"col": "hp", "op": "gte", "value": 500}]}`) is accepted too.

## Pages your app renders (Flask, Django, FastHTML, static sites)
```python
from pathlib import Path

import polars as pl
from great_tables import GTI, data
from great_tables.web import runtime_tags, write_runtime

cars = data.pl.gtcars.select(["mfr", "model", "year", "hp", "msrp"])
static = Path("static/gti")
write_runtime(static)          # writes gti.js and gti.css; run at build/deploy time

tables = [
    GTI(cars, id="by-make").i_cols_filter(columns="mfr", type="facet"),
    GTI(cars, id="pick").i_selection("multiple"),
]
head = runtime_tags(url="/static/gti/")   # <link …gti.css?v=…> + <script src=…gti.js?v=… defer>
body = "\n".join(t.as_raw_html(runtime="none") for t in tables)
page = f"<!DOCTYPE html><html lang='en'><head><meta charset='utf-8'>{head}</head><body>{body}</body></html>"
```
- `runtime_tags(url=None, nonce=None)`: with `url`, link tags (cacheable, versioned `?v=` hash); without, the runtime inline. Returns a `str` with `__html__`, so Jinja shows it unescaped.
- In Jinja/Flask pass `Markup(t.as_raw_html(runtime="none"))`; Django `mark_safe(...)`; FastHTML `NotStr(...)`, runtime via `fast_app(hdrs=(runtime_tags(),))`.
- CSP: serve the files (`script-src 'self'`) or pass `nonce=`. The table spec is `<script type="application/json">` (data, not executed). Table CSS is inline: `style-src 'unsafe-inline'` is still required.
- Re-run `write_runtime()` whenever `great_tables` is upgraded (the `?v=` hash changes).
- `i_scale()` tables need a live Python backend; in a server-rendered page all rows go to the browser.

## Notebooks and apps
| Host | API | State you can read/set |
|---|---|---|
| Jupyter (anywidget, `great_tables[widget]`) | `w = GTI(df)....i_as_widget()` | `w.query`, `w.search`, `w.sort`, `w.selection`, `w.rows`, `w.view(selected=False)`, `w.on_change(cb)` |
| marimo (`great_tables[marimo]`) | `from great_tables.marimo import mo_gti`; `t = mo_gti(table)` | `t.value` dict (`query`, `search`, `sort`, `rows`, `selection`); `t.view()` |
| Shiny for Python | `from great_tables.shiny import output_gt, render_gt, update_gti` | `input.<id>_view()`, `input.<id>_rows()`, `input.<id>_selection()`; `update_gti(id, query=, search=, sort=, selection=)` |
| Streamlit (`great_tables[streamlit]`) | `from great_tables.streamlit import st_gti, update_gti`; `state = st_gti(table, key="cars")` | `state.query/search/sort/rows/selection`; `update_gti("cars", sort="-hp")` in a callback |
| Panel (`great_tables[panel]`) | `from great_tables.panel import GTIPane` | params `query`, `search`, `sort`, `rows`, `selection`; `pane.data(selected=False)` |
| Solara (`great_tables[solara]`) | `from great_tables.solara import GTITable` | reactive `query`/`search`/`sort`/`selection`, `on_rows=` |

All accept a `GTI` or a `GT` with `opt_interactive()`. Changes set from Python apply after the browser renders; read results in a later cell/re-run. `rows` is `None` until the browser has shown an `opt_interactive()` table.

## Sources
- User Guide "Making Tables Interactive", "GTI Tables", "GTI in Python and Apps" (repo tag `v1.2.0`, `user_guide/24-*.qmd`–`26-*.qmd`)
- https://posit-dev.github.io/great-tables/reference/GTI.html, …/GT.opt_interactive.html, `great_tables/web.py` docstrings
- Release PR titles v1.1.0..v1.2.0 (GTI, `opt_interactive` engine switch, web helpers, app adapters)
- Local check with great_tables 1.2.0: runtime size, `runtime="none"`, `inline_css` warning, `runtime_tags(url=…)`, `write_runtime()`
