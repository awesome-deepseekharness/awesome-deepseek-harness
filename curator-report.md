# curator-report.md — 2026-12-25 09:02 UTC

## Summary
Scheduled health audit (no PR/Issue event). README and README.zh.md milestone text matches the live repo star count (60 → 100, 40 to go), no duplicate table entries were found, and an 8-project star sample showed two rows with >20% drift (`PerryLink/dsh-memento`, `kadaliao/dsh-bots`), which were refreshed in both languages with live GitHub API values.

## Preliminary Checks
| Check | Result |
| --- | --- |
| Event | No PR/Issue event — general health audit only |
| README / README.zh.md milestone | Both say **60 → 100 stars (40 to go)**; live `stargazers_count` = 60, remaining = max(100 − 60, 0) = 40 — consistent |
| Bilingual parity | Sampled rows (`dsh-memento`, `dsh-bots`, `archify`) present at matching positions in both files; both refreshed |
| Duplicate scan | No duplicate `owner/repo` pairs detected in README.md table entries |
| Sample link liveness | 8 sampled repos returned live GitHub API data; 2 spot-checked HTML pages (`PerryLink/dsh-memento`, `kadaliao/dsh-bots`) rendered normally with live star counts and `dsh-plugin` topic |
| Star drift sample | 6/8 rows within 20%; 2/8 rows over 20% and refreshed in both READMEs (see Repo Health) |
| Files touched | `README.md`, `README.zh.md` (star counts only) |

Author trust: not applicable — no PR/Issue author in this run (maintainer health audit).

## New Project Verification
No new project submitted in this event. As part of link verification, two refreshed entries were checked live:
- `PerryLink/dsh-memento`: exists, Apache-2.0, 148 stars, `dsh-plugin` topic present, README documents `dsh plugin --profile web add dsh-memento`. Source: GitHub API repo read + https://github.com/PerryLink/dsh-memento
- `kadaliao/dsh-bots`: exists, MIT, 118 stars, `dsh-plugin` topic present, README documents plugin install. Source: GitHub API repo read + https://github.com/kadaliao/dsh-bots

## Maintainer Review Opinion
RECOMMEND: Approve — confidence high.

Rationale: This is a maintenance-only update with no external contributor or new listing to vet. The star milestone figures already match the live repo (`60` stars, 40 remaining to the first 100-star milestone), duplicate and link checks passed on the sampled corpus, and the only edits are two bilingual star-count refreshes backed directly by GitHub API reads (`PerryLink/dsh-memento` 90 → 148; `kadaliao/dsh-bots` 92 → 118) and confirmed on the rendered GitHub pages. Both refreshed repos carry the `dsh-plugin` topic and valid licenses, so the change is low-risk and safe to commit/PR.

## Auto Labels
No PR/Issue event — no labels computed or applied.

## Repo Health
- Milestone CTA: live `stargazers_count` 60; README/README.zh.md show 60 → 100 (40 to go) — OK.
- Duplicates: none detected in README.md table entries.
- Broken links: none in the 8-repo sample; all API reads succeeded and both spot-checked HTML pages loaded.
- Star drift sample (README → live):

| Project | README | Live | Drift | Action |
| --- | --- | --- | --- | --- |
| liustack/modlens | 5146 | 5227 | +1.6% | none |
| titanwings/distilly | 26914 | 27393 | +1.8% | none |
| tt-a1i/archify | 104830 | 113974 | +8.7% | none |
| anywhere-labs/dsh-desktop | 37294 | 38215 | +2.5% | none |
| deepseek-ai/deepseek-harness | 296k | 300057 | ~+1.4% | none |
| PerryLink/dsh-memento | 90 | 148 | +64.4% | refreshed |
| omdsh-dev/DSH-better-sidebar | 5425 | 5572 | +2.7% | none |
| kadaliao/dsh-bots | 92 | 118 | +28.3% | refreshed |

