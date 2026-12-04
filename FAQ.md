# FAQ

> Answers describe Gripsack 0.7, which is in development. The last release is 0.63.0.

## What is Gripsack for?

Three things: tools pinned from GitHub releases, Git and Conda; named environments for `grip run` and `grip shell`; and files in your home directory that Gripsack owns explicitly, with a plan before each change, a generation after it and a rollback. All of it is declared in one `gripsack.toml`.

## What is it not for?

It is not an operating-system package manager: keep apt, dnf or pacman for the OS. Since 0.7 it also does not run services, schedule jobs, run tasks or evaluate code. Those are done with Compose, systemd, `just` or `make`, and a generator of your choice. [Outside Gripsack](https://gripsack.dev/outside.html) has a recipe for each.

## Which platforms?

Linux x86_64 and WSL2. Native Windows, macOS and ARM are not supported. Dynamically linked packages still have to match the libc and kernel of the machine they run on.

## Is it ready?

It is alpha software. Keep an independent backup of anything irreplaceable.

## How does it compare with other tools?

| Tool | Focus | Compared with Gripsack |
|---|---|---|
| chezmoi | Dotfiles with templates | Deeper templating. Gripsack has per-file ownership modes, drift detection, generations and rollback, and pins tools in the same file |
| GNU Stow | Symlink farms | Smaller and simpler. `ownership = "symlink"` is the equivalent; tracked copies and managed blocks cover files that symlinks cannot |
| mise | Tool versions and tasks | Focused on language runtimes. Gripsack pins arbitrary release archives and whole Conda solves, and deploys through generations |
| Nix with Home Manager | Declarative packages and home configuration | A far larger ecosystem and its own language. Gripsack is one static binary and a TOML file, and takes packages from upstream archives and Conda |
| apt, dnf, pacman | Distribution packages | The OS layer, which Gripsack stays out of |

These are differences of scope. The tools combine fine.

## Why TOML and not a programming language?

Earlier releases used TypeScript evaluated by a bundled Deno. Converting a real, large configuration showed that it was plain data: the helper functions only expanded to fixed tables. A data file needs no runtime download, no sandbox and no second language, and its errors point at a line. The comparison with JSON, CUE, KDL, YAML and others is in [#463](https://github.com/gripsack-dev/gripsack/issues/463).

## My configuration is repetitive. Where are the loops?

There are none. Write the tables out, or write a small program that prints `gripsack.toml` and commit its output. Gripsack never runs a generator. [Example](https://gripsack.dev/outside.html#generated-configuration).

## How do I handle machines that differ?

Declare one profile per machine and apply it by name (`grip apply laptop`). There are no host conditions in the file.

## Where do versions live?

Only in `gripsack.lock`. A declaration says where a tool comes from; `grip update` resolves it and writes the exact version and hash. Nothing changes until you run `grip update` again, and `grip update NAME` moves one package.

## What happens to a file I edit after it was deployed?

It depends on its ownership. A `symlink` points at read-only content, so you edit the source in your repository and apply. A `tracked_copy` is a real file: Gripsack notices the edit and leaves it alone on apply and on rollback. To keep the edit, copy it back into the repository and apply. A `managed_block` owns only the text between its markers.

## Something already exists at a destination. What now?

`grip apply` refuses to overwrite a file it did not write. Use `grip adopt PATH` to bring the existing file into the workspace, or review `grip plan PROFILE --take-over` and then apply with `--take-over`.

## Does rollback undo everything?

It restores managed files and command links to what a kept generation recorded, from retained bytes. It does not undo what a hook did, what a program you ran did, or changes to a database.

## What does "proved" mean here?

The rules for commit and recovery, ownership, rollback, garbage collection and journal ordering are a dependency-free Rust crate. Each release translates that crate to Lean 4 and checks proofs about it. The filesystem, the CLI and the rest of the program are tested, not proved. [Guarantees](Guarantees) states each part precisely.

## Does Gripsack need root, a daemon or Docker?

No. It is one static binary that writes with your privileges into your home directory and its own state directory. Nothing runs in the background.

## How do I uninstall it?

Deployed files stay where they are. Remove command links and symlinks you no longer want, delete the state directory (`~/.local/share/gripsack` by default) and delete the `grip` binary.

## I used 0.6x. How do I upgrade?

You start fresh. See [Migrating to 0.7](Migrating-to-0.7).
