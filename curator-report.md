# curator-report.md — 2026-12-19 07:56 UTC

## Summary
Health audit of the main branch: the bilingual tables are structurally clean (173 rows each, perfectly mirrored, no duplicate entries, no malformed star cells) and the milestone CTA matches the live API exactly. The one actionable finding is a stale per-row star table — sampled rows drift up to +6500% (e.g. `beacon-ai-labs/dsh-explore` 1 → 66, `omdsh-dev/dsh-genui` 450 → 1170), while the footer still claims "as of 2026-12-10". No PR or Issue event in this run.

## Preliminary Checks
| Check | Result | Evidence |
| --- | --- | --- |
| Event | No PR, no Issue (`GH_PR`/`GH_ISSUE` empty) | run context |
| README.md rows | 173 rows across 9 plugin/app sections + 3 infra/learning sections | parsed from `README.md` |
| README.zh.md rows | 173 rows, same section order and counts | parsed from `README.zh.md` |
| Bilingual parity | 0 entries present in only one language | set-diff of `owner/repo` keys |
| Duplicates | 0 duplicates in EN, 0 in ZH | key frequency scan |
| Star cell format | 0 malformed cells (`—` used only for non-GitHub/npm rows) | regex scan of table rows |
| Milestone CTA | "58 → 100 stars … (42 to go)" EN and "58 → 100 颗星…（还差 42）" ZH both match live 58 / goal 100 / remaining 42 | `gh-read repos/awesome-deepseekharness/awesome-deepseek-harness` → `stargazers_count: 58` |
| Local milestone diff | none (workflow refresh already consistent) | `scripts/update-repo-stars.mjs` logic + README lines 26 / 26 |

Author trust: n/a — no PR or Issue author in this run (health audit only, no external submission reviewed).

## New Project Verification
No new project proposal in this run — `GH_PR` and `GH_ISSUE` are both empty, so there is nothing to verify against `dsh-plugin` topics, install commands, or search hits. Spot-checked listed rows were confirmed live via the GitHub API (`full_name` returned, topics present, license present), but that is link/star health, not admission review.

## Maintainer Review Opinion
RECOMMEND: Approve — confidence high.
Rationale: The list itself is in good shape — 173 rows per language, exact bilingual mirroring, zero duplicates, valid star cells, and a milestone CTA that matches the live API (58 stars, 42 to go) with no pending local diff, so nothing here blocks anything. The only defect is data freshness: the per-row star column predates the current API values, and because `scripts/update-repo-stars.mjs` only rewrites the milestone sentence, per-row numbers depend on a manual refresh pass. Sampled drift is small for the long-standing entries (≤7%) but large for recently added ones (`dsh-explore` 1 → 66, `dsh-genui` 450 → 1170, `dsh-egm` 6 → 15, `dsh-bots` 92 → 104), which makes the "as of 2026-12-10" footer claim misleading. Recommend a full star refresh plus footer date bump; no content, taxonomy or policy change is warranted. Author trust line: n/a for this run, so no risk-adjusted scrutiny applied.

## Auto Labels
none — no PR or Issue event; `scripts/curate.mjs` has nothing to label in this run.

## Repo Health
| Project | README ⭐ | Live ⭐ | Drift |
| --- | --- | --- | --- |
| tt-a1i/archify | 104830 | 112214 | +7.0% |
| anywhere-labs/dsh-desktop | 37294 | 37951 | +1.8% |
| dsh-market/dsh-market | 14153 | 15060 | +6.4% |
| omdsh-dev/DSH-better-sidebar | 5425 | 5524 | +1.8% |
| liustack/modlens | 5146 | 5200 | +1.0% |
| omagents/omagents | 329 | 330 | +0.3% |
| kadaliao/dsh-bots | 92 | 104 | +13.0% |
| dryw/dsh-egm | 6 | 15 | +150% |
| omdsh-dev/dsh-genui | 450 | 1170 | +160% |
| beacon-ai-labs/dsh-explore | 1 | 66 | +6500% |
| lo2589/knowledge_database | 0 | 1 | new star |