## Proposed Patches
```diff
--- a/README.md
+++ b/README.md
@@ -100 +100 @@
-| [PerryLink/dsh-memento](https://github.com/PerryLink/dsh-memento) | Bounded, layered, approval-gated cross-session memory for dsh with frozen snapshot injection (`dsh plugin --profile web add dsh-memento`) | 90 |
+| [PerryLink/dsh-memento](https://github.com/PerryLink/dsh-memento) | Bounded, layered, approval-gated cross-session memory for dsh with frozen snapshot injection (`dsh plugin --profile web add dsh-memento`) | 148 |
@@ -229 +229 @@
-| [kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots) | Grok-style bot teams: hire a ready-made team (one-person company, software squad, content studio, research desk) where each bot has its own persona, model, skills, memory and scheduled tasks; a dispatcher hands the work out as tasks, a board tracks every request, and you can message the team from Feishu/Lark, Telegram, Slack or Discord. Install: `dsh plugin --profile web add @kadaliao/dsh-bots`. | 92 |
+| [kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots) | Grok-style bot teams: hire a ready-made team (one-person company, software squad, content studio, research desk) where each bot has its own persona, model, skills, memory and scheduled tasks; a dispatcher hands the work out as tasks, a board tracks every request, and you can message the team from Feishu/Lark, Telegram, Slack or Discord. Install: `dsh plugin --profile web add @kadaliao/dsh-bots`. | 118 |
--- a/README.zh.md
+++ b/README.zh.md
@@ -100 +100 @@
-| [PerryLink/dsh-memento](https://github.com/PerryLink/dsh-memento) | dsh 有界分层、审批门控、可审计的跨会话记忆，支持冻结快照注入（`dsh plugin --profile web add dsh-memento` 安装） | 90 |
+| [PerryLink/dsh-memento](https://github.com/PerryLink/dsh-memento) | dsh 有界分层、审批门控、可审计的跨会话记忆，支持冻结快照注入（`dsh plugin --profile web add dsh-memento` 安装） | 148 |
@@ -229 +229 @@
-| [kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots) | Grok 式 bot 团队：一键雇用现成团队（一人公司、研发小队、内容工作室、研究台），每个 bot 有自己的人设、模型、技能、记忆和定时任务；调度员把工作派成任务，看板跟踪每件事，还能在飞书、Telegram、Slack、Discord 里给团队派活。安装：`dsh plugin --profile web add @kadaliao/dsh-bots`。 | 92 |
+| [kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots) | Grok 式 bot 团队：一键雇用现成团队（一人公司、研发小队、内容工作室、研究台），每个 bot 有自己的人设、模型、技能、记忆和定时任务；调度员把工作派成任务，看板跟踪每件事，还能在飞书、Telegram、Slack、Discord 里给团队派活。安装：`dsh plugin --profile web add @kadaliao/dsh-bots`。 | 118 |
```

## Next Steps
```bash
git diff -- README.md README.zh.md
git checkout -b chore/curator-health-2026-12-25
git add README.md README.zh.md
git commit -m "chore(curator): refresh drifted stars for dsh-memento and dsh-bots"
gh pr create --title "chore(curator): refresh drifted stars (2026-12-25)" --body "Bilingual star refresh for PerryLink/dsh-memento (90→148) and kadaliao/dsh-bots (92→118), verified via GitHub API."
```

## Sources
- `node scripts/curate.mjs gh-read repos/awesome-deepseekharness/awesome-deepseek-harness` (60 stars)
- `node scripts/curate.mjs gh-read repos/liustack/modlens`
- `node scripts/curate.mjs gh-read repos/titanwings/distilly`
- `node scripts/curate.mjs gh-read repos/tt-a1i/archify`
- `node scripts/curate.mjs gh-read repos/anywhere-labs/dsh-desktop`
- `node scripts/curate.mjs gh-read repos/deepseek-ai/deepseek-harness`
- `node scripts/curate.mjs gh-read repos/PerryLink/dsh-memento`
- `node scripts/curate.mjs gh-read repos/omdsh-dev/DSH-better-sidebar`
- `node scripts/curate.mjs gh-read repos/kadaliao/dsh-bots`
- https://github.com/PerryLink/dsh-memento (webfetch)
- https://github.com/kadaliao/dsh-bots (webfetch)
- Repository files: README.md, README.zh.md

<sub>model: opencode/deepseek-v4.1-flash-free</sub>
