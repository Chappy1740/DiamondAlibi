# 30 — Project status: Screen handoff

## November 8, 2026 — Tournament pilot outcome receipt

**AMBER.** Owner-reported use for one play on November 7 before rain stopped
play. The [release record](../../RELEASE-READINESS.md#november-8-2026--tournament-pilot-outcome)
and local tracker record the outcome. The next scoring check is to verify on
the protected iPhone that a saved play and its totals appear exactly once
after reload and that the next game retains the date, fence HR limit and next
batter. Full pilot acceptance remains open.

## November 6, 2026 — Launch readiness checkpoint

**AMBER.** November 7 is a conditional GO for the protected one-scorer pilot
with the announcer off, after the [scoring preflight](../../RELEASE-READINESS.md#november-6-2026--tournament-pilot-and-public-launch-decision).
The February 1, 2027 public launch target is NO-GO on current evidence. Tracker
revision 89 records 41 of 80 required checks complete and one of six milestones
closed. GitHub main `028bd942cc54f1f468b37958448a72d12a6a9db9` passed
validation. The [pilot release receipt](https://github.com/Chappy1740/DiamondAlibi/pull/78)
reports Worker `1f396086-9c41-4a0f-aff5-0eb5b56d681d` and owner confirmation
of the Clubhouse Extras menu link. The current serving version, traffic share,
and both hosted preference saves remain open. The release record links the
scoring and Roast Club acceptance evidence and lists the public gates.

The scope is a status-data refresh and dated record. The owner should confirm
the serving version and pass the game-day iPhone scoring preflight before
using the app for the tournament.

## Existing screen handoff

**Status:** Ready for owner brief. **Owner's requested change:** Not yet supplied.
**Current screen only:** Project status.
**Route/view:** `/status; /api/project-status is its data endpoint, not a separate screen`
**Related tracker IDs:** M6-4. Verify current canonical evidence before closing any item.

## Start instruction for the next chat/turn

Work on **Project status only**. Read [00-WORKING-STANDARD.md](00-WORKING-STANDARD.md), this handoff, applicable AGENTS.md and CONTRIBUTING.md. Ask the owner what they want changed on this screen if the brief has not already been supplied. Do not ask them to reconstruct the earlier audit. First inspect the existing implementation and applicable states; then carry the agreed reversible local work through verification and review.

This document is a screen work package, not blanket implementation/publication/activation approval. Do not create a separate chat unless the owner requests it.

## Screen contract

Derived display of the existing canonical tracker, evidence and next steps.

## What must remain correct

Keep one source of truth, all task IDs/kinds, honest acceptance distinctions and no private planning/fixture identifiers in public output. Do not mark milestones done to improve the appearance of progress.

Shared contracts: team/season/game isolation; established scoring/credits/rule versions; current authorization; truthful Saved/offline/error states; sample versus connected separation; accessible keyboard/touch navigation and return context.

## Version and review target

Baseline source: main `4790f19b7fec25971dfd9490675c3f56905dbdf6` / PR #11, verified October 23, 2026. Recheck the current branch, working tree and remote main before edits.

Record whether the owner is reviewing a local preview, inactive candidate or live site. PR #11's last receipt says its candidate is inactive; this pack did not refresh provider traffic. The live screen may differ from merged code. Keep Error 1102/capacity work distinct from visual acceptance.

## Existing code to inspect and reuse

- `src/app/status/page.tsx`
- `src/components/project-status-dashboard.tsx`
- `src/data/project-tracker.ts`
- `src/app/api/project-status/route.ts`

These are verified file paths in the inspected worktree. Trace imports/data contracts as needed rather than assuming this list is the entire dependency graph. Shared-file changes require checking their other consumers.

## Focused acceptance cases

Check counts/filters/status labels, long evidence, source/deployment distinction, loading/error/refresh, keyboard/mobile readability, safe plain text and data/API consistency. Preserve sample/synthetic versus real acceptance labels.

Also apply the working standard's relevant empty/loading/error/offline/permission, narrow-screen, long-text, keyboard/focus and adjacent-navigation checks. Use synthetic isolated data. Name any required hosted writes before executing them.

## Existing verification starting points

- `tests/project-status.test.ts`
- `tests/project-status-browser.cjs`

Inspect each script's actual coverage and execution target first. These references do not claim all acceptance is already covered. Reuse focused checks; add a new regression only for meaningful uncovered changed behavior. Complete required CI before specifically approved delivery. Do not install or upgrade dependencies just to review the screen.

## Brief to complete with the owner

- Requested change, in their words: **Pending**.
- Desired visible result / screenshot reference: **Pending**.
- Existing behavior to retain: the screen contract and preservation rules above.
- Data or policy decisions needed: inspect first; flag only real dependencies.
- Review device: identify computer, real iPhone or both.
- Review version and navigation entry/exit: record explicitly.
- Scope exclusions or adjacent changes: state before implementation if material.

Do not invent preferences or adopt a larger feature proposal merely to fill this brief.

## Safe execution and approval boundaries

Continue authorized read-only inspection and reversible local work for the agreed screen. Preserve all unrelated local changes. Do not republish changes already merged.

Specific approval is required for commits, pushes/PRs, merge/deployment, live schema/auth/access changes, new services or paid actions. No hosted account/game/play/rule/invite mutation or test email is implied by a display review. Keep credentials/OTP and private records out of artifacts.

A green build or inactive upload is not a live release. Preserve required checks and Access. Never activate a version or weaken protections to make this screen review easier.

## Completion receipt — fill after the work, not now

1. Owner brief and exact delivered change.
2. Files changed; shared consumers checked.
3. Exact source/review target; focused validation links/results.
4. Desktop and real iPhone evidence separately; failures/untested limits.
5. Commit/branch/PR/merged SHA, if authorized; otherwise say local-only.
6. Candidate upload and actual active traffic, if relevant; activation approval.
7. Existing tracker evidence update status; no whole-milestone claim from a narrow check.
8. Scoped revert/rollback and stop conditions.
9. Owner acceptance or explicit hold; agreed next screen.

**Current outcome:** Documentation prepared only. No screen implementation, new acceptance pass or live release is claimed by this work package.
