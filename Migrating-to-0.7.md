# Migrating to 0.7

> Gripsack 0.7 is in development. This page describes the move as planned in [#455](https://github.com/gripsack-dev/gripsack/issues/455).

**0.7 is a fresh start.** There is no converter and no compatibility mode. 0.7 does not read `gripsack.ts`, and it refuses the state directory of an earlier release with a message that says to start fresh. This was a deliberate choice: there were no external users yet, and carrying old formats would have kept most of the code the release exists to delete.

## What you do

1. **Decide what to keep.** Read the table below. If your workspace only declares packages, environments and profile files, everything carries over in meaning.
2. **Leave the old world cleanly, with the old `grip`.** Stop anything it runs for you (`grip down`, and disable scheduled jobs). Deployed files stay where they are; they simply stop being managed.
3. **Move the old state aside.** The default location is `~/.local/share/gripsack`. Rename it; do not merge it into the new one.
4. **Install 0.7** and write `gripsack.toml`. The [reference](https://gripsack.dev/reference.html) lists every table. Keep your configuration payloads (`configs/…`) exactly where they are in the repository; only the declarations change.
5. **Pin again.** Run `grip update` to write a new `gripsack.lock`. Versions may move, because the old lock is not read. Review the result.
6. **Clear the destinations.** Files the old release put in your home directory are, to 0.7, files it did not write, and `grip plan PROFILE` lists every destination that is occupied. Remove the old symlinks into the old store yourself. For regular files you want 0.7 to own, review `grip plan PROFILE --take-over`, then run `grip apply PROFILE --take-over`.
7. **Delete the old state** once the new generation works.

## Translating declarations

| In `gripsack.ts` | In `gripsack.toml` |
|---|---|
| `pkg(name, { producer: provider(githubRelease({ repo, asset })) })` | `[packages.NAME]` with `source = "github_release"`, `repo`, `asset` |
| `provider(git(url, rev))` | `source = "git"`, `url`, `rev` |
| `provider(conda.environment({ channels, packages, systemRequirements }))` | `source = "conda_environment"`, `channels`, `packages`, `requirements = "NAME"` and a `[requirements.NAME]` table |
| `targetPlatform({ os, arch, abi })` | `[targets.NAME]`, referred to by name |
| `hostRuntime: { libraryDirectories }` | `[host_runtimes.NAME]`, referred to by name |
| `environment(name, { packages, env })` | `[environments.NAME]` |
| `profile(name, { files: [file({ source, destination })] })` | `[[profiles.NAME.files]]` with `source`, `destination`, `ownership` |
| `symlinkTo`, `trackedCopyTo`, `managedBlock(path, marker)` | `ownership = "symlink"`, `"tracked_copy"`, `"managed_block"` plus `marker` |
| `repoFile`, `repoTree`, `artifactFile`, `artifactTree` | `source = { kind = "repo_file" }` and so on |
| One `file()` per command, symlinked into `~/.local/bin` | `[profiles.NAME.command_links]` with `directory` and `packages` |
| `` bash`…` `` hook bodies | A `.bash` file named by `body_file` in `[hooks.NAME]` |
| `env.toml` (`[capture]`, `[settings]`) | `[workspace.capture]`, `[workspace.settings]` |
| Your own helper functions and loops | Write the tables out, or generate the file |

A complete real conversion, 31 packages and 50 file declarations, is the owner's dotfiles: [`gripsack.toml`](https://github.com/tknawara/dotfiles/blob/chore/toml-migration-candidate/proposals/toml/gripsack.toml).

## What has no translation

| Removed | Where it goes |
|---|---|
| `service(...)`, `grip up`, `grip down` | A `compose.yaml`, deployed as a file if you like. [Recipe](https://gripsack.dev/outside.html#services-with-compose) |
| `schedule(...)`, `grip jobs` | systemd `.service` and `.timer` units deployed as files. [Recipe](https://gripsack.dev/outside.html#scheduled-jobs-with-systemd) |
| `task(...)`, `grip task` | A `justfile` or `Makefile`, run through `grip run`. [Recipe](https://gripsack.dev/outside.html#tasks-with-just-or-make) |
| Probes, `when`, `hasTag` | One profile per machine, or [generate the file](https://gripsack.dev/outside.html#generated-configuration) |
| griplint packs | The tool's own checker, in a recipe or CI |
| `grip package` bundles | Share the repository and the lock |
| `grip snapshot`, `grip diff`, saved plans | `grip plan` and `git diff` |
| `pluginFetch` | The built-in sources |
| Explicit wheels | Conda packages |

## Why

The owner's summary: keep the capability, but put it in the right tool outside Gripsack, implemented just right, instead of inside it as a subsystem. The decisions and their reasons are recorded in [#455](https://github.com/gripsack-dev/gripsack/issues/455) and [#463](https://github.com/gripsack-dev/gripsack/issues/463).
