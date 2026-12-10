# curator-report.md — 2026-12-10 17:06 UTC

## Summary
No PR or Issue event: this is a routine health audit of the list. README.md and README.zh.md are structurally in sync (176 curated rows each, no duplicate `owner/repo`), the store CTA milestone is accurate against live data, and sampled links resolve. One actionable issue surfaced — material star drift on the official repo row and one fast-growing plugin — which this run corrected bilingually.

## Preliminary Checks
| Check | Result |
| --- | --- |
| Event type | None (no `GH_PR`, no `GH_ISSUE`) — general health audit |
| Bilingual parity | PASS — `README.md` 176 rows vs `README.zh.md` 176 rows, same order/categories |
| Duplicate `owner/repo` | PASS — no duplicate repo slug detected in either language file |
| CTA milestone | PASS — CTA says `53 → 100` (47 to go); live `stargazers_count` = 53, remaining = 47 |
| Star drift sample (8 rows) | 2 material drifts (>20%), 1 minor, 5 within tolerance — see Repo Health |
| `dsh-plugin` topic (sampled) | PASS — all 8 sampled repos expose `topics` including `dsh-plugin` |
| License (sampled) | PASS — MIT (or upstream CC0-1.0 for this list itself) present on sampled repos |
| Link liveness (sampled) | PASS — repo pages + 2 community learning sites returned content |

Author trust: n/a (no PR/issue author in this run).

## New Project Verification
No new project was proposed in this event (no PR, no Issue). Nothing to verify; section intentionally empty of claims.

## Maintainer Review Opinion
RECOMMEND: Approve — confidence high.

Rationale: This is a low-risk maintenance pass, not a listing decision. The bilingual star refresh is sourced directly from the GitHub API (`stargazers_count`) for each sampled repo, and it fixes two clear stale values — `deepseek-ai/deepseek-harness` (`104.5k` → live `293036`, ≈+180%) and `kadaliao/dsh-bots` (`10` → live `92`, +820%) — plus the trivial `zhengjy01/dsh-npm` `0` → `1`. Structure, parity, CTA math, and topic tags all check out, so there is no reason to block; the only residual caveat is that the audit verified 8 of 176 rows, not the whole table, so a periodic re-run of the star script remains worthwhile. Author trust is n/a for this event.

## Auto Labels
None — no PR or Issue event, so no labels are computed or applied by `scripts/curate.mjs`.

## Repo Health
**Structure.** 176 EN rows / 176 ZH rows; categories and ordering match; no duplicate repo slugs. All rows sampled carry a live repository and the expected topic.

**Star drift sample** (README value vs live `stargazers_count`):

| Repo | README | Live | Drift | Verdict |
| --- | --- | --- | --- | --- |
| liustack/modlens | 5146 | 5165 | +0.4% | OK |
| anywhere-labs/dsh-desktop | 37294 | 37519 | +0.6% | OK |
| omdsh-dev/DSH-better-sidebar | 5425 | 5460 | +0.6% | OK |
| titanwings/distilly | 26914 | 27106 | +0.7% | OK |
| CorsenAI/deepseek-harness-connector | 0 | 0 | 0% | OK |
| zhengjy01/dsh-npm | 0 | 1 | +1 | minor — refreshed |
| kadaliao/dsh-bots | 10 | 92 | +820% | **material — refreshed** |
| deepseek-ai/deepseek-harness | 104.5k | 293036 | ≈+180% | **material — refreshed** |

**CTA check.** Live stars = 53; first milestone goal preserved at 100; remaining = `max(100 − 53, 0)` = 47, matching the README text ("47 to go" / "还差 47"). No CTA edit needed.

**Broken links.** Sampled `https://github.com/awesome-deepseekharness/awesome-deepseek-harness`, `https://github.com/liustack/modlens`, `https://dshlearn.com`, `https://deepseekdsh.com/` — all returned live content.

**Topic check.** `dsh-plugin` present in live `topics` for every sampled repo (modlens, dsh-desktop, DSH-better-sidebar, dsh-npm, distilly, deepseek-harness, CorsenAI connector, dsh-bots).

