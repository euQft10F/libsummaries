# Styling: cell styles, conditional styles, colour scales, themes, fonts

Read when: changing colours, fonts, borders, padding or alignment; highlighting cells by value; heatmaps; applying a house theme.

## Rules
- Whole-table look: `tab_options()` and `opt_*()`. Specific cells or parts: `tab_style(style, locations)`. Value-driven: `tab_style_body()` or `data_color()`. Raw CSS (`opt_css`) last (html-output.md).
- `tab_style` writes inline `style=""` on the targeted cells, so it travels into `inline_css`, interactive tables (styles follow rows when sorted) and images.
- Pair colour with another cue (bold, a symbol, the value itself) and prefer colour-blind-safe palettes (`"viridis"`, `"cividis"`).
- Don't fight the defaults cell by cell: set a theme (`opt_stylize`) or one `house_style` function, then target exceptions.
- CSS lengths are strings: `"14px"`, `"90%"`, `"1em"`; `px(14)` and `pct(90)` build them.

## `tab_style` with `style.*` and `loc.*`
```python
import polars as pl
from great_tables import GT, loc, style

scores = pl.DataFrame(
    {
        "team": ["Ada", "Basil", "Cleo", "Dov"],
        "score": [97.0, 64.5, 81.0, 45.0],
        "delta": [4.0, -3.5, 0.0, -9.0],
    }
)

table = (
    GT(scores, rowname_col="team", id="scores")
    .tab_header(title="Quarterly scores")
    .fmt_number(columns=["score", "delta"], decimals=1, force_sign=False)
    .tab_style(
        style=[style.fill(color="#fdecea"), style.text(color="#b3261e", weight="bold")],
        locations=loc.body(columns="delta", rows=pl.col("delta") < 0),
    )
    .tab_style(style=style.text(weight="bold"), locations=loc.column_labels())
    .tab_style(
        style=style.borders(sides="left", color="#999999", weight="2px"),
        locations=loc.body(columns="delta"),
    )
    .tab_style(style=style.text(align="left", size="1.4em"), locations=loc.title())
)
```
| Style | Arguments |
|---|---|
| `style.fill(color)` | background |
| `style.text(color, font, size, align, v_align, style, weight, stretch, decorate, transform, whitespace)` | text; `font` may be a `google_font()` |
| `style.borders(sides="all" or "top"/"bottom"/"left"/"right" or a list, color="#000000", style="solid", weight="1px")` | borders |
| `style.css(rule)` | any declaration(s), e.g. `style.css("max-width: 20ch; white-space: normal;")` |

Pass a list of styles to apply several. Locations: building-tables.md (`loc.*`). Several `locations` can be given as a list.

### Per-row values from columns
Style arguments accept a column: `style.fill(color=from_column("colour_col"))`, or a Polars expression evaluated per row:
```python
import polars as pl
from great_tables import GT, loc, style

df = pl.DataFrame({"task": ["build", "test", "deploy"], "status": ["ok", "fail", "ok"]})

table = GT(df, id="ci").tab_style(
    style=style.fill(color=pl.when(pl.col("status") == "ok").then(pl.lit("#e6f4ea")).otherwise(pl.lit("#fdecea"))),
    locations=loc.body(columns="status"),
)
```
Use `cols_hide()` on helper columns you only use for styling.

## `tab_style_body`: style by value, any backend
`tab_style_body(style, columns=None, rows=None, values=None, pattern=None, fn=None, targets="cell" | "row" | "column", extents="body")` [1.0]. `fn` gets each raw value (missing values arrive as `None` [1.2]):
```python
import polars as pl
from great_tables import GT, style

df = pl.DataFrame({"name": ["a", "b", "c"], "balance": [120.0, -35.5, None]})

table = (
    GT(df, id="balances")
    .fmt_currency(columns="balance")
    .sub_missing()
    .tab_style_body(
        style=style.text(color="#b3261e", weight="bold"),
        columns="balance",
        fn=lambda v: v is not None and v < 0,
        targets="row",
    )
)
```

