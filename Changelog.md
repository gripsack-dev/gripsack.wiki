# Changelog

What changes for you in each release. Design reasoning is in the [design history](Design-history). Releases before 0.7 are summarised in [Changelog, 0.50 to 0.63](Changelog-0.50-to-0.63).

## 0.7.0 (in development): one small file for project shells and the home directory

Not released yet. This entry is the plan of record from the accepted [0.7 RFC](https://github.com/gripsack-dev/gripsack/pull/491), tracked in [#470](https://github.com/gripsack-dev/gripsack/issues/470), and will be corrected against the release when it is tagged.

0.7.0 is the last breaking release. It fixes the `gripsack.toml` format, the `gripsack.lock` format, the command names, the state on disk and the deployment model; everything after it is additive. Nothing from an earlier release carries over. See [Migrating to 0.7](Migrating-to-0.7).

### New

- **One file format, two uses.** A `gripsack.toml` in a repository is a project: `grip shell` opens a shell with its tools and `grip run` runs one command, found by walking up from the current directory. The same file in the home workspace (`~/.config/gripsack`, set up by `grip init --home`) also deploys files into your home directory, with plan, generations and rollback. A project never writes to your home.
- **One line per tool.** `ripgrep = "github:BurntSushi/ripgrep"`, `python = "conda:python@3.13"`, and `git:`, `url:` and `path:` sources. The release file, the archive root, the commands and what the binary needs from the machine are worked out when the tool is locked and written to the lock. Optional keys: `version`, `asset`, `bin`, `with`, `channels`, `glibc`.
- **Choosing a release file.** A tool's `asset` takes an exact name or a glob. `[defaults] libc = "musl"` or `"gnu"` (default `"musl"`) switches the preference of the whole file in one line. Precedence: the tool's `asset`, then `[defaults] libc`, then the built-in order. When more than one file still fits, the lock fails and lists the candidates.
- **`home/` mirrors `~`.** Every file under `home/` in the home workspace is linked at the same path under `~`. `[files]` holds only the exceptions, keyed by destination, with the modes `link` (default), `copy` and `block`. A file holds at most one Gripsack block, and its marker is always `gripsack`.
- **One repository for several machines.** A machine is an environment you apply. `extends = ["work", "wsl"]` in `[environments.NAME]` builds it from layers: the default, then the list as written, then the environment. A later layer wins by key; layers add or replace and never remove, and are one level deep. A `home.NAME/` directory is laid over `home/`, and a file at the same path keeps the mode `[files]` gives it. `grip apply NAME` is remembered in the generation, so a plain `grip apply` stays on it; `grip apply default` returns, and `default` is a reserved name. One `gripsack.lock` serves every machine. See [Multiple machines](Multiple-machines). ([#517](https://github.com/gripsack-dev/gripsack/pull/517))
- **Download mirrors.** `[mirrors]` and `[environments.NAME.mirrors]` in the home rewrite URL prefixes when fetching. The lock keeps upstream URLs and digests, so a mirror changes where a download comes from and never what it is.
- **The shell says where it is.** `grip shell` and `grip run` set `GRIPSACK_SHELL` (the environment's name, with the project directory's name in front in a project) and `GRIPSACK_ROOT`, for your prompt. ([#513](https://github.com/gripsack-dev/gripsack/issues/513))
- **`gripsack.lock` is TOML**, one block per tool, with every URL and SHA-256, like `flake.lock`. `grip lock [--check]` completes it, `grip update [NAME…] [--check]` moves pins and prints `name old → new`, and `--locked` makes a needed change an error. Any command that needs the lock completes it first.
- **A new deployment model.** An immutable store addressed by hash, one manifest per generation, and a `current` pointer replaced by one atomic rename. Links in your home directory point through `current`, so switching generations switches every linked file and command at once without writing in your home. Recovery is "converge again"; rollback is "move the pointer, converge". A file Gripsack replaces is displaced into the store, never destroyed, and comes back on rollback.
- **Diagnostics that point at a line**, each with a code, the source line and what to do.

### Changed

- **Configuration is `gripsack.toml`.** One static TOML file replaces `gripsack.ts`, the TypeScript SDK and `env.toml`. It has no includes, conditions, loops, variables or templates, and no version key. ([#463](https://github.com/gripsack-dev/gripsack/issues/463))
- **Environments.** The top-level `[tools]` and `[env]` are the default environment. `[environments.NAME]` adds to it. `grip run` and `grip shell` take `-e NAME`; `grip apply NAME` deploys a named environment, which replaces profiles.
- **Every command of every applied tool is a plain link in `~/.local/bin`.** There are no launchers and no `command_links` table. `bin = []` keeps a tool off the `PATH`.
- **Hooks are script files.** `NAME = "script"` or `{ run = "script", env = { … } }` in `[hooks]`. The script's first line picks the interpreter. A hook runs after the generation is current, when it is new or changed, and may run again after an interruption.
- **Generations are bounded.** `[home] keep_generations` defaults to 5, and `grip apply` prunes beyond it.
- **Commands renamed.** `build` is `sync`; `why-owns` is `status PATH`; `store-verify` is `doctor --store`; `--repo` is `-C`; `run ENV` and `shell ENV` take `-e ENV`; `generations --delete` is `gc --keep`.
- **No runtime is provisioned.** `grip` reads the file itself. Deno is no longer downloaded or run.

### Commands in 0.7.0

`init [--home]`, `check`, `lock`, `update`, `sync`, `run`, `shell`, `plan`, `apply [--take-over]`, `rollback`, `generations`, `status [PATH]`, `gc [--keep]`, `doctor [--store] [--repair]`, `self-update`. Options: `-C DIR`, `--home`, `--locked`, `--yes`.

Planned, each additive: `grip add`, `grip remove` and `grip adopt` in 0.7.1; shell activation (`grip hook`, `grip env`) in 0.7.2; per-destination drift in `grip status` and `--json` everywhere in 0.7.3; the proved deployment model in 0.7.4.

### Removed

| Removed | Use instead |
|---|---|
| TypeScript SDK, Deno, `gripsack.ts` | `gripsack.toml`. For programmatic authoring, generate the file |
| Probes, `when`, `hasTag` | A machine is an environment you apply (`grip apply laptop`), built from layers. See [Multiple machines](Multiple-machines) |
| Evaluation trust and approval, `grip trust` | Nothing is evaluated |
| Targets, host runtimes, requirements, layouts, archive roots, `{version}` selectors | Worked out when locking and recorded in the lock; globs |
| Profiles and `command_links` | `grip apply [NAME]`; every exposed command is linked |
| Templates, literal content | A generator you run and commit; per-machine files in `home.NAME/` |
| File checks | The application's own checker, before you commit. See [Validating configs](Validating-configs) |
| Managed launchers | Plain links to the pinned executables |
| The undo journal, prior capture and the hook ledger | Stage, commit, converge |
| `grip task` and the task graph | `just` or `make`, run with `grip run -- just RECIPE` |
| Docker services: `grip up`, `grip down`, `grip services` | A `compose.yaml` under `home/` or in the project, run with Docker Compose |
| Scheduled jobs: `grip jobs` | systemd `.service` and `.timer` units deployed as `"copy"` files |
| Package sharing: `grip package` | Share the repository and its `gripsack.lock` |
| `grip snapshot`, `grip diff`, `grip diff-config`, saved plans, `plan --ir` | `grip plan`, and `git diff` on the file and the lock |
| griplint configuration linters | The tool's own checker, in a `check` recipe, a pre-commit hook or CI. See [Validating configs](Validating-configs) |
| `pluginFetch` and `gripfetch` plugins | The built-in sources |
| Explicit wheels in Conda environments | Conda packages in `with`, or `uv` inside the environment |
| Pixi lock import | `conda:` tools with `with`, solved into `gripsack.lock` ([#472](https://github.com/gripsack-dev/gripsack/issues/472)) |
| `grip adopt` | Returns in 0.7.1 |
| TLAPS proofs | The Lean proofs remain |

Recipes for the replacements are on [Outside Gripsack](https://gripsack.dev/outside.html).

### Compatibility

None, by decision. 0.7 does not read `gripsack.ts` or an earlier lock, and it refuses state written by an earlier release with one message that tells you to move it away and apply again. From 0.7.0 on, releases may add to the file, the lock, the commands and the state, and may not change or remove.

## Earlier releases

- [Changelog, 0.50 to 0.63](Changelog-0.50-to-0.63): the summaries that were on the website.
- [`CHANGELOG.md` at core-v0.63.0](https://github.com/gripsack-dev/gripsack/blob/core-v0.63.0/CHANGELOG.md): the complete record.
- [Releases](https://github.com/gripsack-dev/gripsack/releases): downloads and checksums.
