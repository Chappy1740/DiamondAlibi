# Diamond Alibi — Screen-by-screen working standard

## November 3 — latest owner scope: H4 stacked draft

Owner authorized starting H4 while H3 is reviewed, unless H3 blocked it. H3 did not block development: H4 draft PR #47, https://github.com/Chappy1740/DiamondAlibi/pull/47 , head 14bea97aed53b4a22ba6fb7ec738b76b8ead5efb, targets H3 branch codex/h3-home-stats-compaction at 7b52b44, so the review diff is H4 only. H3 remains draft/unmerged; reconcile/retarget H4 after an authorized H3 merge before delivery.

H4 stage Tested locally: native selected names wrap by words, decorative arrow flows inside displayed text, and three rem-based small/body/large sizes apply only to existing Home/Games/Stats/Beverage content. Native controls, full names, form values, 44px targets, scoring and signed BEVs remain. Typecheck/test:browser, Chromium/WebKit Home/Stats and Games flow, Chromium scorebook and synthetic Beverage controls passed. Full exact-head Linux CI 41741351153 passed, including Chromium/WebKit shared consumers, disposable SQL, Worker build and built pages. Branch build 52af84c6-64e1-40ae-9bd1-d3a6de61ecc6 passed with no Preview URL; draft #47 remains unmerged. H4's canonical receipt is in its existing 00-WORKING-STANDARD.md and PR #47; this broader checkpoint remains local/unpushed.

Current authorization still excludes H2/H5–H8, merge/deploy, migrations, hosted tests and new dependencies. H1 #45 c24a86f and H3 #46 7b52b44 retain passing full CI, with owner acceptance/release separate. No other branch or provider was changed. Continuity GREEN for scoped drafts; stop for review/next named approval.

## November 3 — latest owner scope: H1 review fix and H3 draft

Supersedes the earlier H1-only authorization statements below for **H3 only**. Owner relayed Claude's H1 review (no blockers; target checked by hand), requested lineup-order stat lines plus one assertion, and explicitly approved H3 Home/Stats compaction including SO-note removal as its own draft. All broader local recovery records remain unpushed.

H1 draft #45 head c24a86f8a78b0e3738b1213ef219125ffcbf2aa6: batting-lineup ordering with unlisted/manual players retained; current full Linux CI 41738370723 passed. H3 separate draft #46 head 7b52b44c803528717ccd2e368206f72e2b308526, independently based on main c19132d: smaller Home numbers, two-column Stats, requested shared SO-note removal, no formula/scope changes. Local typecheck, browser, season/sample tests and Chromium/WebKit Home/Stats passed. Exact-head H3 full Linux CI 41739334282 passed. PR #46 remains draft/unmerged; owner acceptance and next-item approval remain open.

Current scope excludes merge/deploy, migrations, hosted tests, dependencies, H2 and H4–H8. H1 and H3 stage Tested locally; no owner/phone acceptance implied. H3 receipts are in its own 01-home.md and 10-stats.md. No other agent's branch changed. Continuity GREEN for these scoped drafts; stop for review and a named next item. Full original Batch 2/C–F acceptance remains separate.

## November 3, 2026 — UAT Run 1 recovery and exact owner authorization (local record)

Source: owner-supplied Claude handoffs, prepared from main `c19132d`. A1/A3 are reported laptop passes; A2/A4 failed. Full Batch 2 and C–F scripts/results have not been supplied; Batch 2 stays on hold until H5 changes are built. Retest A2, A4 and then the original Batch 2 scoring session. No pilot acceptance is inferred.

Owner authorized local documentation reconciliation without pushing those broader records, plus **H1 alone** on `codex/h1-game-stat-line` as a draft PR with its matching receipt. H2–H8, merge, deployment, migrations, hosted tests and new dependencies are NOT authorized. Stop for a named next-scope decision after H1. One brief/branch/draft PR; no changes to another agent's branch. Claude reviews draft PRs read-only; no independent review is claimed.

