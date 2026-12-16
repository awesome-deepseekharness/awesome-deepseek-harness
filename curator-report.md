# curator-report.md — 2026-12-16 13:36 UTC

## Summary
No PR or Issue event; ran a general health audit. Both README tables are fully in sync (185 entries each), no duplicate `owner/repo` entries, milestone CTA matches live stars (56 → 100, 44 to go), sampled links resolve, and 4 community learning-site links return live content. One sampled entry has >20% star drift (`12we21/cute-fat-fish-pet`: 1 → 43) plus the official repo rounding (293k → 296k); applied a minimal bilingual patch to both READMEs.

## Preliminary Checks
| Check | Result | Evidence |
| --- | --- | --- |
| Event / Title. | No PR, no Issue (`GH_PR`, `GH_ISSUE` empty) | env |
| Bilingual parity | PASS — README.md and README.zh.md both have 185 table rows in the same order with the same `owner/repo` links | grep `^\| \[` on both files |
| Star live-vs-PR | n/a (no PR); sampled 11 repos, 1 >20% drift | `node scripts/curate.mjs gh-read` |
| dsh-plugin topic | PASS on all 11 sampled repos | `gh-read` `topics` |
| Files touched | none | — |
| Milestone CTA | PASS — "56 → 100 stars … 44 to go" in both READMEs matches live `stargazers_count: 56` | `gh-read repos/awesome-deepseekharness/awesome-deepseek-harness` |
| Duplicate repos | none (185 unique entries) | grep review of both tables |
| Author trust | n/a — no submission in this event | — |

## New Project Verification
No new project proposal in this event (no PR/Issue). No web project verification required.

## Maintainer Review Opinion
RECOMMEND: Approve — confidence high.
Rationale: The list is structurally healthy: README.md and README.zh.md each contain 185 table rows with identical ordering and links, no duplicate repositories, the star milestone CTA (56 → 100, 44 remaining) matches the live API count of 56, and all sampled repositories exist with the `dsh-plugin` topic and valid licenses. Only one sampled entry exceeded the 20% drift threshold (`12we21/cute-fat-fish-pet`, 1 → 43); the official repo display rounded from 293k to 296k (295,901 live), and four community guide URLs (`dshlearn.com`, `deepseekdsh.com`, `dseek.app/cli`, `deepseekagent.io`) all returned live pages. A minimal bilingual patch refreshing those two star values is proposed below; the "star counts as of 2026-12-10" footer was intentionally left unchanged because the remaining rows keep that snapshot. Author trust: n/a (no submission).

## Auto Labels
none — no PR/Issue event; `scripts/curate.mjs` should not apply labels.

## Repo Health
Sampled via `node scripts/curate.mjs gh-read repos/<owner>/<repo>`, compared with README ⭐ column (snapshot dated 2026-12-10):

| Repo | README ⭐ | Live stars | Drift |
| --- | --- | --- | --- |
| dsh-market/dsh-market | 14153 | 14894 | +5.2% |
| liustack/modlens | 5146 | 5185 | +0.8% |
| anywhere-labs/dsh-desktop | 37294 | 37812 | +1.4% |
| tt-a1i/archify | 104830 | 111292 | +6.2% |
| CorsenAI/deepseek-harness-connector | 0 | 0 | 0% (`dsh-plugin` present, MIT) |
| kadaliao/dsh-bots | 92 | 98 | +6.5% |
| zhu1090093659/dsh-web | 10738 | 10833 | +0.9% |
| mimierZBL/dsh-costline | 0 | 0 | 0% (MIT) |
| 12we21/cute-fat-fish-pet | 1 | 43 | **+4200%** (>20%, patched) |
| ppy-web/dsh-audio-reactive | 0 | 1 | +1 absolute (minor, AGPL-3.0) |
| leliu/dsh-sidechat-plus | 0 | 0 | 0% (MIT) |
| deepseek-ai/deepseek-harness | 293k | 295901 | ~+1% (rounds to 296k, patched) |

