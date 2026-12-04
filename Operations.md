# Operations

Where Gripsack keeps things, the knobs it has and what to do when something is stuck.

> Written for Gripsack 0.7, which is in development, from the accepted [0.7 RFC](https://github.com/gripsack-dev/gripsack/pull/491) and, for network and logs, the behaviour of 0.63. Details marked *(check)* depend on the final 0.7 implementation.

## State on disk

| Path | Holds |
|---|---|
| `gripsack.toml`, `gripsack.lock` | What you want and the exact pins, in your repository |
| `~/.config/gripsack` | The home workspace, usually a link to your dotfiles repository |
| `~/.local/share/gripsack` | Gripsack's own state. `GRIPSACK_HOME` moves it |

Inside the state directory:

| Path | Holds |
|---|---|
| `format` | `1`. State without it predates 0.7 and is refused with one message: move the directory away and apply again |
| `store/` | Immutable objects named by SHA-256: tool trees, file contents, and files Gripsack displaced |
| `generations/N/manifest` | Every destination of generation N with its mode, digest, executable bit and what it displaced; the generation's tools, hooks, environment name and download mirrors |
| `generations/N/home/`, `bin/`, `session/` | Links into the store, derived from the manifest |
| `current` | A link to one generation. Links in your home directory point through it |
| `pending` | The generation being left while an apply is unfinished |
| `roots/` | What known projects and running `grip run` and `grip shell` processes still need. `grip gc` reads it |

Links in your home directory point at `current/…` inside the state directory by absolute path. If you move the state directory, apply again.

Deleting the state directory loses the rollback history and the displaced files, and nothing else: tools come back from the lock and files from the workspace. Do not delete parts of it by hand. Reclaim space with `grip gc` (preview with `--dry-run`; `--keep N` keeps fewer generations).

## Settings

`[home]` in the home workspace's `gripsack.toml`:

| Key | Default | Meaning |
|---|---|---|
| `keep_generations` | `5` | Generations kept. `grip apply` prunes beyond it |
| `exclude` | None | Globs under `home/` that are not deployed |

`[defaults] libc` (`"musl"` or `"gnu"`, default `"musl"`) sets which kind of release file is preferred for the whole file. It only matters when a tool is locked.

Download, archive and concurrency limits are not in the file, because a cloned project must not be able to raise them. They are `GRIPSACK_*` environment variables *(check: the names are fixed with the 0.7.0 release)*. Limits fail closed: exceeding one aborts that tool and publishes nothing.

## Network

| Variable | Purpose |
|---|---|
| `GITHUB_TOKEN`, then `GH_TOKEN` | Credentials for github.com and api.github.com only |
| `GITHUB_ENTERPRISE_TOKEN`, then `GH_ENTERPRISE_TOKEN` | Enterprise credentials, with `GH_HOST` or `GITHUB_HOST` naming the host |
| `HTTPS_PROXY`, `NO_PROXY` | Proxy policy |
| `SSL_CERT_FILE` | A corporate CA bundle |

A company mirror is not a variable. It is a `mirrors` table in the home workspace's `gripsack.toml`, usually in the layer of the work machines: URL prefixes are rewritten when fetching, and the lock keeps the upstream URLs and digests. See [Mirrors and corporate networks](Multiple-machines#mirrors-and-corporate-networks).

Tokens are never forwarded across hosts or from HTTPS to HTTP on a redirect. Gripsack does not read the `gh` credential store.

**GitHub API budget.** Without a token Gripsack sends at most one API request per minute with a burst of five, matching GitHub's anonymous limit of 60 per hour. With a token the budget is 30 per minute. Rate-limit headers from GitHub override the local estimate, and at zero remaining nothing is sent until the reset time. Set a token if you track more than a few releases.

Downloads are hashed into a private spool and verified before they are unpacked. Transient failures are retried a bounded number of times. Authentication, certificate and checksum failures are not retried.

## Locking and updating

```sh
grip lock              # complete the lock: resolve tools that are new or whose line changed
grip lock --check      # exit 1 if the lock would change
grip update --check    # report what would move; exit 1 if anything would
grip update            # move every pin and print name old → new
grip update NAME       # move one tool
```

Any command that needs the lock completes it first and moves no existing pin. Pass `--locked` in CI to make that an error instead. Review the lock diff before you apply. Neither command deploys files or runs hooks. Exit status is 0 for success, 1 when a `--check` found a difference and 2 for anything else.

## Run logs

Each command writes a structured log:

```text
~/.local/share/gripsack/runs/<run-id>.jsonl
~/.local/share/gripsack/runs/latest          -> the newest log
```

The directory is created `0700` and logs `0600`. The newest 100 completed logs are kept. Each line is a JSON event with a timestamp, level, message and the span it belongs to:

```sh
L=${GRIPSACK_HOME:-${XDG_DATA_HOME:-$HOME/.local/share}/gripsack}/runs/latest
jq -c 'select(.level == "ERROR")' "$L"
jq -c 'select(.fields.code != null)' "$L"
```

`GRIPSACK_LOG=debug` raises console verbosity. Logs are for diagnosis: recovery and garbage collection never read them. Check a log for private paths before sharing it.

## Waiting on another grip

One command at a time may change a home. A command that has to wait says so and then blocks:

```text
waiting for the gripsack lock (held by pid 4242: grip update)…
```

## After an interrupted apply

`grip apply` has three steps: stage (fill the store, write the generation, check every destination), commit (move `current`), converge (bring the destinations in your home directory in line).

- **Interrupted or refused before commit**: nothing outside the state directory has changed. Run the command again.
- **Interrupted after commit**: the new generation is current. The next `grip` command finishes converging it; converging twice changes nothing. `grip rollback` is available afterwards.

There is no journal to keep or clear. A destination that holds something Gripsack does not recognise is left as it is and reported as drift. You then choose: leave it, make your version the source (`grip adopt PATH`, from 0.7.1), or `grip apply --take-over PATH`, which keeps your version in the store and puts it back on rollback.

A destination on a filesystem without atomic rename, such as a Windows drive mounted in WSL2, is deployed on a best-effort basis, and `grip status` says so.

## Verifying the store

```sh
grip doctor --store            # re-hash everything kept; reports problems
grip doctor --store --repair   # drop corrupt entries so the next sync or apply fetches them again
```

## Hooks

A hook runs after the new generation is current, when the hook is new or its script, variables or tools changed, in name order. A failing hook is reported and does not undo the generation. A hook may run again after an interruption: write hooks that are safe to run twice. Hooks run with your privileges, and rollback does not undo what they did.

## Diagnosing

- `grip check` validates the file and the lock offline, for every environment, and points at the offending line. It does not look inside your configuration files: see [Validating configs](Validating-configs).
- `grip status` shows the home generation and the lock at a glance; `grip status PATH` says who owns a deployed path. Per-destination drift arrives in 0.7.3.
- `grip doctor` checks the installation.
