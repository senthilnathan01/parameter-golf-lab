# parameter-golf-lab

This repo is the working lab for the OpenAI parameter-golf challenge. It is for fast experiments, rough notes, lightweight scripts, candidate packaging, and collaboration.

This repo is not the clean submission repo. The clean submission repo should stay a close fork of `openai/parameter-golf` and only receive distilled, reviewable candidate changes from this lab.

## How The Two Repos Relate

- Use this lab repo to explore ideas, log experiments, and package promising results.
- Use the clean fork to prepare upstream-facing changes with a small, understandable diff.
- Move only the best candidate material from this repo into the clean fork.

## Daily Workflow

1. Capture the next idea in `notes/ideas.md`.
2. Run or plan the cheapest useful experiment and log it in `notes/experiment-log.md`.
3. Distill anything promising into `runs/` or `candidates/`.
4. Package the best result for transfer into the clean fork.

## Repo Map

- `docs/`: project map, runbook, and decisions.
- `scripts/`: simple helper script placeholders for local setup, smoke tests, packaging, and note sync.
- `runs/`: local experiment outputs you may want to keep around.
- `candidates/`: packaged results that are ready to move into the clean fork.
- `notes/`: idea capture and append-only experiment log.

Start with [docs/runbook.md](docs/runbook.md) if you want the shortest path to the next useful step.
