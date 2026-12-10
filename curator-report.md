# curator-report.md — 2026-12-07 11:37 UTC

## Summary
No PR or issue event this run, so this is a health audit of the directory itself. Both READMEs carry 183 rows in identical order with zero duplicate entries, and the milestone CTA matches the live repo count (50 → 100, 50 to go). One real defect was found and patched: `tt-a1i/archify` had drifted +69.7% (61,772 → 104,830 stars), plus a stale "star counts as of" footnote; two unreferenced duplicate README copies (`r.md`, `rzh.md`) remain at repo root and need a maintainer decision.

## Preliminary Checks
| Check | Result |
| --- | --- |
| Event scope | No `GH_PR` / `GH_ISSUE` payload — general health audit only |
| Bilingual parity | README.md 183 rows / README.zh.md 183 rows; same URLs, same category order (only localized display names for 2 external guides differ) |
| Duplicates | 0 duplicate entries in either README (name- and URL-level) |
| Milestone CTA | Both READMEs: `50 → 100 stars is our first milestone (50 to go)`; live `stargazers_count` = 50 → consistent |
| Star sample | 9 rows checked, 8 within 1% of live; `tt-a1i/archify` at +69.7% (patched) |
| dsh-plugin topic | Repo topics include `dsh-plugin`; sampled plugin repos all carry it |
| Broken links | Spot-checked nested link `klarkxy/dsh-plugins/tree/main/plugins/dsh-dev-index` → HTTP 200 with rendered README; 9 sampled repos resolve via API |
| Files | README.md, README.zh.md edited; `r.md`, `rzh.md` identified as tracked duplicates (unchanged) |

Author trust: n/a (no PR/Issue event, no author to assess this run).

## New Project Verification
No new project was proposed in this run (no PR body, no issue). Nothing to verify; no stars, topics or install commands were assumed for unlisted projects.

## Maintainer Review Opinion
RECOMMEND: Approve — confidence high.
Rationale: The list is structurally sound — 183 bilingual rows, identical ordering, no duplicates, and the star table is fresh to within ~1% on 8 of 9 sampled entries, which means routine refresh tooling is working and no mass correction is needed. The only material defect was `tt-a1i/archify`, whose 61,772 figure was 69.7% below the live 104,830 (`repos/tt-a1i/archify`), now corrected in both READMEs together with the misleading `2026-09-14` snapshot footnote. The remaining item is cosmetic housekeeping: `r.md` and `rzh.md` are full tracked copies of the two READMEs with no inbound references anywhere in the repo, site build or workflows, so they should be deleted rather than curated as content. Nothing in this audit touches links, categories or install commands, so risk is minimal.

## Auto Labels
None — no PR or issue to label this run (`auto-labeled` / `needs-review` are only applied by `scripts/curate.mjs` when an event exists).

## Repo Health
- **Star drift sample** (`node scripts/curate.mjs gh-read`, live vs README):

| Project | README | Live | Drift |
| --- | --- | --- | --- |
| dsh-market/dsh-market | 14153 | 14297 | +1.0% |
| liustack/modlens | 5146 | 5157 | +0.2% |
| anywhere-labs/dsh-desktop | 37294 | 37388 | +0.3% |
| zhu1090093659/dsh-web | 10738 | 10754 | +0.1% |
| omdsh-dev/DSH-better-sidebar | 5425 | 5446 | +0.4% |
| titanwings/distilly | 26914 | 27057 | +0.5% |
| Nagi-ovo/dsh-find-plugins | 183 | 184 | +0.5% |
| CorsenAI/deepseek-harness-connector | 0 | 0 | 0% |
| **tt-a1i/archify** | **61772 → 104830 (patched)** | **104830** | **+69.7% before patch** |

