# 19 — Personal alibis: Screen handoff

## December 8, 2026 — recovered dashboard and private-save scope

**Partially recovered; local verification complete, live persistence approval
pending.** Codex is the sole implementer for the resumed dashboard/saved-alibi
scope on `codex/saved-alibis-readiness`, starting from main
`2877e584eebf6f2bdd44a2af380bfba9fc694494`. The new Cloud checkout was clean.
Desktop/uncommitted work outside this checkout is UNKNOWN and untouched.
Open PRs #93/#95/#102/#104/#111/#115/#116 were inspected; none implements
private alibi storage. Shared status files can still conflict at integration.
Existing branch heads and other agents' work remain intact.

The current owner request authorizes implementation, commits, pushes and
deployment in this scope. This pass prepares a draft for independent review;
no merge, schema/auth/access change, hosted test data, or spending is performed.
The account-owned SQL remains a proposal outside migrations. Fresh read-only
metadata confirms the live table/save/delete functions are absent in the named
project. [Exact review proposal and application checklist](../../supabase/proposals/README.md#december-8-2026--current-review-target).

Home already implements personal team/season/scope statistics and signed BEVs;
competition routes, create-to-detail navigation, profile menu, existing logos
and compact setup are already implemented. Preserve these later owner-reviewed
designs. Current source verification does not establish the current live version
or fresh iPhone acceptance. M3-5 and the unresolved M2 login case remain open.

Changes are limited to matching delete revision validation to SQL, a regression
for unsaved and boundary revisions, WebKit support/CI for the existing synthetic
alibi workflow, and these continuity/proposal records. SQL itself is unchanged.
Reuse: existing editor/service, account RLS proposal, Node tests, PGlite,
Playwright and CI; a new persistence library or provider is unnecessary.

Local evidence: typecheck; personal-alibi/dashboard/navigation units; disposable
owner/nonowner/anonymous/forged-owner/immutable-owner/retry/conflict/delete and
account-cascade SQL; Chromium editor write/generate/edit/reopen/copy/share/delete,
two-view conflict preservation, retry without duplicates and competition redirect;
Chromium Home layout at 320–1440px, personal/signed-credit/context/empty/error and
accessibility cases; Worker packaging. Delete regression reproduced failure
before the service fix and passed afterward. Final-head evidence belongs in the
draft PR. Local WebKit is blocked by missing host libraries; CI includes the
new WebKit run. Browser Copy/Share APIs are synthetic, not native phone results.

Model check (December 8 CT): owner reports `6.1 sol high` in the chat selector
(Configuration observed); exact provider response model/effort and remaining
included allowance are UNKNOWN. The bounded TypeScript/SQL-proposal/test work
fits that reported coding configuration. No model change, paid API, purchased
credits, new service, or uncertain overage is authorized or used by this work.
Reassess before any billable operation or substantial risk change.

Next action: review the draft and exact private-persistence SQL; obtain the
separate live migration/synthetic-test decision before applying it. Do not
claim saved-account or cross-device/iPhone acceptance until those steps pass.
Rollback only this small service/test/documentation diff; retain stored user
content and all prior scoring/auth/history behavior. No milestone is closed.

**Status:** Ready for owner brief. **Owner's requested change:** Not yet supplied.
**Current screen only:** Personal alibis.
**Route/view:** `/more/alibi`
**Related tracker IDs:** M4-23, M4-29, M4-30. Verify current canonical evidence before closing any item.

## Start instruction for the next chat/turn

Work on **Personal alibis only**. Read [00-WORKING-STANDARD.md](00-WORKING-STANDARD.md), this handoff, applicable AGENTS.md and CONTRIBUTING.md. Ask the owner what they want changed on this screen if the brief has not already been supplied. Do not ask them to reconstruct the earlier audit. First inspect the existing implementation and applicable states; then carry the agreed reversible local work through verification and review.

This document is a screen work package, not blanket implementation/publication/activation approval. Do not create a separate chat unless the owner requests it.

## Screen contract

Existing four-category alibis and current write/generate/edit/save presentation.

## What must remain correct

Verify current persistence capability before promising a save. Private alibi persistence and shared personal-alibi proposals have unresolved approval scope. No schema migration, external AI generation or sharing added through screen work.

Shared contracts: team/season/game isolation; established scoring/credits/rule versions; current authorization; truthful Saved/offline/error states; sample versus connected separation; accessible keyboard/touch navigation and return context.

## Version and review target

Baseline source: main `4790f19b7fec25971dfd9490675c3f56905dbdf6` / PR #11, verified October 23, 2026. Recheck the current branch, working tree and remote main before edits.

Record whether the owner is reviewing a local preview, inactive candidate or live site. PR #11's last receipt says its candidate is inactive; this pack did not refresh provider traffic. The live screen may differ from merged code. Keep Error 1102/capacity work distinct from visual acceptance.

## Existing code to inspect and reuse

- `src/components/personal-alibis.tsx`
- `src/components/alibi-editor.tsx`
- `src/app/more/alibi/actions.ts`

These are verified file paths in the inspected worktree. Trace imports/data contracts as needed rather than assuming this list is the entire dependency graph. Shared-file changes require checking their other consumers.

## Focused acceptance cases

Check connected/sample/local-only behavior, category counts, edit/cancel/length validation, empty/error/unsaved states, privacy boundaries, reload behavior appropriate to actual capability and truthful Save wording.

Also apply the working standard's relevant empty/loading/error/offline/permission, narrow-screen, long-text, keyboard/focus and adjacent-navigation checks. Use synthetic isolated data. Name any required hosted writes before executing them.

## Existing verification starting points

- `tests/alibi-browser.cjs`
- `tests/personal-workflow-browser.cjs`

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
