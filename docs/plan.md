# Build plan

How this repo gets built when a request is too large for one pull request: what each phase
delivers, what it leaves out, where its files live, how it is proven, and what has to be answered
first. This file describes the current plan only; when the plan changes, the text changes with
it. What is built is what `main` holds; this file is the plan for the rest.

## 1. Ground rules

1. The repo writes one marked block in `~/.bashrc` and nothing else of the home folder;
   `install.sh` and `uninstall.sh` stay idempotent.
2. Bash only, for Git Bash on Windows. The one thing it asks for is a Nerd Font for its icons,
   and `USE_NERD_FONTS=false` falls back to plain ones (`README.md`).
3. Git as `.claude/rules/git-workflow.md` says.

## 2. What the environment allows

A phase that finds one of these facts wrong, or a new one, corrects this list in its pull request.

- The prompt runs in Git Bash on Windows, and the checks run on `windows-latest` with Git Bash
  for that reason.
- `~/.bashrc` belongs to whoever installs this: everything outside the marked block is theirs.
- Whether the icons show depends on the font of the terminal, which the repo cannot check: a
  capture taken with a Nerd Font says nothing about the plain fallback, and the other way round.

## 3. Shape

Where everything is: `CLAUDE.md`, *Structure*. A phase that adds a script adds it under `bash/`,
its line in the loader (`bash/bashrc`) and its name in the ShellCheck line of `checks.yml`. The
prompt is one file: a phase that rewrites `build_ps1()` in `bash/prompt.sh` says so in its
**Files** and runs alone, and redraws the images if the look changes.

## 4. How a phase is proven and merged

The roles, what a phase is and what waits for the owner are in `.claude/rules/orchestration.md`.
In this repo:

- **Checks:** the job `checks` (`test/install.sh` and ShellCheck).
- **Proof:** a capture of the prompt in a real Git Bash, inside a repository and outside one,
  with a Nerd Font and with `USE_NERD_FONTS=false` when the phase touches the icons, looked at
  by whoever took it.
- **Waits for the owner:** nothing beyond the common rule.

## 5. Spikes

A spike delivers yes or no with the proof, and what changes if the answer is no. Spike code is
thrown away; an answered spike moves to the second table with what follows from it.

### Open

| Id | Question | Before | If no |
| --- | --- | --- | --- |

None is open.

### Answered

| Id | Question | Answer | What follows |
| --- | --- | --- | --- |

None yet.

## 6. Phases

No phase is planned. A request too large for one pull request becomes phases here first.

## 7. Task graph

No task is planned. A plan's phases go here as a graph, with the waves that run in parallel and
what each one waits for from the owner.
