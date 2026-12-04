# Changelog

What changes for you in each release. Design reasoning is in the [design history](Design-history). Releases before 0.7 are summarised in [Changelog, 0.50 to 0.63](Changelog-0.50-to-0.63).

## 0.7.0 (in development): one static file

Not released yet. This entry is the plan of record from [#455](https://github.com/gripsack-dev/gripsack/issues/455) and will be corrected against the release when it is tagged.

0.7 is a breaking simplification. Gripsack keeps three things: pinned tools, named environments and owned files with plan, generations and rollback. Everything else is removed, and nothing from an earlier release carries over. See [Migrating to 0.7](Migrating-to-0.7).

### Changed

- **Configuration is `gripsack.toml`.** One static TOML file replaces `gripsack.ts`, the TypeScript SDK and `env.toml`. It has no includes, conditions, loops or variables. Unknown keys, duplicate names and dangling references are reported with the line in the file. ([#463](https://github.com/gripsack-dev/gripsack/issues/463))
- **Hook bodies are files.** A hook names a script with `body_file`. The `` bash`…` `` and `` sh`…` `` literals are gone with the SDK.
- **No runtime is provisioned.** `grip` reads the file itself. Deno is no longer downloaded or run.
- **`grip plan` is the review step.** There is no saved plan to apply later.

### Removed

| Removed | Use instead |
|---|---|
| TypeScript SDK, Deno, `gripsack.ts` | `gripsack.toml`. For programmatic authoring, generate the file |
| Probes, `when`, `hasTag` | One profile per machine, or a generator |
| Evaluation trust and approval | Nothing is evaluated |
| `grip task` and the task graph | `just` or `make`, run with `grip run ENV -- just RECIPE` |
| Docker services: `grip up`, `grip down`, `grip services` | A `compose.yaml` deployed as an ordinary file, run with Docker Compose |
| Scheduled jobs: `grip jobs` | systemd `.service` and `.timer` units deployed as ordinary files |
| Package sharing: `grip package` | Share the repository and its `gripsack.lock` |
| `grip snapshot`, `grip diff`, `grip diff-config`, saved plans | `grip plan`, and `git diff` on the file and the lock |
| griplint configuration linters | The tool's own checker, in a recipe or in CI |
| `pluginFetch` and `gripfetch` plugins | The built-in sources |
| Explicit wheels in Conda environments | Conda packages |
| TLAPS proofs | The Lean proofs remain |

Recipes for the replacements are on [Outside Gripsack](https://gripsack.dev/outside.html).

### Kept

Sources from GitHub releases, Git and Conda with the lock as the only pin. Profiles with symlinks, tracked copies, managed blocks and trees, and drift preserved. Hooks. Environments, `grip run` and `grip shell`. Generations, rollback, `gc`, `store-verify`, `adopt`, `update`, `doctor`, `why-owns` and `self-update`. The Lean-proved kernel and its release gate.

### Compatibility

None, by decision. 0.7 does not read `gripsack.ts`, and it refuses state written by an earlier release with one message that tells you to start fresh.

## Earlier releases

- [Changelog, 0.50 to 0.63](Changelog-0.50-to-0.63): the summaries that were on the website.
- [`CHANGELOG.md` at core-v0.63.0](https://github.com/gripsack-dev/gripsack/blob/core-v0.63.0/CHANGELOG.md): the complete record.
- [Releases](https://github.com/gripsack-dev/gripsack/releases): downloads and checksums.
