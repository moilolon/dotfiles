# dotfiles — Project Memory

A two-line prompt for Git Bash on Windows, installed as one marked block in `~/.bashrc` by
`install.sh`.

`README.md` is the cover for visitors, laid out like every moilolon repo: *What this is*, *How
it works*, *Getting started* and the shared footer, with no folder tree, long code or roadmap.
The details below are for Claude. `docs/plan.md` is the build plan: ground rules, shape, how a phase is proven and merged,
spikes and phases (`.claude/rules/orchestration.md` has the roles and the process).

## Structure

- `install.sh` / `uninstall.sh` add and remove the block between `# >>> moilolon/dotfiles >>>`
  and `# <<< moilolon/dotfiles <<<` in `~/.bashrc`; both are idempotent.
- `bash/bashrc` is the loader (guards against double loading); `bash/prompt.sh` is the prompt:
  icons (`DIR_ICON`, `USER_ICON`, `PROMPT_SYMBOL`, `GIT_ICON`, `ARROW`), colours (`BG_*`,
  `ARR*`, 256-colour palette) and the layout in `build_ps1()`.
- `assets/draw-images.ps1` (`powershell -NoProfile -File assets/draw-images.ps1`) draws, from
  shapes, the README cover (`cover.png`), the icon (`icon.png`, also the project's icon in
  Orca) and the GitHub social preview (`social-preview.png`, uploaded by hand in Settings) in the colours of `bash/prompt.sh`;
  redraw it when the prompt changes.
- `test/install.sh` (`bash test/install.sh`) installs, loads and uninstalls the prompt in a
  throwaway `HOME` and checks each step. `.github/workflows/checks.yml` (job `checks`) runs it
  with ShellCheck on every pull request, on `windows-latest` with Git Bash, the shell the prompt
  is for. A new script goes into its ShellCheck line.

## Git

The full workflow (commits, branches and pull requests) is in `.claude/rules/git-workflow.md`.

- **`gh`:** always as `GH_TOKEN=$(gh auth token --user moilolon) gh …`, command by command. gh's
  active account is the work one, which must not act on this repo; do not switch it. `git`
  already uses `moilolon` through the `includeIf` of `C:/Developer/PERSONAL/`.
