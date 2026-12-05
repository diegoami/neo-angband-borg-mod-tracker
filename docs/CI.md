# Fork CI routing

Owner maintenance issue: [port29](https://github.com/diegoami/neo-angband-borg-mod-tracker/issues/29),
coordinated by [workspace9](https://github.com/diegoami/angband-workspace/issues/9).
This policy changes CI scheduling only. Engine dependency/carry, runtime,
assertions, seeds, caps, timeouts and upstream proposals are unchanged.

One automatic `ci` workflow runs on each PR update and default-master push.
Feature-branch pushes, issues and comments do not run it. Manual CI dispatch
runs full verification. Event/PR/ref concurrency cancels superseded automatic
runs; manual work uses a separate event group and is not interrupted by a PR.
Session/docs and privacy checks remain within that same workflow. Publishing,
Nexus and issue redirection remain disabled and untouched.

The stable final `verify` result requires successful classification, checks
and privacy. A full profile also requires successful exact-source compatibility;
a docs profile requires that expensive job to be skipped as selected. Missing
or inconsistent outputs, cancellation, failure or a skipped required job fail
the final result. Job summaries identify which profile actually executed.
There is no top-level path filter that can strand required checks.

| Changed inputs | Required checks |
| --- | --- |
| Explicit audited prose names; inert receipt `.md`, `.log`, `.exit`, `.txt` files immediately below a run directory | Session, routing controls, privacy, actual `docs-sync.test.ts` and `version-sync.test.ts` contracts |
| Source, tests, dependencies/lockfiles, patches, scripts, CI/workflows, JSON/data or executable fixtures anywhere, unknown paths, empty/unavailable/invalid diff | Full ordinary typecheck, four installed-package memory controls, all 1194 port tests with zero skips, grants/plugin currency, session/privacy/routing controls, exact-source compatibility |

The allowlist is intentionally narrow, not `docs/**`. `docs/README.md` is
read as settings data by the docs contract; `CHANGELOG.md` is read by the
version contract. Both contracts execute in the lightweight profile, and
broken defaults/version headers are rejected. Current runtime/test/tool file
reads were audited: executable/data files under documentation remain full,
including existing JSON receipts, Python controls and future fixture directories.
Inert run text/log/prose snapshots are not imported by those checks. New
unknown prose stays full until deliberately audited and allowlisted.

PR diffs use the immutable merge-base and head; default pushes use immutable
before/after commits. Renames include both old and new paths so moving code
to a documentation name cannot hide it. Failed Git reads, invalid endpoints, binary changes and file-type/mode
changes select full. A cumulative runtime/CI PR remains full after a later inert
receipt commit: a latest-commit shortcut could otherwise skip an unfinished
or superseded ancestor gate. No unverified receipt reuse is implemented.

The existing `notespot-source` workflow is reusable/manual-only. Automatic
CI calls it only for a relevant full profile, including workflow changes;
it no longer separately reacts to every PR. Direct manual invocation remains
available. This independent source-artifact compatibility receipt never
substitutes for the ordinary declared published-beta.3 gate.

Run `node --test tools/ci-profile-checks.mjs` for routing controls. They exercise
real Git diffs/merge bases/renames and CLI outputs, unknown/data fixtures,
trigger/concurrency negative controls, final-gate failure/cancellation paths,
and missing/skipped full-suite rejection. They are explicit Node controls
outside Vitest discovery; routing controls do not add or remove gameplay cases.

The current 1194 cases retain the earlier 1000 baseline (including armour curse classification)
and add fifty-six tactical backup, public-command, SR and declared-option controls, plus the spellbook throw guard (#64), race/class frame (#68), spell seam (#69), item-derived notice and home search (#61) and shop routing (#56, #58, #60) cases, the #75 review follow-ups and the store-phase home plan (#83) and the item-choice commands (#85), plus 24 danger-cache/HP invalidation and pre-escape retreat cases (#88/#89). The shared ordinary/source
full-suite guard rejects skipped or incomplete output. Historical run records
retain their original counts and dependency profiles; beta.3 upgrade task39
updates the source artifact recipe only from the engine producer's verified pin.

## API2.1 upstream import (2026-11-15)

The current ordinary profile uses matching published Core/SDK/content
1.23.0-beta.4. The separate exact-source job builds and verifies official engine
d27ed50f9e3b650a43cceda5a0c007d03cc321df with Node26.13.1/pnpm12.3.4, checks each
packed artifact hash, and forces the transitive SDK to the same exact artifact.
This replaces the old official06a beta.3 compatibility pin because current Borg
requires the API2.1 fields. The ordinary/source gates retain one shared full-suite
count with zero skips. Earlier version/count descriptions above are historical.

## Borg beta.6 release import (2026-11-16)

The required ordinary/exact-source full count is1275 (previous1265 plus ten
upstream ordinary regressions). The new birth/shopping smoke remains active.
The opt-in class experiment is registered only with BORG_SOAK=1, rather than
appearing as a skipped ordinary regression; the default suite does not start
the180-life soak. Matching beta.4 packages and exact-source engined27ed50f
remain unchanged. Release import does not adopt source fixes514–519.

The proposed Neo514–519 integration adds73 regressions and requires1348 passed
with zero skips in both ordinary and exact-source profiles. The engine tuple,
source pin and opt-in soak policy remain unchanged.

## Current integrated parity-and-books build

Owned PR113 lands1.4.0-beta.6.zoo.1 with all six parity corrections plus the
fifteen book regressions. The current full contract is1363 passed/75 files,
zero skips, in both ordinary and exact-source profiles. Required source
CI43860178921 passed at464a155; the master landingb9beb64 has the identical
tree. Runtime plugin and smoke receipts are in docs/PATCHES.md and checkpoint26.

## Upstream beta.6 follow-up merge

The merge of neostryder/neo-angband-mod-borg 6e092c6 adds the town-monster fear
regression and the mutation-pair suite. The full contract is now 1387 passed/75
files, zero skips, in both ordinary and exact-source profiles; the shared
validator in tools/ci-profile.mjs and its controls enforce that count. The 1363
count above remains the receipt for the earlier landing.
