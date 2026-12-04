# Design history

Design reasoning is kept with the source, not copied here. This page says where to look.

## Where decisions are recorded

| What | Where |
|---|---|
| RFCs: one dated document per design, with status and implementation state | [`docs/rfcs/`](https://github.com/gripsack-dev/gripsack/tree/main/docs/rfcs) and its [registry](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/README.md) |
| Work items and owner decisions | [Issues](https://github.com/gripsack-dev/gripsack/issues) and [milestones](https://github.com/gripsack-dev/gripsack/milestones) |
| Design reviews | [`docs/reviews/`](https://github.com/gripsack-dev/gripsack/tree/main/docs/reviews) |
| How to propose a change | [Contributing](https://github.com/gripsack-dev/gripsack/blob/main/CONTRIBUTING.md) and [Governance](https://github.com/gripsack-dev/gripsack/blob/main/GOVERNANCE.md) |

An RFC records a design and why it was chosen. It is not a statement that the design shipped: the registry gives each one a decision (`accepted`, `rejected`, `superseded`) and an implementation state.

## The 1.0 simplification

The rewrite was planned as 0.7 and renamed 1.0 before release, because semver orders 0.7.0 below the current 0.63.0. Some RFC titles and branch names still say 0.7.

| Decision | Record |
|---|---|
| The final 1.0 design: the `gripsack.toml` schema, the lock, the commands, the state and the deployment model | [1.0 RFC](https://github.com/gripsack-dev/gripsack/pull/491), tracked in [#470](https://github.com/gripsack-dev/gripsack/issues/470) |
| What Gripsack keeps, removes and will not add, with the owner's dated answers | [#455](https://github.com/gripsack-dev/gripsack/issues/455) |
| `gripsack.toml` replaces TypeScript; why TOML and not JSON, CUE, KDL or YAML | [#463](https://github.com/gripsack-dev/gripsack/issues/463) |
| Removing Deno and the SDK | [#464](https://github.com/gripsack-dev/gripsack/issues/464) |
| Services leave; a `compose.yaml` is an ordinary file | [#324](https://github.com/gripsack-dev/gripsack/issues/324) |
| The scheduled-job runtime leaves; systemd units are ordinary files | [#450](https://github.com/gripsack-dev/gripsack/issues/450) |
| `grip task` retires; `grip run` and `grip shell` stay | [#466](https://github.com/gripsack-dev/gripsack/issues/466) |
| `snapshot`, `diff` and saved plans leave; `grip plan` is the review | [#465](https://github.com/gripsack-dev/gripsack/issues/465) |
| griplint, fetch plugins and package sharing leave | [#451](https://github.com/gripsack-dev/gripsack/issues/451), [#452](https://github.com/gripsack-dev/gripsack/issues/452), [#453](https://github.com/gripsack-dev/gripsack/issues/453) |
| A real configuration converted to TOML: 463 lines as the first candidate, 61 in the final format | [The candidate](https://github.com/tknawara/dotfiles/tree/chore/toml-migration-candidate/proposals/toml); the final file is in the [1.0 RFC](https://github.com/gripsack-dev/gripsack/pull/491) |
| Release-file choice: `asset` globs and `[defaults] libc` | [#320](https://github.com/gripsack-dev/gripsack/issues/320) |
| Several machines: a machine is an applied environment, `extends`, `home.NAME/`, the reserved name `default`, one block marker, one lock, download mirrors (D-0015 to D-0021, accepted 2026-12-04) | [#517](https://github.com/gripsack-dev/gripsack/pull/517); guide: [Multiple machines](Multiple-machines) |
| The shell's name in the prompt: `GRIPSACK_SHELL` and `GRIPSACK_ROOT` | [#513](https://github.com/gripsack-dev/gripsack/issues/513) |
| Pixi lock import leaves | [#472](https://github.com/gripsack-dev/gripsack/issues/472) |

The principle behind all of them, in the owner's words: keep the capability, but put it in the right tool outside Gripsack instead of inside it as a subsystem.

## Earlier milestones

| Period | Theme | Start here |
|---|---|---|
| 2026-08 | Store, ownership, generations; sources and the lock | [Architecture](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-08-22-architecture.md), [Sourcing](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-08-22-sourcing.md) |
| 2026-09 | The deploy journal and provable transactions | [Deploy journal](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-09-02-deploy-journal.md), [Provable transactions](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-09-04-provable-transactions.md) |
| 2026-10 | One workspace as the product | [Workspace-only product](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-10-27-workspace-only-product.md) |
| 2026-11 | The kernel proved in Lean | [Verified foundation](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-11-08-verified-foundation.md), [#306](https://github.com/gripsack-dev/gripsack/issues/306) |
| 2026-12 | The 1.0 simplification and its final design | [#455](https://github.com/gripsack-dev/gripsack/issues/455), [1.0 RFC](https://github.com/gripsack-dev/gripsack/pull/491) |

Many early RFCs describe features that 1.0 removes (tasks, services, schedules, plugins, the TypeScript front end). They stay in the repository as history; their registry rows say `removed`.

## What each release changed

See the [Changelog](Changelog).