Suggested order: H1, H3, H4, H2, H5 before Thursday November 5; H6/H7 priority decision by Wednesday November 4, each behind separate migration/live-check gates; H8 if time allows. This order is planning only, not permission. Preserve scoring/rules/audit/isolation, signed Beverage credits, HR limits/Bands and RBI <= runs. Disposable synthetic data only. Report Implemented, Tested, Merged, Deployed or Owner-accepted distinctly; only the owner accepts.

Owner intent: MLB Rule 9 with slow-pitch strikeouts never scoring a run, and ROE never earning RBI. These requirements are **not** authority to change H1 scoring/replay. H5 must stop for a separately approved/versioned rule change if existing server/parser enforcement allows prohibited counts.

Brief locations in this existing pack: H1 in 09; H2 in 02; H3 in 01/10; H4 below; H5–H7 in 08; H8 in 11. Existing tracker IDs remain; no parallel task system.

**Superseding owner decision:** the 13 static clean funny labels and three group headings are desired at the end of H5, first cut if H5 runs late. This supersedes PR #43's no-subtitles wording. It does not approve H5 now. Personalized names/popups/audio/consent persistence remain post-pilot Roast Club. Local copies of the existing PR #43 documents carry this correction; PR #43 itself is unchanged/unmerged because broader documentation publication is excluded.

### H4 — Dropdown fit and bounded type sizes (NOT authorized)

Preserve full selected names from PR #4. No hyphenated or mid-word breaks; wrap at word boundaries. Inspect DashboardSelect and its consumers. Define only small/body/large sizes in globals.css and apply to the H2/H3/H8 screens, with no app-wide font rewrite. Tests: typecheck, test:browser, long names at 320px in Chromium/WebKit. Do not change fonts across the app before the pilot.

After-pilot holds: personalized Roast Club, app-wide font matching, profile photo, singular "1 runs" wording, offline scoring and App Store work. No new UAT site/login/token/Access seat is implied; Claude's separate draft PR #44 records repo-only UAT sharing and is untouched.

Historical working standard follows; older source/approval/status statements retain their dated scope.

Prepared October 23, 2026. These are screen work packages, not permission to change all screens.

## Working agreement

One screen is active at a time. Begin with Home unless the owner chooses another screen. The owner supplies the requested change in plain language or a screenshot. Confirm the exact screen and requested outcome once, then continue authorized reversible preparation and verification without repeatedly asking permission.

The screen's handoff identifies current routes, existing code, preservation rules and focused acceptance cases. Read it together with applicable AGENTS.md and CONTRIBUTING.md. EYD-ARCH-001 (Reuse Before Build) applies: reuse working components, selectors, parser, styles and platform features; do not install a new library for a familiar UI problem without a demonstrated need and approval.

A route inventory is not a claim that every screen needs redesign. Status for all handoffs starts at **Ready for owner brief**. No UI implementation was performed while preparing this pack. Some panels share a URL but have separate handoffs so their scope stays small.

## Current baseline and workspace

- Repository: https://github.com/Chappy1740/DiamondAlibi
- Remote main verified during preparation: 4790f19b7fec25971dfd9490675c3f56905dbdf6, merged PR #11.
- Main checks recorded in PR #11: https://github.com/Chappy1740/DiamondAlibi/actions/runs/39986552234
- PR #11 release receipt records candidate d82b9817 as uploaded but inactive, with earlier security version d6da939d serving traffic at that observation. This pack did not independently refresh Cloudflare traffic. Recheck before hosted acceptance or activation.
- Hosted app: https://diamond-alibi-preview.lanternmere-wow.workers.dev/
- A local preview, uploaded inactive version and live phone site may differ. Every review must state which one is being tested. Do not tell the owner that an absent live control is missing from merged code without comparing versions.
- Error 1102 and production-capacity acceptance remain open in the launch-acceptance chat. Local rendering tests do not resolve that hosted issue.
- Before editing, inspect current branch/status and remote head. Refresh these dated facts without clobbering work. Use an appropriate current checkout/worktree; do not blindly develop from an old local main.

