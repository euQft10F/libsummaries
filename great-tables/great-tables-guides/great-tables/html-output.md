# HTML output: strings, files, web apps, email

Read when: putting a table into a web page, template, email, static site or file; several tables on one page; overriding or adding CSS; Content Security Policy; accessibility of the output; notebooks and Quarto.

## Rules
- Set the id: `GT(df, id="orders")` or `.with_id("orders")`. Without it a fresh random 10-letter id is drawn on **every** `as_raw_html()` call, and header ids are bare (`id="title"`, `id="<column name>"`), so two tables on one page get duplicate ids and broken `aria-labelledby`/`headers` links. With an id, all header ids are prefixed (`orders-title`, `orders-amount`) and output is byte-for-byte reproducible.
- Ids must be unique per page and valid CSS identifiers (letters, digits, `-`, `_`; don't start with a digit), since the CSS selects `#<id>`.
- Take HTML from `as_raw_html()` / `write_raw_html()`. A `GT` also has `__html__()` (same string) and `_repr_html_()` (notebooks) and `__ft__()` (FastHTML) [1.2]. `str(gt)` is a debug repr, not HTML.
- Static tables contain no JavaScript. They need an inline `<style>` block (or `inline_css=True`).
- Escaping is on for unformatted body cells and plain-string labels, titles, notes and footnotes [1.0]. See formatting-values.md before putting user-supplied text through `fmt()`, `fmt_passthrough(escape=False)`, `fmt_markdown()`, `md()` or `html()`.

## What `as_raw_html()` returns
```html
<div id="orders" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>
#orders table { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, …; }
#orders .gt_table { display: table; border-collapse: collapse; … }
…
</style>
<table class="gt_table" aria-labelledby="orders-title" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
<thead> … title/subtitle rows (td.gt_heading), column labels (th.gt_col_heading scope="col" id="orders-amount") … </thead>
<tbody class="gt_table_body"> <tr><td headers="orders-amount" class="gt_row gt_right">$1,234.00</td></tr> … </tbody>
<tfoot> … footnotes, then source notes … </tfoot>
</table>
</div>
```
- The wrapper `div` is the scroll container (`tab_options(container_*)`); the table is centred inside it (`margin: auto`).
- Every CSS rule is scoped to `#<id>` [1.2], so the table's CSS never leaks into the page. The page's CSS **can** leak into the table (see "Page CSS fights the table").
- Classes you can target: `gt_table`, `gt_heading`, `gt_title`, `gt_subtitle`, `gt_col_headings`, `gt_col_heading`, `gt_column_spanner`, `gt_table_body`, `gt_row`, `gt_stub`, `gt_group_heading`, `gt_striped`, `gt_summary_row`, `gt_grand_summary_row`, `gt_footnotes`, `gt_footnote`, `gt_footnote_marks`, `gt_sourcenotes`, `gt_sourcenote`, `gt_left`/`gt_center`/`gt_right`.

## Options
| Call | Result |
|---|---|
| `as_raw_html()` | fragment: `div` + `<style>` + `table` |
| `as_raw_html(make_page=True)` | `<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"/></head><body>…</body></html>`; no `<title>`, no viewport meta |
| `as_raw_html(inline_css=True)` | no `<style>`; every rule copied into `style=""` attributes (needs `css-inline`, else `ImportError`) |
| `as_raw_html(all_important=True)` | every declaration gets `!important` |
| `as_raw_html(runtime="none")` [1.2] | interactive tables only: omit the JS/CSS runtime (interactive-tables.md) |
| `write_raw_html(path, encoding="utf-8", newline=None, …)` | same options, written to a file; returns `None` |

`make_page=True` is fine for a quick file to open or attach. For a page you publish, write your own template (title, viewport, site CSS) and insert the fragment.

## Writing a standalone file
```python
from pathlib import Path

import polars as pl
from great_tables import GT

orders = pl.DataFrame({"region": ["North", "South"], "amount": [1234.0, None]})

table = (
    GT(orders, id="orders")
    .tab_header(title="Orders by region")
    .cols_label(region="Region", amount="Amount")
    .fmt_currency(columns="amount")
    .sub_missing(missing_text="–")
)

out = Path("build")
out.mkdir(exist_ok=True)
table.write_raw_html(out / "orders.html", make_page=True)
```

## Jinja2 and Flask
Jinja's autoescape calls `__html__()`, so a `GT` object can go straight into `{{ table }}` without `|safe`. Pass the object (or `Markup(table.as_raw_html())`), never a plain `str` of the HTML (it gets escaped) and never user text marked safe.
```python
import polars as pl
from flask import Flask, render_template_string
from great_tables import GT

app = Flask(__name__)

PAGE = """<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8"><title>{{ title }}</title>
<meta name="viewport" content="width=device-width, initial-scale=1"></head>
<body><main>{{ table }}</main></body>
</html>"""


def orders_table(df: pl.DataFrame) -> GT:
    return (
        GT(df, id="orders")
        .tab_header(title="Orders")
        .fmt_currency(columns="amount")
        .sub_missing()
    )


@app.get("/orders")
def orders() -> str:
    df = pl.DataFrame({"customer": ["<script>alert(1)</script>", "Ada"], "amount": [10.0, 25.5]})
    return render_template_string(PAGE, title="Orders", table=orders_table(df))
```
The `<script>` customer name renders as text (`&lt;script&gt;…`): unformatted cells are escaped.

## Django and FastHTML
- Django turns template values into strings first, so `{{ table }}` would print the repr. Pass `mark_safe(table.as_raw_html())` from the view (or `{{ table_html|safe }}`).
- FastHTML: a `GT` works as a component (`Div(table)`) or route return value via `__ft__()` [1.2]; for raw HTML use `NotStr(table.as_raw_html())`.

## Email
```python
import polars as pl
from great_tables import GT

summary = pl.DataFrame({"metric": ["Signups", "Churn"], "value": [1520.0, 0.031]})

email_html = (
    GT(summary, id="weekly")
    .tab_header(title="Weekly summary")
    .fmt_integer(columns="value", rows=[0])
    .fmt_percent(columns="value", rows=[1], decimals=1)
    .as_raw_html(inline_css=True)
)
assert "<style" not in email_html
```
- Install `css-inline` (`pip install "great_tables[extra]"`).
- Don't use `opt_interactive()`/`GTI` in email: `inline_css` is ignored for them, with a warning [1.2]; use `opt_interactive(active=False)` or leave it off.
- Google fonts (`google_font()`) arrive via `@import` in `<style>`, which inlining drops; most clients block web fonts anyway. Use `opt_table_font(stack=...)` system stacks.
- Embed the fragment in the email body; images from `fmt_image()` are inlined as base64 by default (`encode=True`), which some clients block.

## Several tables on one page
- Distinct ids per table. Each fragment carries its own `<style>`; that is expected and harmless.
- For shared look, define the styling once in a Python function that takes a `GT` and returns a `GT`, and apply it with `gt.pipe(house_style)`.
- Interactive tables: include the runtime once in `<head>` with `runtime_tags()`, give each table `as_raw_html(runtime="none")` (interactive-tables.md).

## Page CSS fights the table
Site-wide rules (Bootstrap, Tailwind preflight, a CMS theme) may restyle `table`, `th`, `td` or `tr:nth-child`.
- First try `as_raw_html(all_important=True)`: GT's own declarations win against non-`!important` page rules.
- Otherwise add targeted overrides with `opt_css()` scoped to the id; don't edit the generated HTML.
- Quarto: GT sets `data-quarto-disable-processing="false"`; set `tab_options(quarto_disable_processing=True)` if Quarto's Bootstrap table styling interferes.

## Size, width and scrolling
```python
import polars as pl
from great_tables import GT

wide = pl.DataFrame({f"col_{i}": [i * 1.5] for i in range(30)})

table = (
    GT(wide, id="wide")
    .fmt_number(columns=None, decimals=1)  # None = all columns
    .tab_options(
        container_width="100%",        # wrapper div width
        container_overflow_x="auto",   # horizontal scroll inside the wrapper
        table_width="auto",            # or "100%" to stretch the table
        table_font_size="14px",
    )
    .cols_width(cases={"col_0": "120px"})
)
```
- `container_height` + `container_overflow_y="auto"` gives a scrolling box (header rows scroll too; for sticky labels use an interactive table with `height=`).
- `table_layout="fixed"` with `cols_width` gives predictable column widths.

## Custom CSS
```python
import polars as pl
from great_tables import GT

df = pl.DataFrame({"name": ["Ada", "Linus"], "score": [97.5, 88.0]})

table = (
    GT(df, id="scores")
    .fmt_number(columns="score", decimals=1)
    .opt_css(
        """
        #scores .gt_table { font-variant-numeric: tabular-nums; }
        #scores .gt_row:hover { background-color: #f3f6fa; }
        @media (prefers-color-scheme: dark) {
          #scores .gt_table, #scores .gt_heading, #scores .gt_col_heading { background-color: #1e1e1e; color: #e6e6e6; }
        }
        """
    )
)
```
- `opt_css()` appends to the table's `<style>`; with `add=False` it replaces earlier `opt_css`. Always prefix selectors with `#<id>`, which requires a fixed id.
- 1.2.0 has no built-in dark mode. A media query like the one above is the workaround; cover every part you use (body cells, stub, footnotes) and test both schemes.
- For a style on specific cells, use `tab_style(style.css("…"), loc.…)` instead (styling.md).

## Content Security Policy
- Static table: inline `<style>` and `style=""` attributes, no scripts. The policy needs `style-src 'unsafe-inline'` (or put the fragment through `inline_css=True`, which still uses `style=""`).
- `google_font()` adds `@import url('https://fonts.googleapis.com/…')`: allow `fonts.googleapis.com` in `style-src` and `fonts.gstatic.com` in `font-src`, or use system font stacks.
- `fmt_image()` emits `data:` URIs by default: allow `img-src data:` or pass `encode=False` to link the files.
- Interactive tables add scripts: see interactive-tables.md (`runtime_tags(url=…, nonce=…)`).

## Accessibility (built in, nothing to set up)
- Column labels and spanners are `<th scope="col">`/`"colgroup"`; stub cells `<th scope="row">`; every body cell lists its headers in `headers=""` [1.1]. Use `rowname_col=` for the identifying column so it becomes a row header.
- A title from `tab_header()` names the table: `aria-labelledby` (and `aria-describedby` for the subtitle) [1.1]. Always give a title.
- `fmt_image(alt=…)`, `fmt_nanoplot(alt=…)` set text alternatives; flags are titled; icons are hidden from assistive tech, so keep a text label beside them [1.1].
- `data_color()` picks contrasting text (APCA by default); don't encode meaning in color alone.

## Notebooks, Quarto, scripts
- Jupyter, VS Code, Quarto, marimo: a `GT` as the last expression renders via `_repr_html_()`.
- From a script or REPL: `table.show()` (`target="auto" | "notebook" | "browser"`) opens a browser when there's no notebook.
- Polars `df.style` returns a `GT` (same API).

## Sources
- https://posit-dev.github.io/great-tables/reference/GT.as_raw_html.html, …/GT.write_raw_html.html, …/GT.opt_css.html, …/GT.with_id.html
- User Guide: "Exporting and Saving Tables", "Formatting Values" (HTML escaping), "Accessibility" (repo tag `v1.2.0`, `user_guide/21-*.qmd`, `08-*.qmd`, `23-*.qmd`)
- `great_tables/web.py` docstring (Flask, Django, FastHTML) at tag `v1.2.0`
- Local check with great_tables 1.2.0: id prefixes, random ids, CSS scoping, `make_page` head, `inline_css` without `css-inline`, Jinja autoescape, escaping of `<script>` cell text
