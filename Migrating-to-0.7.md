# Migrating to 0.7

> Gripsack 0.7 is in development. This page describes the move as designed in the [0.7 RFC](https://github.com/gripsack-dev/gripsack/pull/491); progress is tracked in [#470](https://github.com/gripsack-dev/gripsack/issues/470).

**0.7 is a fresh start, and the last one.** There is no converter and no compatibility mode. 0.7 does not read `gripsack.ts` or an earlier lock, and it refuses the state directory of an earlier release with one message that says to move it away. This was a deliberate choice: there were no external users yet, and carrying old formats would have kept most of the code the release exists to delete. After 0.7.0 the file, the lock, the commands and the state on disk only grow; nothing breaks again.

The new file is much smaller than the old one. The owner's dotfiles, 463 lines as an earlier TOML candidate, are 61 lines in the final format, and a first home file is 11.

## What you do

1. **Decide what to keep.** Read the tables below. Tools, environments and files carry over in meaning. Services, jobs and tasks move to other tools.
2. **Leave the old world cleanly, with the old `grip`.** Stop anything it runs for you (`grip down`, and disable scheduled jobs). Deployed files stay where they are; they simply stop being managed.
3. **Move the old state aside.** The default location is `~/.local/share/gripsack`. Rename it; do not merge it into the new one.
4. **Install 0.7 and make your repository the home.** Run `grip init --home` inside your dotfiles repository. It links `~/.config/gripsack` to it. Then write `gripsack.toml`; the [walkthrough](https://gripsack.dev/start.html) builds one step by step and the [reference](https://gripsack.dev/reference.html) lists every key.
5. **Move your configuration under `home/`.** A file under `home/` is linked to the same path under `~` without a line in `gripsack.toml`, so one `git mv configs/nvim home/.config/nvim` per tree removes most file declarations. If you would rather not move a tree, one line keeps it where it is: `"~/.config/fish" = { link = "configs/fish" }`.
6. **Pin again.** Run `grip lock` to write a new `gripsack.lock`. Versions may move, because the old lock is not read. If a release has several files that fit, the error lists them and the `asset` line to write.
7. **Clear the destinations.** Files the old release put in your home directory are, to 0.7, files it did not write, and `grip plan` lists every destination that is refused. Remove the old symlinks into the old store yourself. A regular file that already has the same content as its source is simply taken into management. For any other file you want replaced, run `grip apply --take-over PATH`; the replaced file is kept and comes back if you roll back.
8. **Delete the old state** once the new generation works.

## Translating declarations

| In `gripsack.ts` | In `gripsack.toml` |
|---|---|
| `pkg(name, { producer: provider(githubRelease({ repo, asset })) })` | One line in `[tools]`: `ripgrep = "github:BurntSushi/ripgrep"`. Write `asset` only when Gripsack cannot choose: `{ github = "OWNER/REPO", asset = "GLOB" }` |
| `provider(git(url, rev))` | `tpm = "git:https://github.com/tmux-plugins/tpm"`, optionally `@REF`. The commit lives in the lock |
| `provider(conda.environment({ channels, packages, systemRequirements }))` | `python = { conda = "python", version = "3.13", with = ["pytest"] }`. `channels` defaults to conda-forge; `glibc` replaces the requirements table |
| `targetPlatform`, `hostRuntime`, `layout`, `archiveRoot`, `abi` | Nothing. Worked out when the tool is locked, and recorded in the lock |
| `commands: { rg: "rg" }` | Nothing. Commands are found in the tool. `bin = ["name", { alias = "path" }]` selects or renames; `bin = []` exposes none |
| `{version}`, `{version.bare}`, `{target}` selectors | Globs: `asset = "fish-static-amd64-*.tar.xz"`, `path = "libflyline.so.*"` |
| `environment(name, { packages, env })` | Top-level `[tools]` and `[env]` are the default environment. `[environments.NAME.tools]` and `[environments.NAME.env]` add to it, for `grip shell -e NAME` |
| `profile(name, { files: [file({ source, destination })] })` | No table. Files under `home/` need no line; `[files]` holds the exceptions, keyed by destination. `grip apply` deploys the default environment, `grip apply NAME` a named one |
| `symlinkTo`, `trackedCopyTo`, `managedBlock(path, marker)` | `"link"` (the default), `"copy"`, `"block"`. The marker is always `gripsack`, and a file holds one block |
| `repoFile`, `repoTree` | The file's place under `home/`, or `{ link = "PATH" }`, `{ copy = "PATH" }`, `{ block = "PATH" }` for a source elsewhere in the repository |
| `artifactFile`, `artifactTree` | `{ tool = "NAME" }`, optionally with `path = "GLOB"` |
| One `file()` per command, symlinked into `~/.local/bin`; launchers | Nothing. Every command of every tool of the applied environment is linked into `~/.local/bin` |
| `` bash`…` `` hook bodies | A script file: `[hooks]` `NAME = "hooks/NAME.sh"`, or `{ run = "…", env = { … } }`. The script's first line picks the interpreter |
| `env.toml` (`[capture]`, `[settings]`) | `[home] keep_generations` (default 5) and `exclude`. Download and archive limits are `GRIPSACK_*` environment variables |
| A frozen Pixi lock | `conda:` with `with`, solved into `gripsack.lock` |
| Your own helper functions and loops | Mostly unnecessary now that a tool is one line. Otherwise [generate the file](https://gripsack.dev/outside.html#generated-configuration) |

## Translating commands

| Before | In 0.7 |
|---|---|
| `grip update` (first run), `grip build` | `grip lock` completes the lock; `grip sync` fetches. Most commands do both when needed |
| `grip update [NAME]` | The same, and it only moves pins: `grip update`, `grip update NAME`, `grip update --check` |
| `grip plan PROFILE`, `grip apply PROFILE` | `grip plan`, `grip apply`, or `grip apply NAME` for a named environment. They always act on the home workspace, from any directory |
| `grip run ENV -- CMD`, `grip shell ENV` | `grip run -- CMD`, `grip shell`; `-e ENV` for a named environment |
| `--repo PATH` | `-C DIR`, or `--home`. A project is found by walking up from the current directory |
| `grip why-owns PATH` | `grip status PATH` |
| `grip store-verify [--repair]` | `grip doctor --store [--repair]` |
| `grip generations --delete` | `grip gc --keep N` |
| `grip adopt PATH` | Returns in 0.7.1. Until then, copy the file into `home/` yourself |
| `grip hooks`, `grip trust` | Gone. `grip apply` reports hooks, and nothing is evaluated |

## What has no translation

| Removed | Where it goes |
|---|---|
| `service(...)`, `grip up`, `grip down` | A `compose.yaml` under `home/`, or in the project. [Recipe](https://gripsack.dev/outside.html#services-with-compose) |
| `schedule(...)`, `grip jobs` | systemd `.service` and `.timer` units deployed as `"copy"` files. [Recipe](https://gripsack.dev/outside.html#scheduled-jobs-with-systemd) |
| `task(...)`, `grip task` | A `justfile` or `Makefile`, run through `grip run`. [Recipe](https://gripsack.dev/outside.html#tasks-with-just-or-make) |
| Probes, `when`, `hasTag` | A machine is an environment you apply, built from layers: [Multiple machines](Multiple-machines). Or [generate the file](https://gripsack.dev/outside.html#generated-configuration) |
| Templates, literal content | A generator you run and commit. Per-machine files go in `home.NAME/` |
| File checks, griplint packs | The application's own checker, run before you commit: [Validating configs](Validating-configs) |
| `grip package` bundles | Share the repository and the lock |
| `grip snapshot`, `grip diff`, saved plans | `grip plan` and `git diff` |
| `pluginFetch` | The built-in sources: `github:`, `conda:`, `git:`, `url:`, `path:` |
| Explicit wheels | Conda packages in `with`, or [`uv` inside the environment](https://gripsack.dev/outside.html#pypi-packages-with-uv) |
| Managed launchers | Plain links to the pinned executables |

## Why

The owner's summary: keep the capability, but put it in the right tool outside Gripsack, implemented just right, instead of inside it as a subsystem; and make what remains as friendly as `Cargo.toml`. The decisions and their reasons are recorded in the [0.7 RFC](https://github.com/gripsack-dev/gripsack/pull/491), [#470](https://github.com/gripsack-dev/gripsack/issues/470) and [#455](https://github.com/gripsack-dev/gripsack/issues/455).
