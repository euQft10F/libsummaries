# Upgrading to 1.2 and behaviour changes since 0.x

Read when: a project is on `great_tables` < 1.2, output changed after an upgrade, or code here doesn't match the installed version.

## Rules
- Check the installed version first (`pip show great_tables` or the lock file). Features tagged `[x.y]` in this guide need at least that version.
- Re-render and eyeball tables after any upgrade: several releases changed default output (escaping, colours, footer order, interactive engine) without API changes.
- Snapshot tests of full HTML will churn on every release; regenerate them deliberately and review the diff.
- Don't install from `main`: it is far ahead of 1.2.0 (hundreds of commits, including fixes listed in open-questions.md) and its docs describe unreleased features (for example a dark-mode guide).

## Release timeline
| Version | Date | Headline |
|---|---|---|
| 0.22.0 | 2026-06-11 | `gtsave()` via `nokap`; `GT.save()` deprecated |
| 0.24.0 | 2026-08-24 | last 0.x |
| 1.0.0 | 2026-09-25 | HTML escaping; new formatters; `tab_style_body` |
| 1.1.0 | 2026-10-15 | accessibility markup; `data_color` rework; hierarchical stub |
| 1.2.0 | 2026-11-20 | `GTI` and new interactive engine; gridwell formats; web helpers; htmltools dropped |

## 1.0.0: breaking for HTML output
- **Escaping.** Unformatted body cells, plain-string labels, titles, subtitles, footnotes, source notes, group and summary labels are now HTML-escaped. Code that relied on raw HTML strings in data or labels now shows the tags as text. Fix: wrap labels in `html("…")`/`md("…")`; for cells, use `fmt_passthrough(columns, escape=False)` or `fmt(lambda v: html(v).to_html(), columns)`, **only** for trusted content.
- `tab_spanner()` with no matching columns is a no-op (was an error).
- Added: `fmt_url`, `fmt_email`, `fmt_index`, `fmt_chem`, `fmt_fraction`, `tab_style_body`, `opt_footnote_spec`/`opt_footnote_order`, `data.load_dataset()`.
- Locale names accepted in any case; option-name matching by prefix.

## 1.1.0: output changes
- Header cells get ids, body cells `headers=""`, stub cells `scope="row"`/`"rowgroup"`, the table `aria-labelledby` its title. With `GT(id=…)`, ids are prefixed by it. CSS or JS that selected `#title`, `#subtitle` or `#<column>` breaks when an id is set: select by class (`.gt_title`) or by the new prefixed id.
- `data_color()`: palettes interpolate in CIELAB (colours shift slightly), new `midpoint=`, `fn=`, `direction="row"`, `contrast_algo="apca"` default (text colour on fills may flip), alpha applied to gradients, scaling fixes. Expect colour snapshot diffs.
- Stub and row-group columns are excluded from `columns=` selections; target them with `loc.stub()`. New `stub(n)` selectors.
- Hierarchical stub (`rowname_col=[...]`), `cols_align_decimal()`, `min_sep_threshold=` and locale minimum grouping (e.g. `es` doesn't group 4-digit numbers).
- Accessible images/nanoplots/flags/icons (`alt=`).
- Many formatter fixes: negative rounding away from zero, NaN/inf handling, values rounding to zero shown unsigned, week-based `year_week`.
- Deprecated: datasets `islands`, `airquality`; `output_gt(placeholder=)` in `great_tables.shiny`.

## 1.2.0: interactive, exports, dependencies
- `opt_interactive()` renders with the new GTI engine (`<gt-table>` element + bundled runtime). Arguments are unchanged, but the HTML, look and pager differ from 1.1; the runtime (~260 KB) is inlined per table unless `as_raw_html(runtime="none")` with `great_tables.web.runtime_tags()`.
- New `GTI` class (`from great_tables import GTI`), `great_tables.web` (`runtime_tags`, `write_runtime`), adapters `great_tables.marimo`/`.streamlit`/`.panel`/`.solara`, Shiny `update_gti()`.
- `inline_css=True` on an interactive table warns and is ignored; `write_raw_html(runtime=)` added; `GT.__ft__` for FastHTML.
- `gtsave()` writes `.svg`, `.docx`, `.xlsx`, `.pptx`, `.rtf`, `.typ` with `great_tables[gridwell]`; `as_gridwell()` (experimental).
- **`htmltools` and `faicons` are no longer dependencies** (internal HTML helpers and bundled icon data replace them). Code that imported either only because GT pulled it in must depend on it explicitly (Shiny still depends on `htmltools`).
- Default CSS element rules (`table`, `thead`, `tr`, `p`, …) are scoped to the table id; previously some could affect the page.
- Footer: footnotes now come before source notes. No footnote marks for a missing title, subtitle or spanner.
- PyArrow tables no longer warn as experimental; many PyArrow/pandas dtype fixes.

## Deprecated APIs and replacements
| Deprecated | Replacement | Status in 1.2.0 |
|---|---|---|
| `GT.save(file, scale=…, web_driver=…)` | `GT.gtsave(file, zoom=…)` | `FutureWarning`; removal planned mid-2027 |
| `data.islands`, `data.airquality` | other bundled datasets | deprecated |
| `output_gt(placeholder=…)` (Shiny) | omit it | deprecated |
| raw HTML strings in cells/labels | `html()`, `md()`, `fmt_passthrough(escape=False)` | escaped since 1.0 |

## Upgrade checklist
1. `pip install -U "great_tables==1.2.*"`; add `css-inline` if you use `inline_css=True`, `gridwell` for Office/SVG exports.
2. Search for `.save(` and replace with `.gtsave(`.
3. Search for HTML in data, `cols_label`, `tab_header`, `tab_source_note`, `tab_footnote` strings; wrap trusted markup in `html()`/`md()`.
4. Search for CSS/JS selecting GT element ids; switch to classes.
5. Pages with several `opt_interactive()` tables: move to `runtime_tags()` + `runtime="none"`.
6. Re-render, review, regenerate snapshots.

## Sources
- Release PR titles: `git log --first-parent v0.24.0..v1.0.0`, `v1.0.0..v1.1.0`, `v1.1.0..v1.2.0` in https://github.com/posit-dev/great-tables
- Tag dates from the repository; `great_tables/_export.py` (deprecation message) and `pyproject.toml` at each tag
- https://pypi.org/project/great-tables/#history
