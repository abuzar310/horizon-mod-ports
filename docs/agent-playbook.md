# Agent playbook

Twenty-two terms used when coding agents work on Horizon mod ports. Each has a plain meaning and a rule for this repo. The rules in [AGENTS.md](../AGENTS.md) come first. This page explains them and must not loosen them.

There are two parts:

- **Part 1, in the repo.** These are practices that live in files here. Any agent that reads the repo can follow them, with no setup.
- **Part 2, optional tools and settings.** These need configuration in a tool, an account or GitHub. Where this repo already has one, the term says so; everything else is not set up as of 2026-12-21. Treat them as options. Don't count them as checks that run unless you have seen them run.

---

## Part 1: in the repo

### Repo instructions

**Meaning.** The written rules an agent reads before it starts. Here they are `AGENTS.md`, `README.md`, `CONTRIBUTING.md` and each mod's README.

**Rule.**
- Read them first.
- When a rule is wrong or missing, propose a change to the file in the same commit as your work.
- Don't keep rules only in a chat or a session summary.

### Scoped rules

**Meaning.** Rules that apply to one part of the repo only. For example:
- **Each mod in `mods/`:** its README's limits and its pinned SDK.
- **`parked/`:** mods on hold; don't build them into releases.
- **`ci/`:** the pipeline check.

