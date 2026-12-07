# Formatting values, missing data, escaping, rich cells

Read when: turning raw numbers, dates or text into display strings; locales; missing values; replacing values; Markdown or HTML inside cells; untrusted text; links, images, icons, flags, sparklines.

## Rules
- Formatting changes only what is shown; sorting (interactive), `data_color`, `tab_style_body` and summary rows still use raw values.
- Pick the formatter by meaning: `fmt_integer`, `fmt_number`, `fmt_currency`, `fmt_percent`, `fmt_date`/`fmt_time`/`fmt_datetime`. Don't pre-format in the DataFrame (strings lose alignment, locale and sorting).
- Call `sub_missing()` on every table that can hold nulls or NaN. Without it a missing value prints `None` (or `NaN`) **even in formatted columns**.
- Apply a numeric formatter only to numeric columns: `fmt_number` on a string column raises `TypeError` in 1.2.0.
- A formatter's output is inserted as HTML without escaping. Only unformatted cells, `fmt_passthrough()` (default `escape=True`), `sub_*` replacement text and plain-string labels/notes are escaped [1.0].
- `fmt(fn)` calls `fn` on each raw value, including `None`: handle it, and escape any text you embed (`html.escape`).
- The last `fmt_*` targeting a cell wins. `sub_*` apply after formatting.

## Numbers
```python
import polars as pl
from great_tables import GT

metrics = pl.DataFrame(
    {
        "item": ["Revenue", "Users", "Conversion", "Latency"],
        "value": [1_234_567.891, 48_210.0, 0.0347, None],
    }
)

table = (
    GT(metrics, rowname_col="item", id="metrics")
    .fmt_currency(columns="value", rows=[0], currency="USD", compact=True)   # $1.23M
    .fmt_integer(columns="value", rows=[1])                                  # 48,210
    .fmt_percent(columns="value", rows=[2], decimals=1)                      # 3.5%
    .sub_missing(columns="value", missing_text="n/a")
)
```
Common arguments on numeric formatters: `decimals`, `n_sigfig`, `drop_trailing_zeros`, `use_seps`, `sep_mark`/`dec_mark`, `scale_by`, `compact` (K/M/B), `pattern="{x} kg"`, `force_sign`, `accounting` (parentheses for negatives), `locale`.

| Formatter | Notes |
|---|---|
| `fmt_number(decimals=2)` | general numbers |
| `fmt_integer()` | rounds, no decimals |
| `fmt_currency(currency="EUR", use_subunits=True, placement="left")` | ISO 4217 code; `decimals` defaults to the currency's minor unit |
| `fmt_percent(scale_values=True)` | `0.25` -> `25.00%`; `scale_values=False` if data is already 25 |
| `fmt_scientific`, `fmt_engineering`, `fmt_number_si`, `fmt_bytes(standard="decimal" or "binary")`, `fmt_partsper`, `fmt_fraction` [1.0], `fmt_roman`, `fmt_index` [1.0] | specialised |
| `fmt_units()` | units notation in cells (`"m^2 s^-1"`); `fmt_chem()` [1.0] for formulas |
| `cols_align_decimal()` [1.1] | lines numbers up on the decimal mark |

## Locales
- Table-wide: `GT(df, locale="de")` or `.with_locale("de")`; per call: `fmt_number(locale="fr")`. Babel locale names, case-insensitive [1.0].
- `de`: `1.234.567,89`; `fr`: `1 234 567,89` (narrow no-break spaces); dates are localized too (`9 März 2026`).
- Locale sets marks and grouping (including minimum grouping digits [1.1]); explicit `sep_mark`/`dec_mark` override it.

## Dates and times
- `fmt_date(date_style=…)`: `"iso"` (default), `"day_month_year"`, `"month_day_year"`, `"m_day_year"`, `"wday_month_day_year"`, `"year_quarter"`, `"year_week"`, or a CLDR skeleton (`"yMMMd"`, `"yMMMEd"`, `"MMMd"`, `"yQQQ"`, …).
- `fmt_time(time_style=…)`: `"iso"`, `"iso-short"`, `"h_m_p"`, `"Hm"`, `"hm"`, `"Hms"`, …; `fmt_datetime(date_style, time_style, sep=" ", format_str=None)` (or a `strftime` `format_str`).
- Input: `date`/`datetime` columns, or ISO strings (`"2026-03-09"`, `"2026-03-09 14:30:00"`). Convert timezone-aware values to the zone you want to show before `GT()` (a Polars `+05:00` value printed in UTC in a local check).
- `fmt_duration(input_units="seconds", output_units=["hours", "minutes"], duration_style="narrow"|"wide"|"colon-sep"|"iso")` for elapsed time.

## Missing and special values
| Method | Replaces | Default text |
|---|---|---|
| `sub_missing(missing_text=None)` | null, NaN | an em dash |
| `sub_zero(zero_text="nil")` | exact zeros | `nil` |
| `sub_small_vals(threshold=0.01)` | `0 < x < threshold` (`sign="-"`: negatives) | `<0.01` |
| `sub_large_vals(threshold=1e12)` | `x >= threshold` (`sign="-"`: negatives) | `≥1e+12` |
| `sub_values(values=…, pattern=…, fn=…, replacement=…)` | matches | given |