## `data_color`: colour scales
```python
import polars as pl
from great_tables import GT

change = pl.DataFrame({"city": ["Oslo", "Lima", "Pune", "Kyiv"], "pct": [-0.12, 0.03, 0.27, -0.01]})

table = (
    GT(change, rowname_col="city", id="change")
    .fmt_percent(columns="pct", decimals=0)
    .data_color(columns="pct", palette=["#b2182b", "#f7f7f7", "#2166ac"], midpoint=0, na_color="#eeeeee")
)
```
- `palette`: list of colours, or a ColorBrewer/viridis name (`"Blues"`, `"RdBu"`, `"viridis"`, `"cividis"`, …). Interpolated in CIELAB [1.1].
- `domain=[lo, hi]` fixes the scale (shared across columns, stable across data refreshes); otherwise each column is scaled to its own min/max. `truncate=True` clamps values outside the domain to the end colours. `reverse=True` flips.
- `midpoint=0` centres a diverging palette [1.1]; `direction="row"` scales across columns within each row [1.1].
- `autocolor_text=True` (default) picks black or white text by contrast (`contrast_algo="apca"` default, or `"wcag"`).
- Text columns map to distinct colours per level (factor); ordered categoricals follow their order.
- Custom mapping: `fn=col_numeric(palette, domain)`, `col_bin(palette, bins=[…])`, `col_factor(palette, domain)` [1.1] (or any function from a list of values to a list of colours).

## Whole-table options
`tab_options(**kwargs)` has 160 options named `<part>_<property>`: `table_*`, `heading_*`, `column_labels_*`, `row_group_*`, `table_body_*`, `stub_*`, `data_row_*`, `summary_row_*`, `grand_summary_row_*`, `footnotes_*`, `source_notes_*`, `row_striping_*`, `container_*`. Most used:
```python
import polars as pl
from great_tables import GT

table = GT(pl.DataFrame({"a": [1, 2, 3]}), id="opts").tab_options(
    table_font_size="14px",
    table_width="100%",
    heading_align="left",
    heading_background_color="#0b3d91",
    column_labels_font_weight="bold",
    column_labels_background_color="#f2f4f7",
    table_body_hlines_color="#e5e7eb",
    data_row_padding="4px",
    table_border_top_style="none",
    row_striping_background_color="#fafafa",
)
```
- A dark `heading_background_color` switches the title text to white automatically (`table_font_color_light` sets that colour).
- `column_labels_hidden=True` hides the label row; `row_group_as_column=True` moves group labels into a column.

## Shortcuts (`opt_*`)
| Method | Effect |
|---|---|
| `opt_stylize(style=1..6, color="blue" or "cyan"/"pink"/"green"/"red"/"gray", add_row_striping=True)` | premade theme |
| `opt_row_striping(True)` | zebra rows |
| `opt_align_table_header("left")` | title/subtitle alignment |
| `opt_all_caps(locations=…)` | uppercase, smaller labels (column labels, stub, row groups) |
| `opt_table_outline(style, width, color)` | outer border |
| `opt_horizontal_padding(scale)`, `opt_vertical_padding(scale)` | density (0–3) |
| `opt_table_font(font=None, stack=None, weight=None, style=None, add=True)` | fonts |
| `opt_footnote_marks("numbers" or "letters"/"LETTERS"/"standard"/"extended" or a list)`, `opt_footnote_spec`, `opt_footnote_order` [1.0] | footnote marks |
| `cols_label_rotate(columns, dir="sideways-lr")` | vertical labels |

Later `opt_*`/`tab_options` calls override earlier ones for the same options; options a theme doesn't touch are kept.

## Fonts
- `opt_table_font(stack="system-ui")` uses a modern-font-stacks list; names: `system-ui`, `transitional`, `old-style`, `humanist`, `geometric-humanist`, `classical-humanist`, `neo-grotesque`, `monospace-slab-serif`, `monospace-code`, `industrial`, `rounded-sans`, `slab-serif`, `antique`, `didone`, `handwritten`. No downloads; safe for email and CSP.
- `opt_table_font(font=google_font("IBM Plex Sans"))` adds an `@import` of Google Fonts in the table's `<style>` (network, CSP, privacy implications; dropped by `inline_css`).
- `font=["Inter", "Arial", "sans-serif"]` prepends names to the current stack (`add=False` replaces it).
- For one part: `style.text(font=…)` in `tab_style`.

## Sources
- https://posit-dev.github.io/great-tables/reference/ (tab_style, style.*, tab_style_body, data_color, col_numeric, tab_options, opt_*)
- User Guide "Styling the Table Body", "Styling the Whole Table", "Colorizing with Data", "Table Theme Options", "Premade Themes" (repo tag `v1.2.0`)
- Local check with great_tables 1.2.0: per-row styles from columns and expressions, `tab_style_body(fn)`, `data_color(midpoint, fn=col_bin)`, Google font `@import`
