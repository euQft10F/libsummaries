# Great Tables 1.2 guide (Python, HTML output)

Read this file, then **only** the file(s) your task needs. Versions checked 2026-12-07.

## Target versions
| Package | Version |
|---|---|
| `great_tables` | 1.2.0 (PyPI, 2026-11-20; Python >= 3.10, tested to 3.14) |
| `polars` / `pandas` / `pyarrow` | 2.2.0 / 3.1.2 / 26.0.1 (none is a dependency: install the one you use) |
| `css-inline` | 0.20.x (`great_tables[extra]`; only for `inline_css=True`) |
| `nokap` | dependency of `great_tables`; drives Chrome for `gtsave()` images and PDF |
| `gridwell` | 0.1.0 (`great_tables[gridwell]`; only for SVG/DOCX/XLSX/PPTX/RTF/Typst) |

Check the project's lock file first. If it pins an older `great_tables`, follow it and say so; APIs here carry a `[x.y]` tag with the version that added or changed them. 1.0 changed HTML escaping and 1.2 changed `opt_interactive()` (upgrading.md). Do not upgrade unasked.

## Always
1. Build with method chains on `GT(df)`: every method returns a **new** `GT`; the original is unchanged. Reassign or chain, never call for side effects.
2. Pass a Polars, pandas or PyArrow table. Lists, dicts and Polars `LazyFrame`s raise `NotImplementedError` (collect first). The pandas index is not shown: `reset_index()` if it matters.
3. Put the column that names each row in the stub (`rowname_col=`), groups in `groupname_col=`. It makes `<th scope="row">` headers and enables summary rows.
4. Format every displayed numeric/date column with a `fmt_*()` method, and call `sub_missing()`. Unformatted cells print Python's `str()`, and missing values print `None`/`NaN`, formatted or not.
5. Give every table an explicit id (`GT(df, id="sales-q1")`) when its HTML goes into a page, email, file or test. Without one the id is random **on every render**, and header ids (`title`, column names) are unprefixed and collide between tables.
6. Get HTML with `gt.as_raw_html()` (fragment) or `gt.write_raw_html(path, make_page=True)` (file). Never use `str(gt)`: it is the debug repr.
7. Unformatted body cells and plain-string labels are HTML-escaped [1.0]. Anything passed through `fmt()`, `fmt_passthrough(escape=False)`, `fmt_markdown()` or `html()` is **trusted**: never route user data there unescaped.
8. Style with `tab_style()`/`tab_options()`/`opt_*()`; reach for `opt_css()` only for what those can't do, and scope its selectors with the table id.
9. Email: `as_raw_html(inline_css=True)` (needs `css-inline`) and no interactivity.
10. Several interactive tables on one page: the runtime once (`great_tables.web.runtime_tags()`), each table as `as_raw_html(runtime="none")`.
11. Prefer Polars expressions (`pl.col("x") > 0`) and `polars.selectors` for `rows=`/`columns=`; with pandas use callables (`rows=lambda d: d["x"] > 0`).
12. Before finishing, render the table (`as_raw_html()`) in a test or script, and look at it in a browser or with `gtsave()` when the look matters.

## Task -> file
| Task | Read |
|---|---|
| Creating a table: data input, header, stub, row groups, spanners, column labels, footnotes, source notes, summary rows, column/row selection | [building-tables.md](building-tables.md) |
| Number/date/currency/percent formatting, locales, missing values, `sub_*`, text transforms, Markdown/HTML in cells, escaping, images, icons, flags, nanoplots | [formatting-values.md](formatting-values.md) |
| `tab_style`, `loc`/`style`, conditional styles, `data_color`, `tab_options`, `opt_*` themes, fonts, custom CSS | [styling.md](styling.md) |
| HTML strings and files, embedding in Flask/Django/FastHTML/Jinja, email, several tables per page, CSS scoping and overrides, CSP, accessibility, notebooks, Quarto | [html-output.md](html-output.md) |
| Sorting/search/paging in the browser: `opt_interactive()`, `GTI`, the JS runtime, Shiny/Streamlit/marimo/Panel/Solara | [interactive-tables.md](interactive-tables.md) |
| PNG/PDF images, LaTeX, Word/Excel/SVG via gridwell, testing rendered HTML, type checking | [exporting-and-testing.md](exporting-and-testing.md) |
| Upgrading from 0.x/1.0/1.1, deprecated APIs | [upgrading.md](upgrading.md) |