- Duplicates: none found across the 185 table rows (categories, Core Infrastructure, Learning).
- Broken links: none in checked sample; all 11 sampled GitHub repos resolve, licenses present. Non-GitHub learning URLs `https://dshlearn.com`, `https://deepseekdsh.com/`, `https://dseek.app/cli`, `https://deepseekagent.io/guides/deepseek-harness` all return live content.
- Milestone CTA: no stale diff; both languages already show 56 → 100 (44 to go).
- Note: the bulk snapshot footer "Star counts as of 2026-12-10" remains accurate for unrefreshed rows; a future batch refresh could update all 185 values at once.

## Proposed Patches
Applied locally (both README files; no commit/push):

```diff
--- a/README.md
+++ b/README.md
@@ -123,7 +123,7 @@
-| [12we21/cute-fat-fish-pet](https://github.com/12we21/cute-fat-fish-pet) | A chibi blue-haired maid desktop pet ... | 1 |
+| [12we21/cute-fat-fish-pet](https://github.com/12we21/cute-fat-fish-pet) | A chibi blue-haired maid desktop pet ... | 43 |
@@ -273,7 +273,7 @@
-| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | Official repo: Everything is a Plugin | 293k |
+| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | Official repo: Everything is a Plugin | 296k |

--- a/README.zh.md
+++ b/README.zh.md
@@ -123,7 +123,7 @@
-| [12we21/cute-fat-fish-pet](https://github.com/12we21/cute-fat-fish-pet) | DSH Web UI 的 Q 版蓝发小女仆桌宠 ... | 1 |
+| [12we21/cute-fat-fish-pet](https://github.com/12we21/cute-fat-fish-pet) | DSH Web UI 的 Q 版蓝发小女仆桌宠 ... | 43 |
@@ -273,7 +273,7 @@
-| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 官方仓库:Everything is a Plugin | 293k |
+| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 官方仓库:Everything is a Plugin | 296k |
```

## Next Steps
For a human maintainer, if the patch should land:
```bash
git checkout -b chore/curator-star-refresh-2026-12-16
git add README.md README.zh.md
git commit -m "chore: refresh sampled star counts"
gh pr create --title "chore: refresh sampled star counts" --body "Automated curator health audit patch (cute-fat-fish-pet 1→43, deepseek-harness 293k→296k)."
```
Otherwise, no comment/label actions are needed for this event.

## Sources
- `node scripts/curate.mjs gh-read repos/awesome-deepseekharness/awesome-deepseek-harness`
- `node scripts/curate.mjs gh-read repos/dsh-market/dsh-market`
- `node scripts/curate.mjs gh-read repos/liustack/modlens`
- `node scripts/curate.mjs gh-read repos/anywhere-labs/dsh-desktop`
- `node scripts/curate.mjs gh-read repos/tt-a1i/archify`
- `node scripts/curate.mjs gh-read repos/CorsenAI/deepseek-harness-connector`
- `node scripts/curate.mjs gh-read repos/kadaliao/dsh-bots`
- `node scripts/curate.mjs gh-read repos/zhu1090093659/dsh-web`
- `node scripts/curate.mjs gh-read repos/mimierZBL/dsh-costline`
- `node scripts/curate.mjs gh-read repos/12we21/cute-fat-fish-pet`
- `node scripts/curate.mjs gh-read repos/ppy-web/dsh-audio-reactive`
- `node scripts/curate.mjs gh-read repos/leliu/dsh-sidechat-plus`
- `node scripts/curate.mjs gh-read repos/deepseek-ai/deepseek-harness`
- local `README.md`, `README.zh.md` (read + grep)
- `webfetch https://dshlearn.com`
- `webfetch https://deepseekdsh.com/`
- `webfetch https://dseek.app/cli`
- `webfetch https://deepseekagent.io/guides/deepseek-harness`

<sub>model: opencode/deepseek-v4.1-flash-free</sub>
