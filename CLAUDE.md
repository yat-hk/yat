# YAT

## 🌍 This repository is PUBLIC

`yat-hk/yat` is world-readable. Everything committed here — code, comments,
file names, commit messages — is published the moment it is pushed, and cannot
be recalled. Force-pushing does not remove it, and the repo now has tags and
clones that a delete-and-recreate would break.

Two rules follow:

1. **Stage explicit paths. Never `git add -A` or `git add .`.** A bulk add is
   how private files have reached this repo before.
2. **Private material does not live here.** No website source, no runbook, no
   release tooling, no launch drafts, no backlog. Those belong in the sibling
   private checkouts (`../yat-ops`, `../yat-site`). A `pre-push` hook refuses
   any commit whose tree carries known private paths — but git does not clone
   hooks, so a fresh checkout has none until it is restored from
   `../yat-ops/pre-push.hook`.

## Branches

`work` is the local working branch and is never pushed. Commit there freely.
Published history is `main`, which only ever gains commits — one squashed
commit per milestone, made by `../yat-ops/milestone "what this milestone is"`.
Do not push `work`, and do not force-push `main`.

See `AGENTS.md` for the agent guide and repo map.
Pack development: `skills/pack-developer/SKILL.md`.
