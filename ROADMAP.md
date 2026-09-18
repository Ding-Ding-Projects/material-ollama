# Roadmap

## Repository preservation closeout

- [x] Fetch all configured remotes and reconcile the primary `main` checkout.
- [x] Inventory linked checkouts, local branches, remote refs, and stashes.
- [x] Preserve every recoverable uncommitted or half-finished path found by
  the inventory. No such path was present in this pass.
- [x] Create and integrity-test the external repository archive before cleanup
  review.
- [x] Prove the default ref with `git ls-remote`.
- [x] Refresh `HANDOFF.md` with exact preservation, archive, cleanup, and
  remaining-work evidence.
- [x] Confirm that no linked checkout, non-default branch, or stash is a safe
  redundant cleanup candidate.

## Native Squirrel release candidate

- [ ] Complete a fresh native and Squirrel package build from an explicitly
  selected integrated source commit.
- [ ] Verify a new release and its full downloadable architecture-specific
  asset set.
- [ ] Keep Issue #1 open until its stated completion criteria are met.

## Public delivery and site boundary

- [ ] Deploy the corrected public site source and verify its served bytes.
- [ ] Verify the repository social-preview setting and served public metadata
  after a real release is available.

## Packaging, updater, and product evidence

- [ ] Build and publish the unsigned Squirrel.Windows installer set from the
  current candidate.
- [ ] Prove the unsigned updater ready-to-restart state from a built package.
- [ ] Complete the remaining desktop and landing-page feature inventory rows
  with implementation, documentation, localization, focused checks,
  built-artifact interaction, and real capture evidence.
- [ ] Refresh current built-artifact captures and resolve the design-parity
  inventory gaps with matching capture tuples and machine-readable evidence.
- [ ] Complete the upstream onboarding surfaces.
