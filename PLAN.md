# Port-repair session plan

1. Read checkpoint26, current canonical issues and open PR/task claims before
   selecting work. Reconcile source/consumer state first. Broad upstream review
   is a weekly manual batch or owner request; use targeted reads for active
   blockers, duplicates and closure evidence. Do not run an unaudited watcher
   or routinely poll/fetch borg-rs; it reports directly on the C source board.
2. Keep the declared verified package/backport baseline. Source24/25 content
   discovery and the noteSpot delivery are resolved history, not a fresh pending
   queue; current issues/checkpoint retain authority. Source2's weapon-value/HOME
   leaf and source48 armour data/value/HOME leaf are integrated. Source51 corrects
   its known-negative-flag curse predicate. Source50 restores tactical equip/SR
   availability with the original C quirks and explicit public-API limits.
   Upstream74/78 light and armour corrections are accepted and incorporated through
   a10655c3; upstream PR79 tactical/SR is accepted (6ddc488) and incorporated with
   Borg beta.5 through 7501a78c. Source closure follows
   the reconciliation checks recorded on checkpoint26, independently of consumers. Timing35 needs a repeated normal failure
   and a specifically authorised slow-case diagnosis, not reflex full reruns or
   a timeout increase. Current scoped assignments come from the checkpoint.
3. For a port defect, compare C4.2.6/current C and the TypeScript implementation.
   Restore a proved omission using available declared APIs. A C defect copied
   faithfully belongs in the engine/C fork; do not silently change parity
   or take over C-fix translation. Mandos owns those TS translations; this
   tracker fixes omissions against the explicitly pinned C baseline.
4. Keep one owner issue and one isolated repair branch from pristine
   upstream/master. Existing proposal branches63–66 and Mandos-side carry
   receipts remain linked history. Do not rewrite their published commits.
5. Reproduce a legal natural/synthetic scenario, retain controls, then show
   fail-before/pass-after on the declared engine/content/SDK. Relevant skipped
   tests are not a pass. Attribute baseline failures instead of changing
   assertions or seeds. Record full-gate limits and plugin currency honestly.
6. Offer the confirmed port fix upstream through a topic branch in this fork,
   excluding our bootstrap docs and Mandos-only strategy/product changes.
   `upstream-master` is a full mirror of neostryder/neo-angband-mod-borg
   master, moved only by fast-forward to upstream (never a merge, commit or
   force-push of ours). Every upstream-candidate topic starts from it and opens
   its PR against it, never merged here. The PR body pins the topic commit(s)
   and carries a copy-paste recipe for opening the same PR upstream
   (cherry-pick or commit `.patch`, `pnpm verify`, `gh pr create --repo
   neostryder/neo-angband-mod-borg`). The fork integration is a separate PR
   to master that merges the same topic plus any fork-only CI contract.
7. Link the source correction to a distinct Mandos consumer issue. This
   session updates source resolution/proposal evidence; the Mandos session
   pulls/adopts it, rebuilds and verifies downstream before closing its issue
   as fixed. Keep a locally carried consumer open while upstream delivery is
   missing. Do not edit/deploy the Mandos checkout from this port session.

8. Current fork runtime is 1.4.0-beta.6.zoo.1, landed by owned PR113 at
   b9beb64ddc535326079feef9a43cfbde031a7531. It includes all six Neo514–519
   parity corrections AND carried-book value509. Its landing tree exactly
   matches validated source464a1555ca73cf662b522f020152faa9d1a2d465.
   Keep upstream-master pristine at the vendor base6e092c6 (fast-forwarded from
   the beta.6 release 622b2ba on 2026-12-04); upstream mod
   PR113 and116–121 remain separate pending reviews, not missing fork fixes.
   Published beta.4 packages and source engined27ed50f remain unchanged.
   Owned PR116 (merge75c5239) normally merged upstream6e092c6 into master:
   the town-monster fear fix, the mutation-pair suite and dependency bumps; the
   fork runtime version and carried corrections are unchanged. Required
   ordinary/exact-source checks now pass1387 tests/75 files without skips (the
   earlier landing receipt was1363), and Zoo smoke43861787363 passes18/18 on
   the pre-merge landing. Zoo issue137 owns the next SMALL90
   proposal under RULES14; no direct1800 dispatch or implicit tier approval.

9. Update issue/checkpoint at merge/stop. No new gameplay features, local lab
   deployments or engine/C fixes in this port workspace.
