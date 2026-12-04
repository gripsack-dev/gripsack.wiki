# FAQ

> Answers describe Gripsack 0.7, which is in development. The last release is 0.63.0.

## What is Gripsack for?

Two uses of one small file. A `gripsack.toml` in a repository is a project: `grip shell` opens a shell with its tools, and `grip run` runs one command in it. The same file in your dotfiles repository is your home: `grip apply` links its tools into `~/.local/bin` and your configuration files into place, with a plan before each change, a generation after it and a rollback. Tools come from GitHub releases, Conda, Git, a URL or a directory, one line each, and `gripsack.lock` pins every byte.

## What is it not for?

It is not an operating-system package manager: keep apt, dnf or pacman for the OS. Since 0.7 it also does not run services, schedule jobs, run tasks, install PyPI packages, keep secrets or evaluate code. Those are done with Compose, systemd, `just` or `make`, `uv`, `sops` or `age`, and a generator of your choice. [Outside Gripsack](https://gripsack.dev/outside.html) has a recipe for each.

## Which platforms?

Linux x86_64 and WSL2. Native Windows, macOS and ARM are not supported. A dynamically linked tool still has to match the glibc of the machine it runs on. Gripsack reads what the binary needs when it locks, and checks it against the machine before use.

## Is it ready?

It is alpha software. Keep an independent backup of anything irreplaceable.

## How does it compare with other tools?

| Tool | Focus | Compared with Gripsack |
|---|---|---|
| chezmoi | Dotfiles with templates | Deeper templating. Gripsack has no templates; it has generations with an atomic switch and rollback, three per-file modes, and pins tools in the same file |
| GNU Stow, yadm | Symlinks to the live repository | Smaller and simpler, and edits apply instantly. The `home/` directory is the same idea; the difference is that links go through a generation, so there is something to roll back to, and `copy` and `block` cover files that links cannot |
| mise, Pixi, devbox | Tool versions and project environments | `grip shell` is the same kind of thing. Gripsack takes arbitrary GitHub release files with one line each, keeps every Conda tool in its own solve, and uses the same file for your home directory |
| Nix with Home Manager | Declarative packages and home configuration | A far larger ecosystem and its own language. Gripsack is one static binary and a TOML file, takes tools from upstream archives and Conda, and uses the lock the way `flake.lock` is used |
| apt, dnf, pacman | Distribution packages | The OS layer, which Gripsack stays out of |

These are differences of scope. The tools combine fine.

## Why TOML and not a programming language?

Earlier releases used TypeScript evaluated by a bundled Deno. Converting a real, large configuration showed that it was plain data: the helper functions only expanded to fixed tables. A data file needs no runtime download, no sandbox and no second language, and its errors point at a line. The comparison with JSON, CUE, KDL, YAML and others is in [#463](https://github.com/gripsack-dev/gripsack/issues/463).

## Why is the file so short?

Because it holds only what Gripsack cannot find out. A tool is one line, `ripgrep = "github:BurntSushi/ripgrep"`: the release file, the archive layout, the commands and what the binary needs from the machine are worked out once, when the tool is locked, and recorded in `gripsack.lock`. A file under `home/` is linked to the same path under `~` without any line. If Gripsack cannot decide, for example between several release files, it stops and prints the line to write.

## Gripsack picked the wrong release file, or cannot pick one. What now?

Give the tool an `asset`, as an exact name or a glob: `fish = { github = "fish-shell/fish-shell", asset = "fish-static-amd64-*.tar.xz" }`. To change the preference for the whole file, set `[defaults] libc = "gnu"` (the default is `"musl"`, which prefers musl and static builds). A tool's `asset` wins over `[defaults] libc`, which wins over the built-in order. The chosen file is recorded in the lock and shown by `grip plan` and `grip update`.

## My configuration is repetitive. Where are the loops?

There are none, and with one line per tool there is much less to repeat. If you still want them, write a small program that prints `gripsack.toml` and commit its output. Gripsack never runs a generator. [Example](https://gripsack.dev/outside.html#generated-configuration).

## How do I handle machines that differ?

A machine is an environment you apply. The top-level tables and `home/` are what every machine has. `[environments.work]` adds a layer, a `home.work/` directory is laid over `home/`, and `extends = ["work", "wsl"]` builds a machine from several layers: the default, then the list as written, then the environment itself. A later layer wins by key, and layers add or replace but never remove. Apply by name once (`grip apply laptop`); a plain `grip apply` then stays on it, and `grip apply default` goes back. There are no host conditions in the file, and Gripsack never looks at the machine to decide. [Multiple machines](Multiple-machines) is the full guide.

## Do I need a lock per machine?

No. One `gripsack.lock` holds every tool of the file and names no machine. Each machine fetches only what its environment uses, and all of them get the same bytes.

## My company only allows downloads from an internal mirror. Does that work?

Yes. `[environments.work.mirrors]` maps URL prefixes, for example `"https://github.com/" = "https://artifactory.corp.example/github/"`. The rewrite happens when Gripsack fetches and nowhere else: the lock keeps the upstream URL and the digest, so a mirror can change where a download comes from and never what you get. Package indexes of uv, pip, npm or cargo are set in those tools' own configuration files, which are ordinary dotfiles under `home.work/`. See [Mirrors and corporate networks](Multiple-machines#mirrors-and-corporate-networks).

## Where do secrets go?

Not in the repository, the store or a generation. A hook of a layer asks `age`, `sops`, `pass` or your company's vault and writes the file itself. See [Secrets](Multiple-machines#secrets).

## How do I see that I am inside `grip shell`?

`grip shell` sets `GRIPSACK_SHELL` to the environment's name, with the project directory's name in front in a project (`api`, or `api:cpp`), and `GRIPSACK_ROOT` to the workspace root. Gripsack does not touch your prompt. With Starship, add this to `~/.config/starship.toml`:

```toml
[env_var.GRIPSACK_SHELL]
format = "[🎒 $env_value]($style) "
style  = "bold green"
```

In plain bash, put `PS1='${GRIPSACK_SHELL:+($GRIPSACK_SHELL) }'"$PS1"` in `~/.bashrc`.

## Does Gripsack check my configuration files?

No. File checks and configuration linters are gone in 0.7. Validate a file with the application's own checker before you commit it, in a `just check` recipe run through `grip run`, or as a Git pre-commit hook. [Validating configs](Validating-configs) has the recipes.

## Where do versions live?

Only in `gripsack.lock`, which is TOML and meant to be committed. A line in `gripsack.toml` says where a tool comes from; `grip lock` (or any command that needs the lock) resolves it and writes the exact version, URL and hash. Nothing moves after that until you run `grip update`, and `grip update NAME` moves one tool. To hold a tool back, write a version in its line: `"github:BurntSushi/ripgrep@14"`. In CI, `--locked` fails instead of changing the lock.

## What is the difference between a project and a home?

A project is any directory with a `gripsack.toml`, found by walking up from where you are, as Cargo does. `grip shell` and `grip run` use its tools, and it never writes to your home directory. The home is the one workspace at `~/.config/gripsack`, usually a link to your dotfiles repository made by `grip init --home`. `grip plan`, `apply` and `rollback` always act on it, from any directory. Inside a project shell your home tools are still on the `PATH`, after the project's.

## What happens to a file I edit after it was deployed?

It depends on its mode. A `link` (the default) points at read-only content, so you edit the source in your repository and apply. A `copy` is a real file: Gripsack notices the edit and leaves it alone on apply and on rollback. To keep the edit, copy it back into `home/` and apply (`grip adopt PATH` does this from 0.7.1). A `block` owns only the text between its markers. A file holds one Gripsack block, whichever environment is applied.

## Something already exists at a destination. What now?

If it has the same content as the source, it is simply taken into management. Otherwise `grip plan` marks it as refused and `grip apply` stops before changing anything. Either copy your version into `home/` (`grip adopt PATH` does this from 0.7.1), or run `grip apply --take-over PATH`: the source wins, and your version is kept and comes back if you roll back or stop managing the path.

## Does rollback undo everything?

It returns managed files and command links to what a kept generation recorded. Linked files and commands all point through one `current` pointer, so they switch together in one rename; copies and blocks are then brought in line. Nothing is downloaded. It does not undo what a hook did, what a program you ran did, or changes to a database. Five generations are kept by default (`[home] keep_generations`).

## What does "proved" mean here?

The rules that decide what may be written or deleted are a small, dependency-free Rust crate, translated to Lean 4 and checked on every release. In 0.7.0 the managed-block splice, garbage-collection retention and generation numbering are proved, and the per-destination decision table is checked by exhaustive enumeration. The proof of the whole deployment model (old-or-new, recovery, nothing silently lost) is planned for 0.7.4. The filesystem driver, the CLI, the lock and inference are tested, not proved. [Guarantees](Guarantees) states each part precisely.

## Does Gripsack need root, a daemon or Docker?

No. It is one static binary that writes with your privileges into your home directory and its own state directory. Nothing runs in the background.

## How do I uninstall it?

Copies and blocks stay where they are. Links in your home directory point into Gripsack's state, so remove the ones you no longer want (or replace them with the files from your repository), then delete the state directory (`~/.local/share/gripsack` by default), the `~/.config/gripsack` link and the `grip` binary.

## I used 0.6x. How do I upgrade?

You start fresh. See [Migrating to 0.7](Migrating-to-0.7).
