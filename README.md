<div align="center">

# <img src="assets/icon.png" alt="" width="40" align="absmiddle"> dotfiles

**A two-line, powerline-style prompt for Git Bash on Windows**

[![Git Bash](https://img.shields.io/badge/Git%20Bash-F05032?style=for-the-badge&logo=git&logoColor=white)](https://gitforwindows.org/)
[![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Nerd Fonts](https://img.shields.io/badge/Nerd%20Fonts-ready-7F5AF0?style=for-the-badge&logo=fontawesome&logoColor=white)](https://www.nerdfonts.com/)

<img src="assets/cover.png" alt="The name beside a terminal with the prompt's time, user@host, folder and git branch segments" width="820">

</div>

---

## ✨ What this is

| | Segment | What it shows |
|---|---|---|
| 🕒 | **Time** | When the prompt was drawn |
| 👤 | **User@host** | Who you are and on which machine |
| 📂 | **Folder** | The current directory's name, also in the window title |
| 🌿 | **Git branch** | Only inside a repository; the short hash on a detached HEAD |
| 🚀 | **Input line** | A second line, so long paths never squeeze your command |

---

## 📦 What it includes

| | Area | What it does |
|---|---|---|
| 📥 | `install.sh`, `uninstall.sh` | Add and remove the marked block in `~/.bashrc`; running the installer again refreshes the path |
| 🎨 | `bash/` | The prompt: `bashrc` is the loader (it skips itself if already loaded) and `prompt.sh` builds the icons, colours and layout on every command |
| 🧪 | `test/` | `install.sh` installs, loads and uninstalls the prompt in a throwaway `HOME` and checks each step |

---

## 🧭 How it works

- **Plain Bash**, with no frameworks. The one program the prompt runs is `git rev-parse`, to
  find the repo; the branch is then read straight from `.git/HEAD`, with no `git status` on
  every prompt.
- **One marked block in `~/.bashrc`.** The installer adds it and the uninstaller removes
  only that block; both can be run again at any time.
- **Icons from a [Nerd Font](https://www.nerdfonts.com/).** Without one,
  `export USE_NERD_FONTS=false` above the block falls back to plain icons.
- **Colours, icons and segments** are all in `bash/prompt.sh`.

---

## ⚙️ Configuration

| | Setting | What it does |
|---|---|---|
| 🔤 | `USE_NERD_FONTS` | `true` by default. Set `USE_NERD_FONTS=false` above the block in `~/.bashrc` for plain icons |
| 🪟 | Git Bash | The shell the prompt is made for |
| 🅰️ | A [Nerd Font](https://www.nerdfonts.com/) | Needed for the arrow and branch icons unless `USE_NERD_FONTS=false` |

---

## 🚀 Getting started

```bash
git clone https://github.com/moilolon/dotfiles.git
cd dotfiles
bash install.sh     # bash uninstall.sh removes it
```

Then restart Git Bash.

---

<div align="center">
<sub><a href="https://moilolon.com">moilolon.com</a> · <a href="https://github.com/moilolon">@moilolon</a></sub>
</div>
