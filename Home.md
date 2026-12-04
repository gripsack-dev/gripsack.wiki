# Gripsack wiki

Gripsack is one small `gripsack.toml` with two uses. In a repository it is a project: `grip shell` opens a shell with its tools. In your dotfiles it is your home: `grip apply` deploys tools and files to your home directory, with a plan before every change and a generation to roll back to. One line names a tool, and `gripsack.lock` pins every byte.

**[gripsack.dev](https://gripsack.dev)** is the short documentation: what Gripsack is, [getting started](https://gripsack.dev/start.html), the [reference](https://gripsack.dev/reference.html) for `gripsack.toml`, the lock and the CLI, and how to do services, schedules, tasks and PyPI packages [outside Gripsack](https://gripsack.dev/outside.html).

This wiki holds everything else.

| Page | What is in it |
|---|---|
| [Changelog](Changelog) | What changed in each release, starting with 1.0 |
| [Migrating to 1.0](Migrating-to-1.0) | 1.0 is a fresh start. What was removed and how to move over |
| [FAQ](FAQ) | Short answers: scope, platforms, how it compares, common surprises |
| [Multiple machines](Multiple-machines) | One repository for every machine: layers, `home.NAME/` overlays, mirrors and corporate networks, secrets, setting up a new or rebuilt machine, one lock |
| [Validating configs](Validating-configs) | Checking configuration files before you commit them, with each application's own checker |
| [Operations](Operations) | State on disk, settings and limits, network and tokens, logs, recovery |
| [Guarantees](Guarantees) | What is proved, what is tested, what is assumed and what is not claimed |
| [Design history](Design-history) | Where the RFCs, decisions and reviews live |
| [Changelog, 0.50 to 0.63](Changelog-0.50-to-0.63) | Release summaries from before the 1.0 simplification |

> **Status.** Gripsack 1.0 is in development on the `release/1.0.0` branch. The last release is 0.63.0, which is configured with `gripsack.ts`. Pages here describe 1.0 unless they say otherwise. Design: the [1.0 RFC](https://github.com/gripsack-dev/gripsack/pull/491). Plan and progress: [#470](https://github.com/gripsack-dev/gripsack/issues/470).

Found a mistake? Open an [issue](https://github.com/gripsack-dev/gripsack/issues).