Replacement strings are escaped; pass `html("…")`/`md("…")` as `missing_text` for markup.

## Booleans, links, text
- `fmt_tf(tf_style=…, true_val=None, false_val=None, na_val=None, colors=None)`; styles: `"true-false"` (default), `"yes-no"`, `"up-down"`, `"check-mark"`, `"circles"`, `"squares"`, `"diamonds"`, `"arrows"`, `"triangles"`, `"triangles-lr"`.
- `fmt_url(label=None, as_button=False, target="_blank")`, `fmt_email(display_name=None)` [1.0]. **In 1.2.0 these don't escape or validate the URL**: a value like `x" onmouseover="…"` or `javascript:…` passes into `href`. Validate (`https://` only) and reject or escape untrusted URLs first (fixed on `main` after 1.2.0, unreleased).
- `text_replace(pattern, replacement, locations)`, `text_case_match(("a", "b"), …, default=None)`, `text_case_when((predicate, "x"), …)`, `text_transform(locations, fn)`. These receive the cell's **rendered** text (already escaped for unformatted cells) and insert what they return as HTML.

## Markdown and HTML in cells
```python
import html as html_lib

import polars as pl
from great_tables import GT

posts = pl.DataFrame(
    {
        "title": ["Release **1.2**", "Fix <b>bug</b>"],      # trusted (written by us)
        "author": ["<script>alert(1)</script>", "Grace"],     # untrusted (user input)
        "votes": [12, None],
    }
)

table = (
    GT(posts, id="posts")
    .fmt_markdown(columns="title")                 # Markdown -> HTML; raw HTML inside passes through
    .fmt(lambda v: f"<em>{html_lib.escape(v)}</em>", columns="author")   # escape untrusted text yourself
    .fmt_integer(columns="votes")
    .sub_missing(columns="votes", missing_text="0")
)
```
- `fmt_markdown()` and `md()` keep raw HTML and `javascript:` links from the source text: use them only on trusted text.
- To mark whole cells as trusted HTML: `fmt_passthrough(columns, escape=False)` or `fmt(lambda v: html(v).to_html())`. Returning an `html()` object directly from `fmt` renders its repr; call `.to_html()`.
- In headers, labels, footnotes and notes: plain `str` is escaped; `md("…")`/`html("…")` are trusted.

## Images, icons, flags, sparklines
```python
import polars as pl
from great_tables import GT, from_column

teams = pl.DataFrame(
    {
        "country": ["GB", "JP"],
        "logo": ["https://example.com/gb.png", "https://example.com/jp.png"],
        "logo_alt": ["UK team logo", "Japan team logo"],
        "form": [[3.0, 5.0, 4.0, 8.0], [6.0, 5.0, 5.0, 4.0]],
        "status": ["circle-check", "circle-xmark"],
    }
)

table = (
    GT(teams, id="teams")
    .fmt_flag(columns="country")                                    # inline SVG, titled with the country
    .fmt_image(columns="logo", height=24, alt=from_column("logo_alt"))
    .fmt_nanoplot(columns="form", plot_type="line", alt="Recent form: {x}")
    .fmt_icon(columns="status")                                     # Font Awesome name, aria-hidden
    .cols_hide(columns="logo_alt")
)
```
- `fmt_image(path=None, file_pattern="{}", encode=True, height=None, width=None, alt=None)`: local files are inlined as base64 `data:` URIs (`encode=False` links them); URLs are linked as-is.
- `fmt_nanoplot(plot_type="line" | "bar" | "boxplot", reference_line=None, autoscale=False, options=nanoplot_options(...))`: column values are lists, or strings of numbers separated by spaces/commas. Output is inline SVG with an `aria-label` summary [1.1].
- `fmt_icon` uses bundled Font Awesome data [1.2] (no network); `fill_color` can be a dict per icon name. Icons are decorative: keep text nearby.
- `fmt_flag` takes ISO 3166-1 alpha-2/alpha-3 codes; invalid codes are left as text [1.1].

## Formatting outside a table: `vals`
`from great_tables import vals` mirrors the formatters for plain values: `vals.fmt_number([1.5, 2], decimals=1) == ["1.5", "2.0"]`, `vals.fmt_currency(3.0, currency="JPY") == ["&#165;3"]`. They return lists of HTML strings (entities included). Use them in `summary_rows(fmt=…)` and labels.

## Sources
- https://posit-dev.github.io/great-tables/reference/ (fmt_*, sub_*, text_*, vals)
- User Guide "Formatting Values" (HTML escaping section), "More Formatting", "Substituting Values", "Text Transforms", "Nanoplots" (repo tag `v1.2.0`)
- great-tables PR #1257 (escaping in `fmt_url`/`fmt_email`, merged 2026-12-05, after 1.2.0)
- Local check with great_tables 1.2.0: missing values, `fmt()` receiving `None`, escaping per method, `fmt_url` attribute injection, `fmt_markdown` raw HTML, locales
