# AGENTS.md

Rules for coding agents working in this repo. They add to the rules that are already here and never loosen them:

- `README.md`: layout and build.
- `CONTRIBUTING.md`: setup with the pinned SDK, ways to help and how to submit.
- Each mod's `README.md` in `mods/`, with its limits.

Words such as orchestrator, checkpoint and definition of done are explained in [docs/agent-playbook.md](docs/agent-playbook.md). The playbook also says which practices need a tool or setting that this repo doesn't have yet.

## Build and test

Found in `README.md`, `CONTRIBUTING.md` and `.github/workflows/build.yml`. None of these was run when this file was written (2026-12-21), so each is **not verified** until someone runs it and notes the result.

In a mod folder (`mods/<id>/`), with `cargo-horizon-mod` from the SDK commit the mod pins (CONTRIBUTING):

| What | Command |
|---|---|
| Build the mod | `cargo horizon-mod build --wasm` |
| Check the package | `cargo horizon-mod check target/horizon-mod/<id>.hmod` |
| Tests | `cargo test` |

- CI (`.github/workflows/build.yml`) builds, checks and tests every mod on pushes to `main` and on pull requests, and **publishes packages for tags** matching `*-v*`.

## Safeguards

- **Tags publish.** Never create or push a `*-v*` tag; that releases a package.
- **Licences.** A port must respect the original mod's licence and credit it in the mod's README.
- **SDK pins.** Each mod pins a Horizon commit in its `Cargo.toml`. Change a pin only as its own task, and rebuild and test that mod.
- **Secrets.** This repo is public. Never commit tokens.
- **Ask the owner first** before you:
  - create or push a release tag
  - change a mod's SDK pin
  - push to `main` or merge into it
  - deploy, or change hosting settings, environment variables or domains
  - change CI, hooks or tool settings
  - force-push or delete a branch.

## Delegating

- **Delegate** independent work that touches different files and can be checked on its own, such as:
  - one mod per helper: mods in `mods/` are independent
  - tests for an existing mod
  - research while you build.
- **Brief each helper:** its branch, the files it may touch, the commands to run, and what to report.
- **Review:** have a second agent review the diff of anything that touches `ci/`, SDK pins or a mod's file formats.
- **Do it yourself** when the job is:
  - a small fix or a lookup
  - `ci/` and anything shared by all mods
  - the final check of a claim you are about to make.

## Checkpoints (before compaction, a handoff, or a long step)

1. Commit the working state on your own branch (never `main`). The message says what works and what doesn't. Push when the session allows it.
2. Write down:
   - what changed
   - the commands you ran and their results
   - decisions and the reasons for them
   - what's left and any open questions.

   Put the note in the commit message, or in `docs/agent-notes/<task>.md` if it needs more than a few lines.
3. Keep scratch output (`target/` output, game logs) out of git. Say where it is if the next session needs it.

## Before saying "done"

- Run the checks that cover what you changed. Report each one as passed, failed (with the output) or not run (with the reason). A check you couldn't run is "not verified", never "passed".
- **A mod:** build, check and `cargo test` in that mod's folder.
- **In the game:** loaded and tried, or "not verified in the game".
- The mod's README updated, including its Limits section.
- Read your own diff as a reviewer would. Make sure no secret, `.env` file, private data or scratch output is staged.
- Update any docs the change makes wrong: the mod's `README.md`, `README.md`, `CONTRIBUTING.md`.
