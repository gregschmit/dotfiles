# My Home Directory Dotfiles

This is my personal collection of dotfiles (and some miscellaneous files).

I don't include secrets, such as `.ssh` and `.gnupg`, because a lot of that is required to clone
this repo anyway, and it would make this little project harder to share. My git config is here,
though, with my name, email, and public signing key (see below).

Feel free to fork this repo and use for your own dotfiles.

## What gets installed

- Shell config for zsh and bash, with shared environment and aliases in `.commonenv` and
  `.commonrc`. Each shell also loads `~/.localenv`, if it exists. That file is not in the repo,
  so it holds the settings of one computer.
- Config for Vim, tmux, Alacritty, and mise.
- Git config: `.gitconfig`, plus `allowed_signers` and a global `ignore` in `.config/git`. The
  first two have my identity; change them first.
- Agent setup for Claude Code, Codex, and Antigravity: shared instructions in `.agents/AGENTS.md`,
  skills in `.agents/skills`, and Claude Code settings.
- Scripts in `.local/bin`, such as `pantheon`, a terminal UI that runs coding agents as a team.

For the details, look inside [`src/`](src). Its layout mirrors your home directory.

`dotfiles install` symlinks each top-level entry in `src/` into your home directory, after it
deletes (`rm -rf`) what is there. Some directories, such as `~/.config` and `~/.claude`, stay real
directories, and it symlinks their entries one at a time, so other files there stay.

It also installs the tools:

- [mise](https://mise.jdx.dev) installs every command-line tool, such as Node, Rust, Go, uv, and
  the agent CLIs. The list is in [`src/.config/mise/config.toml`](src/.config/mise/config.toml).
- With `gui`, it installs the GUI apps from their vendors: Alacritty, Chrome, Herdr, T3 Code, and
  VS Code.

## Installation

On a new computer with macOS, Debian, Ubuntu, or Fedora, run:

```sh
curl -fsSL https://raw.githubusercontent.com/gregschmit/dotfiles/master/bootstrap | sh
```

If the computer has no curl, use `wget -qO-` in place of `curl -fsSL`.

[`bootstrap`](bootstrap) asks before each choice, and it is safe to run again. It does these steps:

1. It installs what the dotfiles need, from the system's packages.
2. It makes an SSH key. First it asks if the computer's name is right, because the key carries
   that name.
3. It clones this repo to `~/git/dotfiles`.
4. It offers to add the key to `allowed_signers`, so that git trusts the commits that this
   computer signs.
5. It runs `dotfiles install`, with the GUI apps if you want them.

If you're not me, fork this repo and make these changes before you run your fork's `bootstrap`:

- Set `REPO` in `bootstrap`, and the URL above, to your fork.
- Change `src/.gitconfig` and `src/.config/git/allowed_signers` to match your setup (name, email,
  signing key), or delete them. Until you do, `dotfiles install` stops before it changes anything.
- Change the tools in `src/.config/mise/config.toml`, and `GITLAB_HOST` in `dotfiles`, to match
  your setup.

> [!WARNING]
> `dotfiles install` deletes (`rm -rf`) each existing file or directory it replaces, including all
> of `~/.agents` and your Claude Code skills in `~/.claude/skills`. Back up anything you want to
> keep first, or take pieces one at a time (see below).

## Usage

The install puts `dotfiles` on your `PATH`. Each command is safe to run again.

| Command                | What it does                                                 |
| ---------------------- | ------------------------------------------------------------ |
| `dotfiles install`     | Links the dotfiles and installs the tools that are missing.  |
| `dotfiles install gui` | The same, and the GUI apps that are missing.                 |
| `dotfiles update`      | Pulls this repo, links the dotfiles, and upgrades the tools. |
| `dotfiles upgrade`     | The same as `update`.                                        |
| `dotfiles update auto` | Updates if the repo has new commits, or if a day has passed. |
| `dotfiles auth`        | Signs in to each tool that is not signed in.                 |
| `dotfiles auth check`  | Shows which tools are signed in.                             |

`install` and `update` never ask for input. They end with a warning if a tool is not signed in.
The tools with a sign-in are gh, glab, Claude Code, Codex, and Antigravity. If the pull fails,
`update` still upgrades the tools, and it ends with a warning about the pull.

The environment keeps itself up to date. At a prompt, at most once every 30 minutes, the shell
starts `dotfiles update auto` in the background. The next prompt shows the result in one line:
no update was needed, an update is running, or how the update ended. The update's output is in
`~/.local/state/dotfiles/update.log`. To check now, run `dotfiles update auto` in a terminal. To
make the next check update, delete `~/.local/state/dotfiles`. To turn all of this off on one
computer, put `export DOTFILES_AUTO_UPDATE=0` in `~/.localenv`.

Each line that `dotfiles` prints itself starts with `dotfiles:`, to tell it from the output of
the tools.

## Taking pieces one at a time

Symlink or copy single files instead of running `dotfiles install`. Symlinks follow the repo when
you pull; copies do not.

```sh
D=~/git/dotfiles/src  # where you cloned the repo
ln -s $D/.vimrc ~/
ln -s $D/.local/bin/shortcode ~/.local/bin/
ln -s $D/.agents/skills/git-forge ~/.claude/skills/
```
