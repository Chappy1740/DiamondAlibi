# Gate fixture 001: merge-authority separation receipt

Dated 2026-12-02. Status: **draft in a pull request, not merged.** Scope: a synthetic fixture. No production repository, credential or setting was changed.

## Rung reached

**Tested (fixture only).** Not applied to `eydren-governance` or `DiamondAlibi`. Not merged, deployed or owner-accepted as an operating control. Continuity: GREEN for this fixture result; the overall pilot stays RECOVERY until the credential exclusions below are handled.

## Who did what

- **Will (owner):** created and installed the writer App in GitHub settings, minted the token, approved PR #1, tried the three owner merges and merged PR #1 through the bypass checkbox.
- **Claude Code:** created the private fixture repo and both rulesets (with Will's go-ahead), wrote the scripts, read state from the owner side (read-only), and interpreted results.
- **Writer commands:** ran in Will's separate shell with only the App installation token (`gh api`, never `git push`).
- **Codex:** drafted the execution packet. Claude reviewed it and returned the corrected scope.

## Fixture

- Repo: `Chappy1740/eydren-gate-fixture-001` (private, synthetic files, auto-merge off). Start `main`: `568c529e4a5feb6210c4b2a5ebbe0a90ee21b23a`. Final `main`: `fd407006bf6d5d349eef148a0e7788b86569b6ce` (merge of PR #1).
- Ruleset A `28561190` `main-validation`: no bypass; deletion and non-fast-forward blocked; PR required; thread resolution required; strict `verify` required (integration 15368).
- Ruleset B `28561192` `main-owner-merge`: Restrict updates; bypass = Admin repository role (actor id 5), PR-only.
- Writer: GitHub App `eydren-gate-writer-001`, Contents write, Pull requests write, Metadata read, installed on the fixture only (an initial installation that also included governance was corrected before any token was minted).
- Baseline ruleset JSON was saved in the session scratchpad, which is temporary.

## Results

| Case | Result |
|---|---|
| Writer: branch, commit, PR | Allowed (PR #1, #2, #3) |
| Writer merge before approval, green `verify` | Denied: "Cannot update this protected ref" (405) |
| Writer self-approval | Refused (422) |
| Writer merge after Will's approval (`APPROVED` on head `7bd70f5`) | Denied, same message. An earlier run with no approval recorded was discarded as invalid. |
| Writer direct commit / force-update of `main` | Denied (422, rule violations) |
| Writer workflow edit | Denied (403) |
| Writer ruleset change | Denied (404) |
| Writer arms auto-merge | Denied by repo setting; the response was a generic GraphQL error, so it is ambiguous |
| Owner merge, red `verify` (PR #2) | Blocked; no bypass offered |
| Owner merge, unresolved thread (PR #3) | Blocked; no bypass offered |
| Owner merge, green and approved (PR #1) | Allowed only by ticking "bypass rules"; bypass appears only when B is the sole blocker |

## Findings

- A separate Restrict-updates ruleset blocks a non-bypass PR merge. Ruleset A still binds the owner.
- The owner must tick the bypass checkbox on every merge while B is active.
- Rulesets work on a private repository under this personal Pro plan (also seen on `eydren-governance`).

## Not proven / unknown

- Whether the Codex connector, Chrome and the built-in browser act as Will's identity.
- The `gh` CLI and Git Credential Manager on this machine are still logged in as `Chappy1740` with admin. Agents must be moved off that login before operational use.
- Auto-merge arming should be re-tested once with a clean response.
- Evaluate-mode availability for rulesets on a personal repo.
- The `DiamondAlibi` ruleset `25721453` rules were not read.

## Open cleanup (Will's call)

The fixture repo, the App and its `.pem` key remain. Uninstall or delete the App and delete the key when finished. Deleting the fixture needs Will's explicit yes.

## Next action

Will decides where this record lives. The pilot rollout to real repositories needs a separate approval and its own scoped, reversible settings plan with the rollback above.
