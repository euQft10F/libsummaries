# Images, LaTeX, Office formats, testing, typing

Read when: saving a table as PNG/PDF/SVG/Word/Excel, producing LaTeX, writing tests for table output, setting up CI, or fixing type-checker errors.

## Install
```bash
pip install "great_tables==1.2.*" polars            # or pandas / pyarrow
pip install "great_tables[extra]"                   # css-inline (inline_css=True); also selenium/Pillow for deprecated save()
pip install "great_tables[gridwell]"                # SVG, DOCX, XLSX, PPTX, RTF, Typst via gtsave()
```
Base dependencies: `Babel`, `multimark` (Markdown), `nokap` (headless Chrome for images), `importlib-metadata`, `importlib-resources`, `typing_extensions`. No pandas or Polars requirement; `htmltools` and `faicons` were dropped in 1.2.

## `gtsave()`: images and PDF (headless Chrome)
```python
import polars as pl
from great_tables import GT

table = (
    GT(pl.DataFrame({"item": ["A", "B"], "qty": [3, 12]}), id="stock")
    .tab_header(title="Stock")
    .fmt_integer(columns="qty")
)
table.gtsave("stock.png")                         # zoom=2.0 (retina), expand=5 px padding
table.gtsave("stock.pdf")                         # vector
table.gtsave("stock@4x.png", zoom=4.0, expand=(10, 20, 10, 20), vwidth=1200)
```
- Signature: `gtsave(file, selector="table", expand=5, zoom=2.0, delay=0.2, vwidth=992, vheight=744)`. Format comes from the extension: `.png` (default if none), `.jpg`/`.jpeg`, `.webp`, `.pdf`; `zoom` doesn't apply to PDF.
- Needs Chrome/Chromium/chrome-headless-shell. `nokap` looks at `CHROME_PATH` first, then known install names on `PATH`. In CI or Docker, install Chromium and set `CHROME_PATH`; extra flags via `NOKAP_CHROME_ARGS`.
- Increase `delay` when Google fonts or images load slowly.
- `GT.save()` (Selenium + Pillow) is deprecated: `FutureWarning`, removal planned mid-2027. Replace `save(file, scale=…)` with `gtsave(file, zoom=…)`.

## `gtsave()` with gridwell: SVG and Office formats [1.2]
`.svg`, `.docx`, `.xlsx`, `.pptx`, `.rtf`, `.typ` are written by `gridwell` (no browser), keeping formatting and styles as far as each format allows. Excel cells keep the underlying number/date/boolean behind the formatted text. SVG is experimental. Without the extra: `ImportError` telling you to `pip install "great_tables[gridwell]"`. `as_gridwell()` returns gridwell's intermediate JSON (experimental).

## LaTeX
```python
import polars as pl
from great_tables import GT

latex = (
    GT(pl.DataFrame({"x": [1.5, 2.25]}))
    .tab_header(title="Results")
    .fmt_number(columns="x", decimals=2)
    .as_latex(use_longtable=False, tbl_pos="!t")
)
```
- Experimental: not every style is translated (see the "Limitations" section of `as_latex()`); check the PDF.
- Preamble: `\usepackage{booktabs}` always; `longtable` with `use_longtable=True`; `hyperref` for `fmt_url`/`fmt_email`; `anyfontsize` for exact font sizes; `float` for `tbl_pos="!H"`.
- Interactive tables can't be rendered to LaTeX.

## Testing rendered HTML
- Always fix the id in tests; otherwise snapshots differ on every run.
- Assert on structure and visible text (values, escaping, `aria-*`, `headers`), not on the whole CSS block, unless you snapshot deliberately (and accept snapshot churn on every upgrade).
- Parse with the standard library (`html.parser`) or `lxml`/BeautifulSoup if the project already has them.
```python
# test_tables.py
from html.parser import HTMLParser

import polars as pl
from great_tables import GT


def orders_table(df: pl.DataFrame) -> GT:
    return (
        GT(df, rowname_col="customer", id="orders")
        .tab_header(title="Orders")
        .fmt_currency(columns="amount")
        .sub_missing(missing_text="–")
    )


class BodyCells(HTMLParser):
    """Collect the text of body cells (stub and data), in document order."""

    def __init__(self) -> None:
        super().__init__()
        self.cells: list[str] = []
        self._in_cell = False

    def handle_starttag(self, tag: str, attrs: list[tuple[str, str | None]]) -> None:
        classes = (dict(attrs).get("class") or "").split()
        if tag in ("td", "th") and "gt_row" in classes:
            self._in_cell = True
            self.cells.append("")

    def handle_endtag(self, tag: str) -> None:
        if tag in ("td", "th"):
            self._in_cell = False

    def handle_data(self, data: str) -> None:
        if self._in_cell:
            self.cells[-1] += data


def body_cells(html: str) -> list[str]:
    parser = BodyCells()
    parser.feed(html)
    return parser.cells


def test_formats_and_missing_values() -> None:
    df = pl.DataFrame({"customer": ["Ada", "Grace"], "amount": [1234.5, None]})
    assert body_cells(orders_table(df).as_raw_html()) == ["Ada", "$1,234.50", "Grace", "–"]


def test_untrusted_text_is_escaped() -> None:
    df = pl.DataFrame({"customer": ["<script>alert(1)</script>"], "amount": [1.0]})
    html = orders_table(df).as_raw_html()
    assert "<script>alert(1)</script>" not in html
    assert "&lt;script&gt;" in html


def test_output_is_deterministic_and_accessible() -> None:
    df = pl.DataFrame({"customer": ["Ada"], "amount": [1.0]})
    table = orders_table(df)
    html = table.as_raw_html()
    assert html == table.as_raw_html()
    assert 'aria-labelledby="orders-title"' in html
    assert 'headers="orders-stub-1 orders-amount"' in html
```
- Snapshot testing (`syrupy`, pytest-regressions) works once ids are fixed; GT's own test suite uses `syrupy`.
- Image tests: `gtsave()` output depends on fonts and Chrome version; compare dimensions or skip pixel diffs.

## Typing
- The package ships `py.typed`. Methods are typed to return the same type (`GTSelf`), so chains on `GTI` stay `GTI`.
- `columns=` is typed `SelectExpr` (str, list, selectors, …), `rows=` `RowSelectExpr`. Polars expressions in `style.*` arguments are typed `ColumnExpr`.
- A helper that takes and returns a table: annotate `(gt: GT) -> GT` and apply with `.pipe(fn)`.

## Verify
```bash
python -m pytest -q                 # or the project's test command
python -c "import great_tables; print(great_tables.__version__)"
```

## Sources
- User Guide "Exporting and Saving Tables" (repo tag `v1.2.0`, `user_guide/21-exporting-and-saving.qmd`)
- https://posit-dev.github.io/great-tables/reference/GT.gtsave.html, …/GT.as_latex.html, …/GT.save.html
- `great_tables-1.2.0.dist-info/METADATA` (dependencies and extras); `nokap/_browser.py` (Chrome discovery)
- Local check: PNG and PDF via `gtsave()` with Chromium, gridwell 0.1.0 SVG/XLSX, the tests above under pytest
