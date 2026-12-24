# Stéphane's dotfiles.

I use this to share my configuration between my machines. You're free to take or inspire yourself from the parts you want.

## Installation

```bash
cd $HOME
git clone --recurse-submodules https://github.com/onigoetz/dotfiles.git
cd dotfiles/install

# Install Dotfiles
./dotfiles.sh

# Install mise and the global tools from mise/config.toml
brew install mise
mise install

# Sane osx default
./.osx

# Install softwares
# I don't running the file directly, check the files you need from it
./install-osx.sh
```

To update later on, just run the sync again.

## Tools (mise)

Language runtimes and global CLI tools (Node, Java, pnpm, …) are managed by [mise](https://mise.jdx.dev).
The global config lives in `mise/config.toml`, symlinked to `~/.config/mise/config.toml`.

```bash
# Add or change a tool; this writes to mise/config.toml through the symlink, commit the change
mise use -g <tool>@<version>

# Install everything listed in the config (e.g. on a new machine)
mise install

# Upgrade tools within their requested versions, then remove versions no longer used
mise upgrade
mise prune
```

## Private config

Toss it into a file called `.extra` which you do not commit to this repo and just keep in your `~/`

I do something nice with my `PATH` there:

```shell
# PATH like a bawss
      PATH=/opt/local/bin
PATH=$PATH:/opt/local/sbin
PATH=$PATH:/bin
PATH=$PATH:~/.rvm/bin
PATH=$PATH:~/code/git-friendly
# ...

export PATH
```

## Installation - Fonts and themes

- https://github.com/tonsky/FiraCode

### Visual Studio Code

```json
{
    "editor.fontFamily": "'Fira Code', Menlo, Monaco, 'Courier New', monospace",
    "editor.fontLigatures": true,
    "terminal.integrated.shell.osx": "/usr/local/bin/zsh"
}
```