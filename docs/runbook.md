# Runbook

## First Local Setup

- [ ] Read `README.md` and `docs/project-map.md`.
- [ ] Decide what local environment you want to use on this machine.
- [ ] Fill in the real setup steps inside `scripts/setup_local.sh`.
- [ ] Run `./scripts/setup_local.sh`.
- [ ] Record any machine-specific decisions in `docs/decisions.md`.

## Local Smoke Test

- [ ] Pick the smallest local check that can tell you whether the workflow still basically works.
- [ ] Fill in the real smoke test steps inside `scripts/smoke_mlx.sh`.
- [ ] Run `./scripts/smoke_mlx.sh`.
- [ ] Append the result to `notes/experiment-log.md`.

## Promote A Lab Result Into A Clean Candidate

- [ ] Pick the experiment entry that is worth carrying forward.
- [ ] Distill the exact files, notes, and evidence that should move forward.
- [ ] Fill in the real packaging steps inside `scripts/package_candidate.sh`.
- [ ] Run `./scripts/package_candidate.sh`.
- [ ] Copy the packaged candidate into the clean submission fork.
- [ ] Open the PR from the clean fork, not from this lab repo.
