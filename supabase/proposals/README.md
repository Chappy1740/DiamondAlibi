# Private saved alibis: proposed persistence

**Canonical-source reconciliation:** The already-applied ledger version is now
mirrored at `../migrations/20261209022811_personal_alibis.sql`, with the exact
approved bytes/hash below. Its historical proposal-only header is retained for
byte identity; the applied receipt is authoritative. The disposable SQL test
executes that canonical file after checking its SHA-256 and proposal equality.
The release policy includes only this verified addition to main's previous
migration tree. No database operation was repeated. See the current PR #117
receipt for final-head validation/review and readiness; no merge is authorized.

## Applied receipt — December 8, 2026 CT

The exact SQL hash below was applied **once** to the named project after required
CI and independent review passed on `2d081a2d3e6a922f47881be152225ee8c7bc4d83`.
The observed hosted ledger version is **`20261209022811`**, name
`personal_alibis`. Do not apply this proposal again. RLS is enabled/forced with
four owner-only policies; anonymous access/execute and owner reassignment are
denied; both invoker RPC bodies match the approved source. Columns, constraints,
indexes and grants were read back. Security advisors match the pre-change
baseline. [Full receipt](../../docs/screen-handoffs/19-personal-alibis.md#december-8--approved-migration-applied-and-verified).

The CLI could not initialize in the read-only home, so the provider-assigned
ledger version and this exact source hash are the mapping; no local migration
timestamp was invented. Canonical source reconciliation remains before reviewed
integration, without changing unrelated migration fingerprints. No merge,
production Worker deployment or hosted test-data write occurred. Phone and
cross-device behavior still need acceptance. Earlier unapplied/pending-approval
statements below describe the historical preparation and are superseded here.

**Security repair update:** Owner approved the scoped dependency repair and
instructed validation/review followed by application of the already-approved
SQL. Current audit reports zero findings; local functional/security checks pass.
Fresh candidate CI/review remains required. The exact SQL below is unchanged.
The CLI cannot initialize in the read-only home, so use the supported MCP
migration action and record its observed ledger version and exact SQL hash.
No local timestamp has been invented; no live application has occurred yet.

**December 8 approval update:** The owner approved applying the exact SQL hash
below to the named project after validation and review. Approval is retained;
do not ask for it again. The migration remains unapplied because PR #117's
required dependency audit failed and independent review remains unverified.
The [current receipt](../../docs/screen-handoffs/19-personal-alibis.md#december-8--exact-migration-approved-validation-blocked)
records the concrete separate dependency-repair decision and preserved scope.
Earlier approval-pending statements below are superseded only for that exact SQL.

## December 8, 2026 — current review target

Main was freshly verified as `2877e584eebf6f2bdd44a2af380bfba9fc694494`
(PR #114). The dashboard redesign, competition pages, profile menu, branding,
and alibi editor already exist there. A read-only metadata query against the
named project `twfyeoywjexxnhnluomv` found no `public.personal_alibis`,
`da_save_personal_alibi`, or `da_delete_personal_alibi`. No content was queried.
The earlier implementation and CI receipts below are historical evidence.

The exact database approval target remains [personal_alibis.sql](personal_alibis.sql),
SHA-256 `9e77612fecc7b1e81b5b0721837f7e741e9c002a8541bd78586af3a74d3a79cb`.
It adds one account-owned table, one owner/sort index, four owner-only RLS
policies, and two security-invoker functions. It does not alter scoring,
team/season data, authentication settings, services, or deployment bindings.
No SQL change or migration application has been made in this recovery pass.

Before application, separately approve this SQL for that project and the named
hosted synthetic acceptance scope. Then generate the canonical migration,
verify the exact SQL, apply once, check policies/column grants/function ACLs and
security advisors, and reconcile the existing migration release gate in its own
reviewed change. Never update the gate fingerprint merely to bypass unrelated
pending migrations. Draft PR #102 concerns a different migration and is excluded.
Two isolated synthetic accounts must demonstrate owner-only reads/writes,
reopen/edit/delete across devices, and stale-write rejection before acceptance.
No test account creation, email, production content access, or live write is
authorized by this proposal itself.

Recovery verification: current typecheck, personal/dashboard/navigation unit
checks, disposable SQL ownership/retry/conflict/delete/cascade suite, Chromium
editor workflow and Home checks, and Worker packaging passed locally. The
delete service now rejects revision zero before calling SQL, while allowing
the maximum saved integer revision for deletion. The existing browser workflow
can select WebKit and is added to the existing WebKit CI coverage. Local WebKit
launch is blocked by missing system libraries; no pass is claimed. Refer to the
current [screen receipt](../../docs/screen-handoffs/19-personal-alibis.md) and its
draft PR for final-head results. Physical iPhone, independently concurrent
database sessions, hosted behavior, backup recovery, and native device sharing
remain unverified. A browser fixture with two views is not a hosted concurrency
test. No dependency versions or lockfile changed.

The owner authorized the capability. Live schema application still requires review and approval of [the SQL proposal](personal_alibis.sql). It is intentionally outside the migrations directory and has not been applied.

One new table, `public.personal_alibis`, stores an account-owned UUID, optional title (80 characters), plain text (4,000 characters), one of the four existing categories, revision, last save command ID, and creation/update times. Ownership comes from the verified Supabase session and `auth.uid()`, never client input, nickname, team membership, captain status, or user metadata. Alibis have no game, team or season foreign keys. The account owner can reopen saved entries on another signed-in device.

RLS is enabled and forced. SELECT/INSERT/UPDATE/DELETE policies require the authenticated account to own the row; UPDATE has both USING and WITH CHECK. Column grants prevent ownership/ID reassignment. Two security-invoker RPCs with an empty search path implement revision-checked save/delete. Public and anonymous execution is revoked. Owner-indexed reads are paged, explicitly filtered by account. No service-role key, new service, auth configuration, Cloudflare binding or Access change is needed. Bio uses existing user metadata as plain profile text, never as authorization.

Saving generates a stable entry ID and command ID. An uncertain response retries the same payload and IDs. Concurrent edits return a conflict and preserve the draft for copying; refresh/reopen obtains the latest version. A repeated save does not add a second row. Delete requires an explicit second button and matching revision; repeated deletes succeed without disclosing whether another account owns the ID. Direct API writes are allowed only to the owner's rows; they retain ownership checks and constraints. RPC revisions protect the application editing flow, not a hostile account owner modifying their own entries directly.

Text is rendered by React as text, without HTML execution. No private browser-local persistence is added. Unsaved drafts disappear when leaving/reloading the page, which the UI states. Saved content is private from other app accounts and team members, but normal Supabase administration/backups can contain it. It is not end-to-end encrypted. Share invokes the device chooser only on an explicit click; Copy likewise requires a click. Sharing exports text, not a public alibi URL. Deletion removes the live row; existing platform backups follow the provider's retention. Deleting the Auth account cascades removal of its live alibis.

The editor stays usable for writing/generating/copying/sharing before schema setup. Saving is disabled until the table can be read, and it never reports persistence without a confirmed receipt. Community alibis and Alibi of the Week remain deferred.

Validation scope before live application: disposable SQL tests for both owners and anonymous roles, forged ownership, owner reassignment, save retries, stale revisions, delete retries, constraints and account deletion; focused service/UI tests; Supabase security advisors against the eventual migration. The current shell cannot install pinned dependencies because its configured proxy is unreachable. Dependency-backed validation ran in [GitHub Actions on source 39d7170](https://github.com/Chappy1740/DiamondAlibi/actions/runs/38443711324): typecheck, 66 unit checks, disposable alibi SQL/RLS, actual React editor/workflow and scorebook-mode tests, full connected scoring regression, Worker build and built Next.js page/mobile checks all passed. These are automated synthetic checks, not hosted owner acceptance; no local dependency-backed pass is claimed.

After approval: use `supabase migration new personal_alibis`, move the exact reviewed SQL into its generated file, validate the disposable tests, apply only that migration to project `twfyeoywjexxnhnluomv`, verify schema/policies/grants and advisors, then test two isolated synthetic accounts across devices. Do not inspect or mutate personal game records. Rollback should disable the UI first; retain/export only approved synthetic fixtures. Do not drop saved user content as a routine rollback.

Competition settings use the current command exactly as designed: named league defaults are fixed after creation; tournament defaults are likewise fixed once known. A previously unknown tournament HR default can be set, and all existing game overrides/corrections remain available with their required reasons. The new pages show these saved settings rather than offering unsupported edits. Renaming a saved competition or changing a known default would require a separately designed, audited command; no such live change is included.
