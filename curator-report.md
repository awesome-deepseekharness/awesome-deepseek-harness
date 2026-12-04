# curator-report.md — 2026-12-04 13:41 UTC

## Summary
No PR or Issue event was supplied (`GH_PR` / `GH_ISSUE` unset), so this run is a general health audit only; no new project was proposed for admission. The bilingual tables are structurally consistent (176 GitHub repo rows each, identical positions, no duplicate `owner/repo`), and the first-milestone CTA is accurate against the live API. A 7-row star-drift sample found two entries with >20% drift (`tt-a1i/archify`, `PerryLink/dsh-auto-review`) and one at ~16% (`volcengine/OpenViking`), consistent with the README footer noting counts are as of 2026-09-14.

## Preliminary Checks

| Check | Result | Evidence |
| --- | --- | --- |
| Event type | No PR / no Issue — health audit only | `GH_PR=` / `GH_ISSUE=`; preChecks: "No PR/Issue event" |
| Title convention | N/A (no PR) | — |
| Bilingual tables | PASS — 176 GitHub repo rows in each README, same line positions (57–290) | `grep` on README.md / README.zh.md |
| Duplicates | PASS — no duplicate `owner/repo` among table rows in either README | `grep` on both READMEs |
| Star live-vs-PR | N/A (no PR); CTA checked separately below | — |
| CTA milestone | PASS — live 47; CTA 47 → 100, 53 to go; goal preserved, remaining = max(100−47,0) = 53 | `gh-read repos/awesome-deepseekharness/awesome-deepseek-harness`; README.md / README.zh.md line 26 |
| dsh-plugin topic | N/A for admission; spot-checked rows all carry `dsh-plugin` in live topics | `gh-read` samples |
| Files | N/A (no PR diff) | — |

Author trust: N/A — no PR/Issue author in this event; no trust-based scrutiny required.

## New Project Verification
No new project proposal was submitted in this event, so there is no admission candidate to verify. As a link-liveness spot-check (not an admission), `tt-a1i/archify` was verified: repo exists (live `stargazers_count` 103,241), `dsh-plugin` topic present, license Apache-2.0 (MIT also present), README documents the DSH install `dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0`, and the GitHub page renders live. This is reported only as health evidence; the table still lists 61,772 stars for this row.

## Maintainer Review Opinion

RECOMMEND: Needs discussion — confidence medium.

Rationale: With no PR/Issue event there is nothing to approve or request changes on; the recommendation flags the audit outcome for maintainer awareness. The list is structurally healthy — bilingual parity, no duplicates, and an accurate, auto-refreshed milestone CTA (47/100, 53 to go, verified against the live API) — but the sampled star counts show two rows well beyond the 20% drift threshold (`tt-a1i/archify` 61,772 → 103,241, ~67%; `PerryLink/dsh-auto-review` 169 → 256, ~52%) and one near it (`volcengine/OpenViking` 37,172 → 43,208, ~16%). The refresh script only updates the milestone, not per-row stars, so these rows are stale by design (README footer: counts as of 2026-09-14); a manual star refresh is suggested, not blocking. Confidence is medium because findings are based on a 7-row sample, not a full-table sweep. Author trust: N/A (no author in this event).

## Auto Labels
No labels computed — no PR/Issue event to triage. For a future PR event, the runner applies `auto-labeled` + `needs-review` (plus `plugin`/`curator`/`ai-draft`/etc. per the smart rules in curator.md).

## Repo Health
- **CTA milestone:** live `stargazers_count` = 47; both READMEs say `47 → 100 ... (53 to go)` / `47 → 100 ...（还差 53）`. Goal 100 preserved; remaining = 53. Accurate — no star-refresh diff to apply. `scripts/update-repo-stars.mjs` touches only this milestone, not table rows.
- **Item counts / bilingual parity:** 176 GitHub table rows in README.md and 176 in README.zh.md, at identical line numbers (57–290). No duplicate `owner/repo` found in either table.
- **Star-drift sample (README → live via gh-read):**
  | Repo | README | Live | Drift |
  | --- | --- | --- | --- |
  | `tt-a1i/archify` | 61,772 | 103,241 | +67.1% (>20%) |
  | `PerryLink/dsh-auto-review` | 169 | 256 | +51.5% (>20%) |
  | `volcengine/OpenViking` | 37,172 | 43,208 | +16.2% |
  | `dsh-market/dsh-market` | 14,153 | 14,154 | +0.007% |
  | `liustack/modlens` | 5,146 | 5,147 | +0.02% |
  | `anywhere-labs/dsh-desktop` | 37,294 | 37,295 | +0.003% |
  | `Nagi-ovo/dsh-find-plugins` | 183 | 183 | 0% |
- **Broken links:** `https://github.com/tt-a1i/archify` fetched live successfully with full README content; all sampled repos resolved via `gh-read` with matching `full_name` (no dead/renamed repos in the sample).

## Proposed Patches
none — no README edits made. The milestone CTA is already correct, and per-row star values are designated for periodic maintainer refresh (footer dates them 2026-09-14); auto-patching a handful of sampled rows without a full-table sweep would leave the list inconsistent.

## Next Steps
No PR/Issue event — no `gh pr comment` / `gh pr edit` needed. Suggested maintainer follow-up: refresh the three drifted rows (`tt-a1i/archify`, `PerryLink/dsh-auto-review`, `volcengine/OpenViking`) in both READMEs using `node scripts/curate.mjs gh-read repos/<owner>/<repo>`, or run a full-table star refresh. Re-run the curator when a PR/Issue event is present for triage and labeling.

## Sources
- Local files: `.opencode/agent/curator.md`, `README.md` (lines 26, 57–290, 327), `README.zh.md` (line 26, tables), `CONTRIBUTING.md`, `scripts/update-repo-stars.mjs`
- `node scripts/curate.mjs gh-read repos/awesome-deepseekharness/awesome-deepseek-harness`
- `node scripts/curate.mjs gh-read repos/dsh-market/dsh-market`
- `node scripts/curate.mjs gh-read repos/liustack/modlens`
- `node scripts/curate.mjs gh-read repos/tt-a1i/archify`
- `node scripts/curate.mjs gh-read repos/anywhere-labs/dsh-desktop`
- `node scripts/curate.mjs gh-read repos/volcengine/OpenViking`
- `node scripts/curate.mjs gh-read repos/Nagi-ovo/dsh-find-plugins`
- `node scripts/curate.mjs gh-read repos/PerryLink/dsh-auto-review`
- `webfetch https://github.com/tt-a1i/archify`

<sub>model: opencode/hy4-flash-free</sub>