## Screen boundaries

Each handoff states the requested screen, related tracker IDs and adjacent contracts. A shared component may require edits, but its neighboring consumers must be checked. Do not use a screen task to refactor unrelated screens, change scoring, introduce feature policies or rewrite architecture.

Preserve:
- Independent team/season/competition isolation and authoritative server results.
- Settled formulas, runs/RBI boundaries, HR limits/Bands, signed Beverage credits, opt-out history and audited corrections.
- Creator-only Beverage management, all authorized members' scoring access and independent captain self-tag.
- Immutable saved game rules and distinction from current team defaults.
- Existing accessibility, keyboard operation, selected-context navigation, sample/review isolation and truthful save/uncertain/error states.
- Cloudflare Access, required GitHub validation and upload-without-activation delivery safeguards.

Review proposals for voice confirmation, career rankings, reliability, progression and shared alibis are not adopted production policies. They need explicit owner decisions; cosmetic approval does not decide them.

## Authority and data

This handoff pack authorizes documentation/orientation only. A concrete screen-change request authorizes its reversible local implementation and appropriate local checks. CONTRIBUTING.md requires separate specific approval for commits, pushes, publication, merge/deployment, paid actions, new services, migrations and auth configuration. Approvals persist for the exact agreed scope; do not ask twice.

Do not perform hosted writes merely to test layout. Starting a game, recording/correcting a play, creating accounts/teams/seasons/invitations, changing rules or revoking membership needs a named synthetic test case and execution scope. Owner manual test actions do not grant an agent broad mutation permission.

No credential/OTP/password/secret access or publication. Owner handles identity challenges. No new spending, dependency installation/upgrades, public preview enabling, allowlist expansion, Access removal, destructive cleanup or production activation under these screen handoffs.

Obtain specific approval for any test-email action and its destination.
## Acceptance matrix for every changed screen

Use the screen's focused cases plus applicable shared cases:
- Correct connected, sample and review context; anonymous/no-team/no-season/unauthorized states.
- Loading, empty, error, offline and retry/uncertain states that actually exist for the screen.
- Narrow phone, long names, large text/zoom, keyboard/focus, clear labels and no obscured controls.
- Meaningful target sizes and overflow checks. Existing regressions commonly cover 320–1440px and 44px controls; use the applicable established contract rather than inventing a new design standard silently.
- Adjacent shared navigation/styles still work.
- No unintended network/database writes during display-only checks.
- Values remain authoritative and signed correctly; defaults are not substituted for missing historical data.
- Physical iPhone and desktop are separate evidence categories. Automated WebKit is not a real iPhone.

Read test scripts before running them. Referenced tests are relevant starting points, not a guarantee of coverage or a requirement to rerun every script. Use existing focused tests first; add a regression only for meaningful uncovered changed behavior. Run required checks once before approved delivery. Repeat/broaden only for a new change, failure or unresolved risk.

tests/m42-connected.cjs uses hosted fixtures and writes data; do not run under local/read-only approval. “Rollback-only” SQL still requires execution scope when aimed at hosted data. No installs/builds are needed just to read these handoffs.

## One-screen workflow

1. **Brief:** record what the owner wants changed, what stays and the review device/version. Resolve missing decisions that materially affect this screen; do independent inspection while waiting.
2. **Baseline:** inspect actual route/components/state and relevant prior accepted evidence. Reuse existing code. Show a short proposed result if design choices need agreement.
3. **Prepare:** implement only the approved local scope. Keep files and shared-consumer impact clear.
4. **Verify:** focused tests/visual checks and applicable boundary cases. Separate source, local automated, hosted readback and owner/device evidence.
5. **Owner review:** provide the screen preview and a short check. Do not repeatedly ask for identical phone tests already passed unless changed behavior justifies it.
6. **Delivery approval:** show exact files/diff, validation, intended branch/PR and upload/deployment effects. Publish only within specific authorization.
7. **Finish:** verify exact commit/branch/PR/main/check receipts as applicable. An inactive upload is not live delivery. Obtain separate exact-version activation permission if needed, then verify actual hosted behavior.
8. **Close:** record actual outcome and any limits; update existing tracker evidence through the approved process without inventing new task IDs or prematurely closing whole milestones. Move to the next screen only after owner review/acceptance or an explicit scoped hold.

