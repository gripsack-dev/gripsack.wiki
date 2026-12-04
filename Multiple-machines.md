# Multiple machines

One dotfiles repository can serve every machine you have: a work laptop, a virtual machine that is rebuilt every week, the computers at home. They are mostly the same and slightly different. This page is the full guide. The short version is [Several machines](https://gripsack.dev/start.html#several-machines) on the website, and the keys are in the [reference](https://gripsack.dev/reference.html#layers).

> Written for Gripsack 0.7, which is in development. The design is the machines specification in [#517](https://github.com/gripsack-dev/gripsack/pull/517), accepted by the owner on 2026-12-04 (decisions D-0015 to D-0021). Everything below is illustrative: it is nobody's real repository, and the names, hosts and addresses are invented.

## The idea

1. **A machine is an environment you apply.** There is no machines table, no second file and no condition. `[environments.NAME]` is already the place for "what NAME has on top of the default".
2. **Environments stack as layers.** `extends = ["work", "wsl"]` says which other environments an environment includes. The order is the default, then the list as written, then the environment itself. A later layer wins by key. Layers add or replace and never remove.
3. **`home.NAME/` is laid over `home/`.** A file at the same path replaces the one in `home/` and keeps the mode that `[files]` gives the destination.
4. **You name the environment once.** `grip apply NAME`, and a plain `grip apply` stays on it. `grip apply default` goes back. Gripsack never looks at the machine to decide.
5. **One lock serves every machine.** A mirror may change where a download comes from, and never what it is.
6. **Secrets stay outside.** A hook of a layer asks `age`, `sops`, `pass` or a vault.

## A worked example

Three machines: a work laptop under WSL, a work VM that is rebuilt every week, and a desktop at home, also under WSL.

```text
~/dotfiles
├── gripsack.toml
├── gripsack.lock                     one lock, for every machine
├── install.sh                        sets up a new machine
├── hooks
│   └── work-secrets.sh
├── windows
│   └── wezterm.lua
├── home                              every machine
│   ├── .bashrc                       a block; ends by sourcing ~/.config/shell/rc.d/*.sh
│   └── .config
│       ├── git
│       │   └── config                has: [include] path = identity
│       ├── nvim
│       └── tmux
│           └── tmux.conf
├── home.work                         the laptop and the VM
│   └── .config
│       ├── git
│       │   └── identity              the work name and address
│       ├── shell
│       │   └── rc.d
│       │       └── 50-work.sh
│       └── uv
│           └── uv.toml               the company's package index
├── home.vm                           the VM only
│   └── .config
│       ├── shell
│       │   └── rc.d
│       │       └── 90-vm.sh          one-line differences
│       └── tmux
│           └── tmux.conf             a whole file that differs: replaces home/'s
└── home.personal
    └── .config
        └── git
            └── identity              the personal name and address
```

```toml
# gripsack.toml
[tools]                               # the default: what every machine has
ripgrep = "github:BurntSushi/ripgrep"
nvim    = "github:neovim/neovim"
tmux    = "conda:tmux"
uv      = "github:astral-sh/uv"

[files]
"~/.config/git/config" = "copy"       # the mode is written once, for every machine
"~/.bashrc"            = "block"

[environments.work.env]               # a layer: what both work machines add
HTTPS_PROXY = "http://proxy.corp.example:3128"

[environments.work.mirrors]           # downloads come from the company mirror
"https://github.com/"         = "https://artifactory.corp.example/github/"
"https://conda.anaconda.org/" = "https://artifactory.corp.example/conda/"

[environments.work.hooks]
secrets = "hooks/work-secrets.sh"     # asks the vault and writes ~/.netrc itself

[environments.wsl.files]              # a layer: machines with a Windows side
"/mnt/c/Users/me/.wezterm.lua" = { copy = "windows/wezterm.lua" }

[environments.personal.tools]         # a layer: the machines at home
ffmpeg = "conda:ffmpeg"

[environments.laptop]                 # the work laptop
extends = ["work", "wsl"]

[environments.vm]                     # rebuilt every week
extends = ["work"]

[environments.vm.env]
TMPDIR = "/scratch/tmp"

[environments.desktop]                # at home
extends = ["personal", "wsl"]
```

```sh
grip apply laptop      # on the laptop, once
grip apply             # later, on the laptop: still laptop
grip plan vm           # on the laptop: what the VM would get
```

`work`, `wsl` and `personal` are layers that are shared. `laptop`, `vm` and `desktop` are machines. To Gripsack they are all environments, and the only difference is which name you apply.

## Layers

**The order** of environment `E` is the default (the top-level tables and `home/`), then each environment in `E`'s `extends` in the order written, then `E` itself. For `laptop` above: the default, `work`, `wsl`, `laptop`.

**A later layer wins by key.** Everything a layer contributes has a key, and each key goes to the latest layer that has it.

| A layer contributes | Key | When two layers have the key |
|---|---|---|
| Tools | Tool name | Cannot happen. Tool names are unique in the file, so tools only add |
| Variables | Variable name | The later layer wins |
| Hooks | Hook name | The later layer wins |
| Mirrors | URL prefix | The later layer wins |
| Files under `home/` and each `home.NAME/` | Path under `~` | The later layer's file wins |
| `[files]` and `[environments.NAME.files]` entries | Destination | The later layer's entry wins, as a whole |

**Nothing is removed.** No layer can take a tool, a variable, a hook or a file out of an earlier one. The default is what every machine has. If one machine must not have something, move it out of the default into a layer that the other machines extend. This keeps the question "what does this machine have?" easy: read its layers top to bottom, and never look for a negation.

**One level deep.** An environment named in `extends` must exist, must not be the environment itself, must not be listed twice, and must not have an `extends` of its own. The order is therefore exactly the list you wrote, and a cycle cannot be written. Layers of layers may come later; the flat list is their simplest case.

**`default` is reserved.** It names the top-level tables, as in `grip apply default` and `grip shell -e default`. `[environments.default]` is an error.

`extends` is not only for the home. `grip shell -e NAME` and `grip run -e NAME` see the same layers of tools and variables.

## Overlays: `home.NAME/`

A directory `home.NAME/` beside `home/` holds the files of environment NAME, at the path they should have under `~`, by the same rule as `home/`: no line in `gripsack.toml` is needed. It is deployed only when NAME is one of the layers of the applied environment.

The directories of all layers are merged by path, and the later layer wins. Then `[files]` is applied to the merged result, once:

- `home.vm/.config/tmux/tmux.conf` replaces `home/.config/tmux/tmux.conf` on the VM. Both are plain links.
- `"~/.config/git/config" = "copy"` is written once. A `home.work/.config/git/config` would replace the content at work, and the destination would still be a copy.
- `"~/.bashrc" = "block"` is written once. A `home.work/.bashrc` would change only what the block holds at work.

A `home.NAME/` with no environment NAME in the file is not deployed, and `grip check` warns (`W0131`). A directory that is absent contributes nothing, which makes [a private submodule](#work-files-that-must-not-be-public) possible. `[home] exclude` applies to every one of these directories.

### One-line differences

Replacing a whole file for one changed line means keeping two copies in step. Prefer a file that includes others, and let each layer add a small file:

| Application | In `home/` | A layer adds |
|---|---|---|
| bash, zsh | `for f in ~/.config/shell/rc.d/*.sh; do [ -r "$f" ] && . "$f"; done` at the end of `home/.bashrc` | `home.work/.config/shell/rc.d/50-work.sh` |
| fish | Nothing. fish reads `~/.config/fish/conf.d/*.fish` by itself | `home.work/.config/fish/conf.d/work.fish` |
| Git | `[include] path = identity` in `home/.config/git/config` | `home.work/.config/git/identity` |
| SSH | `Include config.d/*` at the top of `home/.ssh/config` | `home.work/.ssh/config.d/work` |
| tmux | `source-file -q ~/.config/tmux/local.conf` | `home.vm/.config/tmux/local.conf` |

```bash
# home.work/.config/shell/rc.d/50-work.sh
alias jump='ssh -J bastion.corp.example'
```

Numbered names give the order in which the snippets are read. A directory is never owned by Gripsack, so files from every layer, and files you made by hand on one machine, meet in it without conflict.

### One block per file

A file holds at most one Gripsack block. Its marker is always `gripsack`, whichever environment is applied, so switching from one environment to another rewrites the block in place and leaves no second block behind. Blocks from several layers do not pile up in one file. That is what the snippet directory above is for: the block sources it, and each layer puts a file there.

### A file that is hidden

A `[files]` entry with its own source, such as `{ copy = "windows/wezterm.lua" }` or `{ tool = "tpm" }`, decides its destination alone. If a `home/` or `home.NAME/` file of the same or an earlier layer sits at that destination, it would never be deployed, and Gripsack refuses the file (`E0128`) instead of ignoring it. From a later layer, the entry is simply an override.

## Choosing the environment

Nothing selects an environment but its name on the command line.

| Now applied | `grip plan`, `grip apply` | `grip plan NAME`, `grip apply NAME` | `grip plan default`, `grip apply default` |
|---|---|---|---|
| Nothing yet | The default | NAME | The default |
| Environment E | E | NAME | The default |

- The name is part of the generation, and it is stored nowhere else. There is no selection file, because the repository is shared by every machine, and no variable.
- `grip plan` never changes the choice. `grip plan vm` on the laptop is how you review what the VM will get.
- `grip rollback` to a generation of another environment returns to that environment, as it returns everything else.
- Switching is one generation. Destinations only the old environment had are removed, and what they displaced comes back.
- If the remembered environment is no longer in the file, a plain `grip apply` fails (`E0402`) and lists the names that exist.
- `grip run`, `grip shell` and `grip sync` without `-e` use the default, never the remembered choice. The applied environment's commands are already on your `PATH` through `~/.local/bin`.

Gripsack does not read the host name, the user name or any machine identifier, so the same name gives the same plan on every machine. If you want the host name to decide, let [your bootstrap script](#a-new-machine) do it.

## One lock

There is one `gripsack.lock` per repository, for all machines.

- It holds every tool of the file, in every environment. It names no environment and no machine.
- Moving a tool from one layer to another changes no byte of it.
- Each machine fetches only the tools of the environment it uses. A lean machine extends fewer layers.
- `grip update` on any machine moves the pins for all of them. Commit the lock, and the others get the same bytes on their next `git pull` and `grip apply`.
- `grip check` validates every environment, so a mistake that only the VM would hit is reported on the laptop.

## Mirrors and corporate networks

Many companies do not let machines download from the internet directly. Everything goes through an internal mirror, such as Artifactory or Nexus. A `mirrors` table says so for one layer:

```toml
[environments.work.mirrors]
"https://github.com/"         = "https://artifactory.corp.example/github/"
"https://conda.anaconda.org/" = "https://artifactory.corp.example/conda/"
```

Each line maps an upstream URL prefix to another prefix. When Gripsack is about to request a URL that starts with the key, it asks the value instead:

```text
https://github.com/BurntSushi/ripgrep/releases/download/14.1.1/ripgrep-14.1.1-x86_64-unknown-linux-musl.tar.gz
https://artifactory.corp.example/github/BurntSushi/ripgrep/releases/download/14.1.1/ripgrep-14.1.1-x86_64-unknown-linux-musl.tar.gz
```

A mirror is another place to get the same bytes. It says where a machine downloads from, never what it downloads.

| | Rule |
|---|---|
| Where rules are written | In the home workspace only: `[environments.NAME.mirrors]` for a layer, or a top-level `[mirrors]` for every machine. Layers fold them like variables: for the same prefix, the later layer wins |
| What a rule looks like | Both sides are `https` prefixes that end in `/`, without a query and without credentials (`E0110`) |
| What is rewritten | Every URL requested to lock or to fetch a tool: release lists and release files, the targets of redirects, Conda channels and packages, `git:` and `url:` sources. `grip self-update` is not |
| Which rule applies | The one with the longest prefix that starts the URL. A URL is rewritten once, and the result is not matched again. With no match, the URL is used as it is |
| Which machine's rules | Those of the environment applied to the home. They serve every fetch on the machine, so a project's `grip shell` goes through the mirror too. `grip plan NAME` and `grip apply NAME` use the rules of NAME |
| What is checked | What the lock names. The SHA-256 of the download and the digest of the unpacked tree are compared with the lock exactly as without a mirror, and the error names the rule. There is no fallback to the upstream URL |
| What is recorded | Nothing. The lock holds the upstream URL, so a lock made behind a mirror equals one made without |

What follows from that:

- **A mirror cannot change what you get.** If it serves other bytes, the digest does not match, and nothing is unpacked.
- **The lock is identical at work and at home.** Nobody keeps two locks or rewrites URLs in a diff.
- **Leaving the layer leaves the mirror.** `grip apply desktop` at home fetches from upstream.
- **A project cannot choose the route.** A `mirrors` table in a project's file is not used (`W0130`). The owner of the machine decides where downloads go, not a repository somebody cloned.
- **A broken mirror is visible.** Gripsack does not quietly fall back to upstream, which would hide the problem and send requests the network forbids.

### Locking behind a mirror

`--locked` asks no service what the latest version is. It fetches only what the lock names, each through the mirror, each verified. A machine that reaches nothing but the mirror can therefore apply a lock that was written elsewhere, and this is the simplest arrangement: lock and update where upstream is reachable, commit, and use `--locked` at work.

Locking or updating behind the mirror also works when the mirror serves what locking reads: the list of releases and the Conda channel index. When it does not, the error (`E0305`) names the rule and tells you to lock where upstream is reachable.

### Not a mirror

A server that holds other bytes, such as packages the company rebuilt, is not a mirror. That is another tool: give it its own `url:` line, or a `conda:` line with its own `channels`, in the work layer. It then has its own pin in the lock.

### Proxies and certificates

A mirror's certificate is verified like any other. An internal certificate authority is trusted through the system's trust store, or through `SSL_CERT_FILE`. `HTTPS_PROXY` and `NO_PROXY` are read from the environment `grip` runs in ([Operations](Operations#network)). Putting `HTTPS_PROXY` in `[environments.work.env]` gives it to your shells and to everything started from them, once the layer is applied. On the very first apply of a new machine nothing has set it yet, so if `grip` needs the proxy to reach the mirror, export it in the bootstrap script.

### Registries of other tools

Mirrors cover what Gripsack downloads. Tools that install packages have registries of their own and read their own configuration. That configuration is a dotfile like any other, so it goes in the layer's directory:

```toml
# home.work/.config/uv/uv.toml
[[index]]
url = "https://artifactory.corp.example/api/pypi/pypi/simple"
default = true
```

```ini
# home.work/.config/pip/pip.conf
[global]
index-url = https://artifactory.corp.example/api/pypi/pypi/simple
```

```ini
# home.work/.npmrc
registry=https://artifactory.corp.example/api/npm/npm/
```

```toml
# home.work/.cargo/config.toml
[source.crates-io]
replace-with = "corp"

[source.corp]
registry = "sparse+https://artifactory.corp.example/api/cargo/crates/index/"
```

At home these files are not deployed, and the tools use their public registries. A token never belongs in such a file: see [Secrets](#secrets).

### Work files that must not be public

| Situation | What to do |
|---|---|
| The whole configuration may only live inside the company | Keep a separate dotfiles repository on the company's Git host and clone it from there. Everything on this page works the same |
| Only the work files are private | Make `home.work/` a private Git submodule. Where the submodule is not checked out, the directory is absent and contributes nothing |
| An address or a host name that may be committed | A variable in `[environments.work.env]`, or a file under `home.work/` |

## Secrets

No secret belongs in the repository, in the store or in a generation. Gripsack has no secret store on purpose. What differs between machines falls into four kinds:

| Kind | Where it lives |
|---|---|
| A value that differs and may be committed (an address, a proxy) | A layer: `[environments.work.env]`, or a file under `home.work/` that the application includes |
| The package index of `uv`, `pip`, `npm` or `cargo` | That tool's own configuration, an ordinary file of the layer. See [Registries of other tools](#registries-of-other-tools) |
| A value that must not be public | The same file, with `home.work/` as a private submodule |
| A value of one machine only | A file made by hand in a snippet directory. Gripsack does not own it |
| A secret (a token, a key) | Outside. A hook of the layer asks `age`, `sops`, `pass` or the company's vault and writes the file itself |

```toml
[environments.work.hooks]
secrets = "hooks/work-secrets.sh"
```

```sh
#!/bin/sh
# hooks/work-secrets.sh: runs after an apply on machines that have the work layer.
set -eu
umask 077
token=$(vault kv get -field=token secret/artifactory)
printf 'machine artifactory.corp.example login %s password %s\n' "$(id -un)" "$token" > "$HOME/.netrc"
```

The line that fetches the token is the only part that changes with the tool:

```sh
token=$(pass show corp/artifactory)
token=$(age --decrypt -i "$HOME/.config/age/key.txt" "$HOME/.config/gripsack/secrets/artifactory.age")
token=$(sops --decrypt --extract '["artifactory"]' "$HOME/.config/gripsack/secrets/work.yaml")
```

With `age` and `sops` the encrypted file may be committed (`~/.config/gripsack` is your dotfiles repository). The key that opens it is the one thing you bring to a new machine by hand, or that the machine's image provides.

Things to know about such a hook:

- It runs after the new generation is current, when it is new or its script changed, and it may run again. Write it so that running it twice is harmless, as above.
- It sees `HOME`, the commands of the applied environment and then `/usr/bin:/bin`. Add `vault`, `pass`, `age` or `sops` to the layer's tools if the machine does not have them.
- Gripsack does not own the file the hook writes. A rollback does not remove it, and no copy of it is kept anywhere.
- Because the hook belongs to the `work` layer, it never runs at home.

## A new machine

Setting up a machine is one command. Keep a script in the repository:

```sh
#!/bin/sh
# install.sh. Set up a new machine. The argument is the environment to apply.
set -eu
curl -fsSL https://gripsack.dev/install.sh | sh
[ -d ~/dotfiles ] || git clone --depth 1 https://github.com/YOU/dotfiles ~/dotfiles
cd ~/dotfiles && exec ~/.local/bin/grip apply "$@" --locked --yes --take-over
```

```sh
curl -fsSL https://raw.githubusercontent.com/YOU/dotfiles/main/install.sh | sh -s -- vm
```

`grip apply NAME --locked --yes --take-over`, run in a fresh clone, is the whole first apply:

| Need | Answer |
|---|---|
| The clone becomes the home workspace | `--yes` accepts that, and every other confirmation |
| Files the image left in `$HOME`, such as a stock `~/.bashrc` | A bare `--take-over`, written after the name, consents for every destination of this plan that holds a foreign file. Each displaced file is kept and comes back on rollback. A block needs no consent |
| The same bytes as everywhere else | `--locked`: the lock must be complete. No service is asked for versions; only URLs in the lock are fetched, and each is verified |
| A network that reaches only internal mirrors | `[environments.work.mirrors]`. The lock was made where upstream is reachable, and `--locked` fetches the same digests from the mirror |
| Which machine this is | The script passes the name. The script may look at the machine; Gripsack does not |

Running the line a second time changes nothing.

### Machines that are rebuilt

For a VM that is rebuilt every week, the cost of the first apply is paid every week. Three things keep it small:

- **Fetch less.** Only the tools of the applied layers are fetched, in parallel. Give the VM an environment that extends only what it needs.
- **Keep the store.** If the VM has a disk that outlives the rebuild, point `GRIPSACK_HOME` at it before the apply. The tools are then already there and nothing is fetched. The apply still converges: it puts the links, copies and blocks back into the new home directory.
- **Put the line in the image.** Whatever provisions the VM (cloud-init, a first-login script) can run the bootstrap line, so the machine is ready when you log in.

If the script should decide by itself, it may:

```sh
case "$(hostname)" in
  vm-*) name=vm ;;
  *)    name=laptop ;;
esac
exec ~/.local/bin/grip apply "$name" --locked --yes --take-over
```

On a network that reaches only the company's servers, change the script's two URLs: clone from the company's Git host, and fetch the `grip` installer or binary from a place the machine can reach.

## Errors you may meet

| Code | Means |
|---|---|
| `E0105` | `default` used as an environment's name |
| `E0110` | A mirror that is not an `https` prefix ending in `/`, or that carries credentials |
| `E0122` | `extends` names an environment that is not in the file |
| `E0127` | `extends` names its own environment, a name twice, or an environment that itself has `extends` |
| `E0128` | A `home/` or `home.NAME/` file is hidden by a `[files]` entry of the same or an earlier layer |
| `E0129` | One destination lies inside another (a file in one layer, a directory in another), or one layer gives a destination twice |
| `W0131` | A `home.NAME/` directory matches no environment and is not deployed |
| `W0130` | A home-only table, such as `mirrors`, in a project's file. It is not used |
| `E0305` | Locking behind a mirror that does not serve what locking reads |
| `E0402` | Unknown environment on the command line, or the remembered one no longer exists |

## What this is not

- **No templates and no conditions.** The file stays data. If you want them, [generate the file](https://gripsack.dev/outside.html#generated-configuration) or the dotfile with a program you run.
- **No removal.** Move the line into a layer.
- **No probing.** No host name, no `uname`, no variable selects an environment.
- **No system configuration**, nothing that needs root, no deploying to a remote machine (use `ssh` and the script above) and no second home for one user.

## Why it is designed this way

The decisions and the alternatives that were rejected (a machines table, overlay files, a branch per machine, templates, per-machine locks, host-name selection, mirror URLs in the lock) are recorded as D-0015 to D-0021 in the specification, [#517](https://github.com/gripsack-dev/gripsack/pull/517). See also [Design history](Design-history).
