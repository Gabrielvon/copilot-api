# AGENTS.md

This repository is fork-governed.

## Remote write policy
- Never directly commit, push, open PRs, or merge against `upstream` (`https://github.com/yuegongzi/copilot-api`).
- All mutable git and GitHub actions for this repository must target `origin` (`https://github.com/Gabrielvon/copilot-api`).
- Treat `upstream` as a read-only fetch source.

## Local execution guardrails
- Do not check out, reset, clean, rewrite, or otherwise mutate the parked dirty root `master` checkout as part of sync or landing workflows.
- Perform branch sync, governance edits, and landing work only from clean temporary branches/worktrees.
- Do not make unrelated code or documentation changes outside the requested workflow.