Stage labels must stay precise: Ready for brief; Brief agreed; Local work; Locally verified; Owner reviewed; Committed/pushed; Merged; Uploaded inactive; Activated; Hosted accepted; On hold. Do not collapse all stages into “done.”

## Per-screen completion receipt

Copy this into the finished screen handoff:
- Screen/route and related existing tracker ID(s).
- Owner's requested change and approved scope.
- Files changed and shared consumers checked.
- Baseline/source SHA and review target.
- Focused checks passed; failed/untested cases and evidence type.
- Desktop result; real iPhone result if in scope.
- Commit, branch, PR, merged SHA and matching check links (or explicitly local-only).
- Upload/version/traffic receipt if applicable; activation approval if applicable.
- What changed, known limits, rollback/stop plan and next screen.
- Canonical tracker update status.

A private review note does not itself publish new tracker evidence. Never include synthetic account IDs, private messages or local planning in a public PR just because they appear in private handoffs.

## Rollback and stop conditions

For uncommitted preparation, restore only this screen's known diff while preserving all pre-existing work. For published changes, use a reviewed revert within approval. For hosted activation, retain the prior compatible version and obtain the exact rollback scope; no automatic database restore, security weakening or removal of required checks.

Stop dependent writes on isolation errors, duplicate/lost plays, false Saved receipts, auth outage or breached capacity limits. Preserve evidence and continue independent diagnosis. Do not invent a formula or mutate more data to work around a display issue.

## Prior acceptance that should not be repeated casually

Beverage unchanged-save passed on computer and by owner report on iPhone. Owner deliberately saved Solo 1 to 0 and restored 0 to 1, then confirmed refresh persistence; read-only audit/current-setting queries confirmed those saves. Cancel navigation passed; the exact saved-value checkpoint immediately after Cancel but before re-edit was not separately confirmed. Do not restore Solo again.

Historical games were read back with original rule versions. PR #11 later added a read-only seven-value saved-rule disclosure using the existing game snapshot. Do not rely on the older audit statement that the table is absent from current merged source. It may still be absent on an older hosted version.

Broad physical-phone, concurrency, mail/auth, recovery, capacity and final launch approval remain separate from a single screen's acceptance.

## Existing evidence and canonical records

- Canonical current tracker: https://github.com/Chappy1740/DiamondAlibi/blob/4790f19b7fec25971dfd9490675c3f56905dbdf6/src/data/project-tracker.ts
- Canonical current release guidance: https://github.com/Chappy1740/DiamondAlibi/blob/4790f19b7fec25971dfd9490675c3f56905dbdf6/RELEASE-READINESS.md
- PR #11: https://github.com/Chappy1740/DiamondAlibi/pull/11

## Route aliases and non-screens

/more/team and /more/seasons in the catch-all connected path redirect to /club; use the actual management panels rather than inventing duplicate screens.
/games/live redirects to connected /club/score except the supported sample path.
Explicit /more/profile and /more/settings route files have their own handoffs.
?sample=1, ?shell=1 and review history are distinct demo/shell states, not proof of connected behavior.
/auth/callback and /api/* are redirect/data handlers, not separately redesigned visual screens; their contracts stay covered by the relevant auth/feedback/status handoffs.
Shared header, profile menu, bottom navigation, globals.css, loading/error and 404 states are cross-screen contracts. Recheck consumers when shared code changes rather than redesigning all of them in one task.
