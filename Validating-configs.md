# Validating configs

Gripsack places your configuration files. It does not judge them. A broken `tmux.conf` or a `config.fish` with a syntax error is deployed as faithfully as a good one.

Releases before 1.0 had file checks and configuration linters inside Gripsack. Both are gone. The application that reads a file is the only program that really knows whether the file is valid, and it nearly always has a way to say so. Use that, **before you commit**, so that a broken file never reaches a generation.

> Written for Gripsack 1.0, which is in development. The checkers named here are examples: use the ones your applications have.

## A `check` recipe

Keep one recipe in your dotfiles repository that runs each application's own checker. With [`just`](https://gripsack.dev/outside.html#tasks-with-just-or-make):

```make
# ~/dotfiles/justfile
check:
    grip check
    bash -n home/.bashrc
    shellcheck install.sh hooks/*.sh
    fish --no-execute home/.config/fish/config.fish
    git config --file home/.config/git/config --list > /dev/null
    taplo lint home/.config/starship.toml home.work/.config/uv/uv.toml
```

Run it through `grip run`, so that the checkers are the pinned ones and not whatever the machine happens to have:

```sh
grip run -- just check
```

Your dotfiles repository is a Gripsack workspace like any other, so `grip run` finds its `gripsack.toml` from any directory inside it. A recipe that fails stops there with a non-zero status, which is all a hook or CI needs.

### Checkers only where you need them

Linters do not have to be on the `PATH` of every machine. Put them in an environment of their own and name it when you check:

```toml
# gripsack.toml
[environments.lint.tools]
just       = "github:casey/just"
shellcheck = "conda:shellcheck"
taplo      = "conda:taplo"
```

```sh
grip run -e lint -- just check
```

`lint` is the default environment plus these three tools, so the tools of your default environment are there too. Nothing of it is linked into `~/.local/bin`, because you never `grip apply lint`.

### Every layer, from any machine

The files of [other machines](Multiple-machines) are in the same repository, in `home.NAME/` directories. Check them all, whichever machine you are on: the recipe above checks `home.work/.config/uv/uv.toml` on your computer at home just as well. `grip check` does the same for `gripsack.toml` itself. It validates every environment, so a mistake that only the VM would hit is reported on the laptop.

## What checks what

| File | Its own checker |
|---|---|
| `gripsack.toml`, `gripsack.lock` | `grip check` (offline, every environment); `grip lock --check` exits 1 if the lock is behind the file |
| Shell scripts, `.bashrc`, hooks | `sh -n FILE`, `bash -n FILE` for syntax; `shellcheck FILE` for mistakes |
| fish | `fish --no-execute FILE` |
| Git | `git config --file FILE --list` |
| SSH client | `ssh -G -F FILE example.com > /dev/null` |
| TOML | `taplo lint FILE` |
| YAML | `yamllint FILE` |
| JSON | `jq empty FILE` |
| systemd user units | `systemd-analyze --user verify FILE` |
| Compose | `docker compose -f FILE config --quiet` |
| Lua (Neovim) | `luacheck FILE` |

If an application has no checker, start it once against the file from the repository and read what it says.

## As a Git pre-commit hook

A hook runs the recipe on every commit, so you cannot forget. Git does not version `.git/hooks`, so keep the hook in the repository and point Git at it:

```sh
#!/bin/sh
# githooks/pre-commit
exec grip run -e lint -- just check
```

```sh
chmod +x githooks/pre-commit
git config core.hooksPath githooks      # once per clone; your install.sh can do it
```

If you already use the [pre-commit](https://pre-commit.com) framework, a local hook does the same:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: check
        name: just check
        entry: grip run -e lint -- just check
        language: system
        pass_filenames: false
```

`git commit --no-verify` skips the hook when you mean it.

## In CI

The same command, with `--locked` so that CI fails instead of changing the lock:

```sh
grip lock --check
grip run --locked -e lint -- just check
```

A generated `gripsack.toml` gets one more line, so that nobody edits the output by hand: `python3 generate.py | diff - gripsack.toml` ([Generated configuration](https://gripsack.dev/outside.html#generated-configuration)).

## When a broken file gets through

Checks catch syntax, not taste. When a valid file turns out to be a bad idea, go back:

```sh
grip rollback
```

Every linked file and every command returns to the previous generation in one step, and nothing is downloaded. Then fix the source and apply again.

## Why this is outside Gripsack

A checker inside Gripsack would always know less than the application and would have to follow every release of every application. The rule of 1.0 is to keep the capability and put it in the right tool. See the [changelog](Changelog), [Migrating to 1.0](Migrating-to-1.0) and the [design history](Design-history).
