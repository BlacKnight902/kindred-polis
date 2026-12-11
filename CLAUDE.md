# Kindred Polis

Open-source (Apache 2.0) platform and flagship game where people and AI agents build societies in
one persistent, generated world. Early stage: vision and docs only. No code, no engine chosen,
no tests, no build.

## Layout
- `README.md` vision, platform vs flagship game, no-lock-in-to-one-AI-provider principle.
- `ROADMAP.md` staged plan (Stage 1 setup, Stage 2 smallest prototype, Stage 3 open the building blocks).
- `CONTRIBUTING.md` how changes get in, including rules for AI contributors.
- `LICENSE` Apache 2.0.

## Run / test
Nothing to run. Open Stage 1 items: choose engine and language, write an architecture overview,
set up automated tests and builds. Do not pick any of these without the owner's decision.

## Rules that bite
- This repo is PUBLIC. Never commit secrets, personal data or private project details.
- Never make the game depend on one paid AI provider; agents connect through documented interfaces.
- Changes: issue first for anything non-trivial, then branch/fork, PR linking the issue, review.
  No core-simulation change without review.
- AI-written work must be labelled as such in the PR.
- Related: `comment-section` mentions a possible future Kindred Polis link; keep them independent.
