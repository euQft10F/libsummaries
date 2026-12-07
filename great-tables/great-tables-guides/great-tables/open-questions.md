# Open questions

Not linked from the index. Items where sources disagree, behaviour looks unintended, features are experimental, behaviour was not verified locally, or the project owner should decide.

## Behaviour in 1.2.0 that looks unintended (fixed or changing on `main`, unreleased)
- **`fmt_url()`/`fmt_email()` don't escape.** A value containing `"` breaks out of `href` (attribute injection) and `javascript:` URLs are linked. PR #1257 (merged 2026-12-05) escapes them; until a release ships it, validate URLs before formatting (formatting-values.md).
- **Numeric formatters on string columns raise `TypeError`** (`'<' not supported between 'str' and 'int'`). PR #1255 ("skip incompatible values") changes this after 1.2.0.
- **Missing values print `None`/`NaN` in formatted columns** unless `sub_missing()` is called. R gt behaves similarly (prints `NA`); this guide treats `sub_missing()` as mandatory.
- **`text_transform()` and `text_case_*()` receive escaped text** for unformatted cells (e.g. `&lt;b&gt;`), so `str.upper` produces `&LT;B&GT;`, which browsers don't decode. Format the column first (e.g. `fmt_passthrough()`), or transform the data before `GT()`.
- **`summary_rows(columns=…)`** is in the signature but raises `NotImplementedError`.

## Sources disagree
- **"Same object is returned".** Many docstrings say methods return "the same object that the method is called on"; in practice each call returns a new `GT` and leaves the original unchanged (checked locally). This guide follows the observed behaviour: always use the return value.
- **Dark mode.** The docs on `main` have a "Dark Mode and Web Pages" chapter; 1.2.0 has no such feature or chapter. html-output.md gives a CSS workaround.
- **Timezone-aware datetimes.** A Polars `datetime` with a fixed `+05:00` offset printed in UTC through `fmt_datetime()`. Whether that is Polars normalising or GT's choice was not traced; convert to the display zone before `GT()`.

## Experimental or new
- `GTI` and the `<gt-table>` engine are new in 1.2.0 (both for `GTI` and `opt_interactive()`); expect UI and spec changes in 1.3+. Query-language details (regex subset, `top`/`bottom`) are from docstrings, partly verified.
- `as_latex()` is labelled experimental; `as_gridwell()` and gridwell SVG output are experimental.
- App adapters (`great_tables.marimo`, `.streamlit`, `.panel`, `.solara`, Shiny `update_gti`) were read from docs and source only.

## Verified locally (great_tables 1.2.0, Python 3.13, Polars 2.2.0, pandas 3.1.2, PyArrow 26.0.1)
- Every `python` block in this guide runs; the pytest example passes (3 tests).
- Random id per render without `id=`; prefixed header ids with it; reproducible output with a fixed id.
- Escaping: unformatted cells, plain labels, titles, source notes, footnotes, `sub_*` replacement text are escaped; `fmt()`, `fmt_passthrough(escape=False)`, `fmt_markdown()`, `md()`, `html()` are not.
- `make_page=True` head contents; `inline_css=True` needs `css-inline` and drops Google Font `@import`; `all_important=True`; static output has no `<script>`; CSS rules all scoped to `#id`.
- Jinja2 autoescape renders a `GT` via `__html__` and escapes cell text; the Flask example returns the table through Flask's test client.
- Interactive: runtime ~260 KB per table; `runtime="none"` drops it; two `GTI` tables with `runtime_tags(url=…)` and `write_runtime()` render in Chromium with no console errors; `inline_css` warning; `GTI.gtsave()` raises `TypeError`; `i_view` filter on a column without a filter raises `ValueError`.
- `gtsave()` PNG and PDF with Chromium on `PATH`; gridwell 0.1.0 SVG and XLSX.
- The dark-mode `opt_css` media query applies under `prefers-color-scheme: dark`.

## Not verified
- Email rendering in real clients (Gmail, Outlook) of `inline_css=True` output.
- Content Security Policy behaviour in a browser with a strict policy and `nonce=`.
- Django and FastHTML examples (read from docs and `web.py` only).
- Jupyter widget (`i_as_widget()`), Shiny, Streamlit, marimo, Panel and Solara integrations.
- `i_scale()` with LazyFrame, DuckDB and Ibis sources.
- `.docx`/`.pptx`/`.rtf`/`.typ` output content; JPEG/WebP via `gtsave()`.
- LaTeX output compiled to PDF.

## Decisions for the project owner
- **Trusted HTML policy.** Decide which columns may contain HTML/Markdown; ban `fmt_passthrough(escape=False)`, `fmt_markdown()` and `md()` on user-supplied data in review.
- **Interactive runtime delivery.** Inline (simple, ~260 KB per page) vs `write_runtime()` + `runtime_tags(url=…)` (cacheable, CSP-friendly, needs a deploy step re-run on every upgrade).
- **Fonts.** System stacks (no network, email-safe) vs Google Fonts (`@import`, CSP and privacy implications).
- **Snapshot tests.** Full-HTML snapshots churn on every release; prefer structural assertions unless the team accepts the churn.
- **Upgrade cadence.** Releases are monthly and change output; pin `great_tables==1.2.*` and upgrade deliberately.