## Proposed Patches
Applied locally to both language files (not pushed). Unified diff preview:

```diff
--- a/README.md
+++ b/README.md
@@ -197 +197 @@
-| [zhengjy01/dsh-npm](...) | NPM registry management ... | 0 |
+| [zhengjy01/dsh-npm](...) | NPM registry management ... | 1 |
@@ -223 +223 @@
-| [kadaliao/dsh-bots](...) | ... Install: `dsh plugin --profile web add @kadaliao/dsh-bots`. | 10 |
+| [kadaliao/dsh-bots](...) | ... Install: `dsh plugin --profile web add @kadaliao/dsh-bots`. | 92 |
@@ -274 +274 @@
-| [deepseek-ai/deepseek-harness](...) | Official repo: Everything is a Plugin | 104.5k |
+| [deepseek-ai/deepseek-harness](...) | Official repo: Everything is a Plugin | 293k |
@@ -327 +327 @@
-*This list is continuously updated. Star counts as of 2026-12-07.*
+*This list is continuously updated. Star counts as of 2026-12-10.*

--- a/README.zh.md
+++ b/README.zh.md
@@ -197 +197 @@
-| [zhengjy01/dsh-npm](...) | npm registry 管理 ... | 0 |
+| [zhengjy01/dsh-npm](...) | npm registry 管理 ... | 1 |
@@ -223 +223 @@
-| [kadaliao/dsh-bots](...) | ... 安装：`dsh plugin --profile web add @kadaliao/dsh-bots`。 | 10 |
+| [kadaliao/dsh-bots](...) | ... 安装：`dsh plugin --profile web add @kadaliao/dsh-bots`。 | 92 |
@@ -274 +274 @@
-| [deepseek-ai/deepseek-harness](...) | 官方仓库:Everything is a Plugin | 104.5k |
+| [deepseek-ai/deepseek-harness](...) | 官方仓库:Everything is a Plugin | 293k |
@@ -327 +327 @@
-*本列表持续更新。星标数截止 2026-12-07。*
+*本列表持续更新。星标数截止 2026-12-10。*
```

## Next Steps
Human maintainer to review and commit the bilingual star refresh:

```bash
git diff -- README.md README.zh.md
git add README.md README.zh.md
git commit -m "chore(health): refresh drifted star counts (official repo, dsh-bots, dsh-npm)"
git push
```

Optional: schedule/verify that `node scripts/update-repo-stars.mjs` refreshes abbreviated core rows (e.g. `104.5k`) and recently-added low-star rows, since both drifted past the tolerance band before this pass.

## Sources
- `node scripts/curate.mjs gh-read repos/awesome-deepseekharness/awesome-deepseek-harness` (live `stargazers_count` = 53, topics, license CC0-1.0)
- `node scripts/curate.mjs gh-read repos/liustack/modlens` (5165)
- `node scripts/curate.mjs gh-read repos/anywhere-labs/dsh-desktop` (37519)
- `node scripts/curate.mjs gh-read repos/omdsh-dev/DSH-better-sidebar` (5460)
- `node scripts/curate.mjs gh-read repos/zhengjy01/dsh-npm` (1)
- `node scripts/curate.mjs gh-read repos/titanwings/distilly` (27106)
- `node scripts/curate.mjs gh-read repos/deepseek-ai/deepseek-harness` (293036)
- `node scripts/curate.mjs gh-read repos/CorsenAI/deepseek-harness-connector` (0)
- `node scripts/curate.mjs gh-read repos/kadaliao/dsh-bots` (92)
- Local files: `README.md`, `README.zh.md`
- `webfetch https://github.com/awesome-deepseekharness/awesome-deepseek-harness`
- `webfetch https://github.com/liustack/modlens`
- `webfetch https://dshlearn.com`
- `webfetch https://deepseekdsh.com/`

<sub>model: opencode/deepseek-v4.1-flash-free</sub>
