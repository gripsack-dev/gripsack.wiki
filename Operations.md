# Operations

Where Gripsack keeps things, the knobs it has and what to do when something is stuck.

> Written for Gripsack 0.7, which is in development, from the behaviour of 0.63. Details marked *(check)* depend on the final 0.7 implementation.

## State on disk

| Path | Holds |
|---|---|
| `gripsack.toml`, `gripsack.lock` | Your declarations and pins, in your repository |
| `~/.local/share/gripsack` | The store, generations, journals, locks and run logs |

The state root is `$GRIPSACK_HOME` when set, otherwise `$XDG_DATA_HOME/gripsack`, otherwise `~/.local/share/gripsack`. Keep it private and intact:

- The **store** holds verified package content, sealed read-only and published by rename. A half-downloaded archive never becomes a package.
- A **generation** records the files, links and package roots of one apply. `current` selects one.
- The **journal** records prior state before each destination is changed. Recovery reads it after an interruption.

None of this is a cache. Reclaim space with `grip gc` (preview with `--dry-run`). Do not delete journals, manifests or store entries by hand.

Command links point into the store by absolute path. If you move the state root, apply again.

## Settings

`[workspace.settings]` in `gripsack.toml`:

| Key | Default | Meaning |
|---|---|---|
| `keep_generations` | Unlimited | Generations kept before `grip gc` may reclaim older ones |
| `acquisition_jobs` | `2` | Downloads at once *(check)* |
| `download_limit_bytes` | 512 MiB | Largest download per payload *(check)* |
| `expanded_limit_bytes` | 4 GiB | Largest unpacked size per payload *(check)* |
| `archive_entry_limit` | 100000 | Most entries in one archive *(check)* |
| `decoder_memory_bytes` | 128 MiB | Decompressor memory budget *(check)* |

Limits fail closed: exceeding one aborts that package and publishes nothing.

`[workspace.capture]` `exclude` lists paths Gripsack skips when it reads the repository. Entries are literal subtrees or globs with `*`, `?` and whole-component `**`. Git ignore rules are not consulted.

## Network

| Variable | Purpose |
|---|---|
| `GITHUB_TOKEN`, then `GH_TOKEN` | Credentials for github.com and api.github.com only |
| `GITHUB_ENTERPRISE_TOKEN`, then `GH_ENTERPRISE_TOKEN` | Enterprise credentials, with `GH_HOST` or `GITHUB_HOST` naming the host |
| `HTTPS_PROXY`, `NO_PROXY` | Proxy policy |
| `SSL_CERT_FILE` | A corporate CA bundle |

Tokens are never forwarded across hosts or from HTTPS to HTTP on a redirect. Gripsack does not read the `gh` credential store.

**GitHub API budget.** Without a token Gripsack sends at most one API request per minute with a burst of five, matching GitHub's anonymous limit of 60 per hour. With a token the budget is 30 per minute. Rate-limit headers from GitHub override the local estimate, and at zero remaining nothing is sent until the reset time. Set a token if you track more than a few releases.

Downloads are hashed into a private spool and verified before they are unpacked. Transient failures are retried a bounded number of times. Authentication, certificate and checksum failures are not retried.

## Updating pins

```sh
grip update --check    # report only: exit 0 current, 1 changes, 2 could not finish
grip update            # move every floating pin and write the lock
grip update NAME       # move one package
```

Review the lock diff before you apply. An update never deploys files and never runs hooks.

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

The next apply or rollback reconciles first. It compares the `current` selection with the previous and target selections recorded in the journal:

- **Not committed**: prior state is restored from the journal where that is safe. A destination you edited since the crash is kept, with a warning.
- **Committed**: the switch landed. Cleanup finishes; the generation is not rolled back.
- **Ambiguous**: it stops and changes nothing.

Recovery also refuses, keeping the journal, when it cannot tell what is at a destination, for example when a directory or a device now stands where the interrupted run wrote a file. The error names the destination. Move the obstacle aside and run the command again. Do not delete the journal to get unstuck. `grip gc` refuses while a journal is pending.

## Verifying the store

```sh
grip store-verify            # re-hash everything kept; reports problems
grip store-verify --repair   # remove corrupt entries so the next apply fetches them again
```

## Hooks

Hooks run after the new generation is current. A failing hook is reported and does not undo the generation. Delivery is recorded durably, so an interrupted hook can run again: write hooks that are safe to run twice. Hooks run with your privileges, and rollback does not undo what they did.

## Diagnosing

- `grip doctor` checks the installation and reports bad recovery evidence without repairing it.
- `grip why-owns PATH` says which profile owns a deployed path.
- `grip check` validates the file and points at the offending line.
