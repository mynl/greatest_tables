# Pending — greater_tables

Open items only; delete a section when it is done, not when it is decided.
Completed work is recorded in `CHANGELOG.md`, plans in `dev/done`. Last
reviewed 2026-10-22 at 8.1.0.

## [md-xref] A markdown string's `{#tbl-...}` label does not cross-reference in Quarto

A markdown string ending `Table: Caption {#tbl-md}` sets the table's `id="tbl-md"`, but
`@tbl-md` renders as `?@tbl-md`: Quarto's crossref takes a table's label from the cell option
(`#| label: tbl-md`), and a raw HTML or LaTeX table that only carries the id is not registered.
Found 2026-10-21 by a probe for 7.6.1, unchanged by it (it failed before too). The cell label
route works. Options: document the cell label as the way, or emit the markup Quarto registers.

## [gt-df] `GT.df`: the ingested DataFrame as a public property

`GT(markdown_string)` offers no public way to get the parsed frame back: `GT` keeps the input
(`_data`) and the IR (`doc`), and the frame `_ingest` returns is a local inside `build`.
Requested 2026-12-31; deferred to the next GT change, since it needs a version bump. The
workarounds until then are the private `engine.build._from_markdown(md, gt.spec)`, or
rebuilding from `gt.doc`, which returns formatted text and not values.

Proposal: rename `_ingest` to a public `ingest`, add a lazy `GT.df` cached property that
returns its frame for any input (DataFrame, Series, list of rows, markdown string), and have
`doc` build from the same call. About ten lines plus tests.

Open question: for markdown input every cell is a string, markers included, because
`_from_markdown` does no type inference. Recommendation: return the strings as parsed and leave
conversion to the caller; numeric coercion of "1,234" and "12.5%" is a guess. Also decide
whether `df` returns the frame itself or a copy when the input was a DataFrame.

## [rtd-slug] Read the Docs slug — **open, Steve to decide**

The 6.0 docs publish under the existing **`greater-tables-project`** slug, so
every URL in `pyproject.toml`, `README.md` and `docs/index.rst` points there.

The plan of 2026-07-31 was `greater-tables`, matching the name people
`pip install`. That did not happen, and **an RTD slug cannot be renamed** —
it is fixed from the project Name at creation and the Name field afterwards
is cosmetic. Getting `greater-tables` means creating a *new* RTD project with
that exact Name (the import form prefills the repo name, `greatest_tables`,
so it has to be overridden at that moment), then repointing five URLs:

- `pyproject.toml` — `Documentation` and `Changelog`
- `README.md` — the migration link, the Documentation section, the RTD badge
- `docs/index.rst` — the RTD badge

Because the first two are PyPI release metadata, that change needs a version
bump; PyPI will not accept a re-upload of an existing version. 6.0.0 and
7.0.0 both shipped under the old slug.

## [artwork] Optional: an example figure for the docs landing page

The GT2 logo and favicon set in `docs/_static/` are final (confirmed
2026-08-05) and wired up via `html_logo` / `html_favicon`. What is still
missing is a `docs/img/` example figure — the 5.x docs led with one — now
that the demo tables are settled. The gallery (`guide/gallery.qmd`) and the
walker demos `tests/make_goldens.py` writes to `dev/out/` are the obvious
sources. Nice to have, not a release blocker.

## [ci] GitHub Actions

Nothing runs on push yet, and the docs no longer claim otherwise (6.0.0b1
reworded two "in CI" claims to "the test suite"). Minimum useful workflow:
`uv sync`, `pytest` (about 980 tests) on 3.12/3.13/3.14, `npm run build` +
a walker transcript check, and the `schema/ir-v1.json` diff guard. The 3.12
floor in `pyproject.toml` is **declared but untested** — a matrix build is
what would actually verify it. Unblocked: the repo is public. The suite now
compiles TeX (tectonic) and reads PDFs (pdfplumber), so CI needs tectonic
or must skip those tests, as they already do when it is missing.

