# Project Map

## Top-Level Folders

### `docs/`
Short reference docs for how this lab repo works. Keep these current when the workflow or structure changes.

### `scripts/`
Small shell entry points for repeatable tasks. Start simple here before building any heavier automation.

### `runs/`
A holding area for experiment outputs or artifacts worth keeping during active research. Treat it as lab storage, not polished deliverables.

### `candidates/`
Packaged material that looks promising enough to move into the clean submission fork. Keep this focused on handoff-ready outputs.

### `notes/`
The lightweight paper trail for ideas and experiment outcomes. This should make it obvious what was tried and what to do next.

## Intended Flow

1. Capture a possible approach in `notes/ideas.md`.
2. Run the cheapest useful test and append the outcome to `notes/experiment-log.md`.
3. Package anything promising into `candidates/` with help from `scripts/package_candidate.sh`.
4. Move the distilled candidate into the clean fork and open the upstream-facing PR there.