- Duplicates: none in either README.
- Table integrity: 173/173 rows, mirrored section-by-section (Marketplaces 5, Vision 5, Web 5, Memory 17, Web UI 24, TUI 10, Tools 76, Skills 18, Apps 13).
- Star freshness: 6 of 11 sampled rows are within 7% (healthy), but 4 recent additions are 2×–66× off, so the whole column needs a refresh pass; footer "Star counts as of 2026-12-10" (EN line 332 / ZH line 332) is out of date.
- Broken links: none found. `deepseekagent.io/guides/deepseek-harness`, `dseek.app/cli`, `dshlearn.com`, `deepseekdsh.com` all returned live content. `npmjs.com` blocks automated fetches, so `create-dsh-plugin` and `@deepseek-ai/dsh` were verified through the npm registry instead (200; latest `0.2.3` and `0.3.0-rc.4`).
- Zero-star rows (40) are expected per CONTRIBUTING ("Star 0 is fine at submission") — not a defect.
- Repo-level signals: 58 stars, 72 forks, 0 open issues, CC0-1.0 license, `dsh-plugin` topic present on the list itself.

## Proposed Patches
No files edited in this run (partial per-row edits would leave a half-refreshed table behind a date footer that claims full freshness). Recommended full-refresh values for the rows verified above — apply to `README.md` and the matching `README.zh.md` row:

```diff
-| [omdsh-dev/dsh-genui](https://github.com/omdsh-dev/dsh-genui) | GenUI: ... | 450 |
+| [omdsh-dev/dsh-genui](https://github.com/omdsh-dev/dsh-genui) | GenUI: ... | 1170 |
-| [beacon-ai-labs/dsh-explore](https://github.com/beacon-ai-labs/dsh-explore) | Find interactive projects ... | 1 |
+| [beacon-ai-labs/dsh-explore](https://github.com/beacon-ai-labs/dsh-explore) | Find interactive projects ... | 66 |
-| [dryw/dsh-egm](https://github.com/dryw/dsh-egm) | Elephant-Goldfish Model ... | 6 |
+| [dryw/dsh-egm](https://github.com/dryw/dsh-egm) | Elephant-Goldfish Model ... | 15 |
-| [kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots) | Grok-style bot teams ... | 92 |
+| [kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots) | Grok-style bot teams ... | 104 |
-| [lo2589/knowledge_database](https://github.com/lo2589/knowledge_database) | Click a sentence ... | 0 |
+| [lo2589/knowledge_database](https://github.com/lo2589/knowledge_database) | Click a sentence ... | 1 |
```

Footer bump in both languages once the full sweep lands: `Star counts as of 2026-12-10` → current date, and `星标数截止 2026-12-10` likewise.

## Next Steps
1. Run the maintainer star-refresh pass over all rows (the automated `scripts/update-repo-stars.mjs` only updates the milestone CTA, so per-row numbers need the manual/batch sweep), then bump the "Star counts as of" date in `README.md` and `README.zh.md` in the same PR.
2. No PR/Issue commands to run — nothing to comment on or label this run.
3. Optional: add a small script that rewrites the per-row ⭐ column from the API so this drift stops accumulating between manual sweeps.

## Sources
- `node scripts/curate.mjs gh-read repos/awesome-deepseekharness/awesome-deepseek-harness` → `stargazers_count: 58`, 0 open issues, CC0-1.0
- `node scripts/curate.mjs gh-read` for: `dsh-market/dsh-market`, `liustack/modlens`, `tt-a1i/archify`, `omdsh-dev/DSH-better-sidebar`, `anywhere-labs/dsh-desktop`, `omagents/omagents`, `dryw/dsh-egm`, `kadaliao/dsh-bots`, `omdsh-dev/dsh-genui`, `beacon-ai-labs/dsh-explore`, `lo2589/knowledge_database`
- `https://raw.githubusercontent.com/awesome-deepseekharness/awesome-deepseek-harness/main/README.md` and `README.zh.md` (row/section parsing)
- Local files: `README.md`, `README.zh.md`, `CONTRIBUTING.md`, `scripts/update-repo-stars.mjs`, `.github/curator-policy.yml`
- `https://deepseekagent.io/guides/deepseek-harness` (live)
- `https://dseek.app/cli` (live)
- `https://dshlearn.com` (live)
- `https://deepseekdsh.com/` (live)
- `https://registry.npmjs.org/create-dsh-plugin` (200, latest 0.2.3)
- `https://registry.npmjs.org/@deepseek-ai%2Fdsh` (200, latest 0.3.0-rc.4)

<sub>model: opencode/deepseek-v4.1-flash-free</sub>