**Rule.**
- Put a scoped rule next to the code it covers (that folder's README or a short section in AGENTS.md), and link to it from `AGENTS.md`.
- A narrower rule may add detail. It may not loosen a root safeguard.

### Acceptance criteria

**Meaning.** The checkable conditions a task must meet, agreed before the work starts.

**Rule.**
- Write them in the brief or the task, each paired with how it will be checked: a command, a screenshot or a step in the running app.
- Example: "The minimap mod reads its settings file from the new format. Check: `cargo test` in that mod, then in the game."

### Definition of done

**Meaning.** The bar every task must clear, whatever it is about.

**Rule.**
- Done means all of these:
  - the acceptance criteria are met
  - each check is reported as passed, failed or not run
  - the docs are updated
  - the work is checkpointed.
- The full list is in AGENTS.md under "Before saying done".
- Say "not verified in the game" when that is the truth.

### Checkpoints / handoffs

**Meaning.** Saving the state of the work so another session, or the same one after compaction, can carry on without guessing.

**Rule.**
- Commit on your own branch, with a note listing:
  - what changed
  - the commands you ran and their results
  - decisions
  - what's left.
- Notes go in the commit message or `docs/agent-notes/<task>.md`.
- An automatic summary is not a checkpoint.

### Subagent roles / rules

**Meaning.** Helper agents started for one part of the job. The roles used here are:
- **builder:** one change on its own branch
- **reviewer:** reads the diff looking for faults
- **researcher:** reads only and reports back.

**Rule.**
- Give each one a brief: branch, which files it may touch, how to check its work, and what to report.
- Subagents don't merge, tag, or change SDK pins.
- Check what they report before repeating it as fact.

### Orchestrator

**Meaning.** The session that splits the work, writes the briefs, merges branches and runs the final checks.

**Rule.**
- The orchestrator owns:
  - merges into `main`
  - release tags
  - SDK pin changes
  - the final verification.
- It doesn't hand the final verification to a subagent.

### Skills / runbooks

**Meaning.** Step-by-step procedures for jobs that come back again and again. `CONTRIBUTING.md` (setup with the pinned SDK) is this repo's runbook. A "skill" is the same thing packaged for a specific agent tool.

**Rule.**
- Write the runbook as a doc in the repo first.
- Next candidate: "port a mod", step by step.
- Package it as a tool skill only if the owner asks (that is Part 2).

### Regression tests

**Meaning.** Tests that hold a fixed bug or an agreed behaviour in place, so it can't quietly come back.

**Rule.**
- Every fix comes with a `cargo test` in the mod's folder that fails before the fix, for logic that doesn't need the game.
- Never delete, skip or weaken a test to make a change pass.

### Smoke tests

**Meaning.** A quick end-to-end run of the main path, to see that nothing basic is broken.

**Rule.**
- Build and check the mod, load it in the game, use its main feature once.
- Report which smoke steps you couldn't do and why.

### Visual regression

**Meaning.** Comparing screenshots before and after a change to catch UI changes nobody meant to make.

**Rule.**
- For mods with screens, take before and after screenshots in the game.
- Look at the images yourself before saying the UI is right.

### Self-healing

**Meaning.** An agent reads a failing check, fixes the cause and runs the check again, without being asked.

**Rule.**
- Three attempts at the same failure at most. Then stop and report the failure with its output.
- Never "heal" by any of these:
  - skipping tests or loosening their checks
  - editing CI, hooks or tool settings
  - widening permissions
  - working around a refused action (a blocked host, a denied command)
- Report the refusal instead.

### Git worktrees

**Meaning.** Several working folders from one clone, each on its own branch, so parallel agents don't overwrite each other's files. This is plain git and needs no settings.

**Rule.**
- One worktree per parallel agent or branch.
- `target/` is per worktree; builds don't share it.
- Install the pinned `cargo-horizon-mod` once per pin, outside the repo.
- Remove the worktree once its branch is merged.

---

## Part 2: optional tools and settings

Each of these needs setup outside the repo's text files: in an agent tool, a model provider, GitHub or the owner's accounts.

### Model routing

**Meaning.** Choosing which AI model handles which kind of task. For example, a fast model for searching and a stronger one for design and review.

**Rule.**
- It is set in the agent tool's configuration, for example per agent definition, and is not configured here.
- If the owner sets it up, keep design decisions, anything touching user data or accounts, and the final review, on the strongest model.
- Whatever model did the work, the same definition of done applies.

### Compaction model routing

**Meaning.** Which model writes the summary when a long session's context is compacted. The summary can drop details.

**Rule.**
- It is set in the tool, if the tool offers it at all.
- Don't depend on the summary. Write a checkpoint (Part 1) before a long step, so the repo holds the facts.

### Hooks

**Meaning.** Commands that run automatically at set moments: git hooks before a commit, or agent-tool hooks before or after a tool call.

**Rule.**
- None are configured in this repo.
- Add or change one only when the owner asks, and review it like code, because it runs without anyone looking.
- A hook is never used to get around a check or a permission.

### CI gates

**Meaning.** Automated checks that must pass before a change is accepted.

**Rule.**
- `.github/workflows/build.yml` runs on pushes to `main`, on pull requests, on tags (publishing) and by hand.
- Not checked when this was written: whether branch protection requires it before merging.
- Run the AGENTS.md checks yourself.
- Don't change CI without the owner's go-ahead.

### Permission boundaries

**Meaning.** What an agent may do on its own and what needs a person's approval. These are enforced by the tool's permission settings and, in cloud sessions, the network allowlist.

**Rule.**
- **Without asking:** read files, build, check and test mods, push your own work branch.
- **Ask first:** push to `main`, tag a release, change SDK pins, force-push, delete branches, or change CI, hooks or settings (AGENTS.md safeguards).
- A denied action is an answer. Don't retry it another way.

### Evals

**Meaning.** A fixed set of tasks or inputs, scored the same way each time, used to compare agents, prompts or versions. The closest thing here is the CI matrix, which builds and checks every mod the same way.

**Rule.**
- There is no eval harness here.
- If you build one:
  - keep its inputs in the repo and made up (made-up save files and settings)
  - score the same way every run
  - compare before and after a change to a brief or to AGENTS.md.

### RSI

**Meaning.** Recursive self-improvement: an agent changing its own instructions, tools or prompts so that it does better next time.

**Rule.**
- An agent may propose edits to `AGENTS.md`, this playbook or `CONTRIBUTING.md`, as an ordinary diff for the owner to review.
- It never changes its own permissions, hooks, settings or CI to give itself more room.

### Factory

**Meaning.** Two meanings:
- Factory (factory.com) is a company whose coding agents, called "Droids", turn tickets into tested pull requests.
- More loosely, a "software factory" is a setup where many agents produce changes from a queue.

**Rule.**
- Neither is set up here.
- If either is used, it works under the same AGENTS.md:
  - its own branch per change
  - no deploys
  - each change still goes through review and the definition of done.

### Skydive

**Meaning.** OpenAI's agent that sees and controls a Mac desktop, by voice or chat. This comes from 2026 press coverage, not checked against OpenAI's own documentation. An unrelated business AI product shares the name.

**Rule.**
- It isn't part of this repo's workflow.
- It can reach things outside the repo (the game, GitHub releases, the browser). Don't use it for releases or account settings unless the owner is watching.
- Desktop clicks don't replace the checks in AGENTS.md.