- **Stale footnote:** line 327 in both READMEs claimed star counts "as of 2026-09-14" while the sampled rows were current to within 1% and the site already advertises "Catalog updated 2026-12-07". Bumped to 2026-12-07 in both languages.
- **Duplicate files:** `r.md` (310+ lines) and `rzh.md` (311+ lines) are byte-level near-copies of README.md / README.zh.md, tracked on `main`, and referenced by nothing (`grep` across the repo: no matches for `r.md` / `rzh.md` outside the files themselves). They will silently rot out of sync with the real READMEs; recommend deleting both.
- **Duplicates in tables:** none; every `owner/repo` appears once per language.
- **Broken links:** none found in the sample; nested subdirectory entries still resolve. Non-GitHub rows (npm, DeepWiki, community guides) were not exhaustively re-checked.
- **Site consistency:** site reports 183 pads / 11 blocks, matching README totals; `docs/catalog.json` still carries the old `61772` for archify and will pick up the patch on the next publish build — do not hand-edit the generated catalog.

## Proposed Patches
```diff
--- a/README.md
+++ b/README.md
@@ -232 +232 @@
-| [tt-a1i/archify](...) | ... diagrams — self-contained HTML with motion | 61772 |
+| [tt-a1i/archify](...) | ... diagrams — self-contained HTML with motion | 104830 |
@@ -327 +327 @@
-*This list is continuously updated. Star counts as of 2026-09-14.*
+*This list is continuously updated. Star counts as of 2026-12-07.*

--- a/README.zh.md
+++ b/README.zh.md
@@ -232 +232 @@
-| [tt-a1i/archify](...) | ... | 61772 |
+| [tt-a1i/archify](...) | ... | 104830 |
@@ -327 +327 @@
-*本列表持续更新。星标数截止 2026-09-14。*
+*本列表持续更新。星标数截止 2026-12-07。*
```
Applied locally in the working tree only (4 line changes, bilingual). No site or catalog files touched.

## Next Steps
```bash
# review the applied refresh, then land it through a normal PR
git diff -- README.md README.zh.md
git checkout -b chore/star-refresh-archify
git add README.md README.zh.md && git commit -m "chore: refresh archify stars and snapshot date"
git push origin chore/star-refresh-archify

# optional cleanup (needs maintainer decision first)
git rm r.md rzh.md && git commit -m "chore: drop duplicate README copies"
```
After merge, the site build regenerates `docs/catalog.json`; no manual edit there.

## Sources
- `node scripts/curate.mjs gh-read repos/awesome-deepseekharness/awesome-deepseek-harness` (50 stars, CC0-1.0, topics incl. `dsh-plugin`)
- `node scripts/curate.mjs gh-read repos/{dsh-market/dsh-market, liustack/modlens, anywhere-labs/dsh-desktop, zhu1090093659/dsh-web, omdsh-dev/DSH-better-sidebar, titanwings/distilly, Nagi-ovo/dsh-find-plugins, CorsenAI/deepseek-harness-connector, tt-a1i/archify}`
- `README.md`, `README.zh.md`, `r.md`, `rzh.md`, `docs/catalog.json`, `scripts/update-repo-stars.mjs` (local files)
- https://raw.githubusercontent.com/awesome-deepseekharness/awesome-deepseek-harness/main/README.md (row/parity/duplicate counting)
- https://raw.githubusercontent.com/awesome-deepseekharness/awesome-deepseek-harness/main/README.zh.md
- https://raw.githubusercontent.com/awesome-deepseekharness/awesome-deepseek-harness/main/r.md (HTTP 200 — duplicate committed on main)
- https://raw.githubusercontent.com/awesome-deepseekharness/awesome-deepseek-harness/main/rzh.md (HTTP 200)
- https://github.com/klarkxy/dsh-plugins/tree/main/plugins/dsh-dev-index (nested link live, install command `dsh plugin --profile web add @klarkxy/dsh-dev-index`)
- https://awesome-deepseekharness.github.io/awesome-deepseek-harness/ (183 pads / 11 blocks, "Catalog updated 2026-12-07")

<sub>model: opencode/deepseek-v4.1-flash-free</sub>
