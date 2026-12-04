# Guarantees

Gripsack changes files you care about. This page says what protects them: what is proved, what is tested, what is assumed and what is not claimed. If a sentence here is not true of the released code, that is a bug.

> Carried over from the 0.63 documentation and trimmed for 0.7, which is in development. The proof gate is unchanged by 0.7 except that the TLAPS proofs are deleted; the Lean proofs remain.

## The idea

Decisions are separated from effects. A small kernel sees typed observations, not files: it decides whether an observed object may be replaced, which generation committed, and what may be deleted. It cannot establish that the host read the right object, that a sync reached the disk, or that another process stayed out of the way.

| Layer | What lives there | How it is checked |
|---|---|---|
| Kernel | Decisions about commit, ownership, retention and lock publication | Lean 4 proofs over a translation of the shipped Rust |
| Protocol | State machines for apply, rollback, recovery, GC, journaling and hooks | Proofs of ordering and of journal evidence surviving modeled crashes; crash-injection tests |
| Host | Filesystem and process operations, locks, store formats | Persistence and fault-injection tests under stated filesystem assumptions |
| Edge | Reading `gripsack.toml`, downloads, archives, Conda | Typed validation, hash-verified bytes, fuzzing |
| Product | The `grip` commands | End-to-end tests against the real binary |

## What apply does

1. **Realize packages** into the read-only store. Content is verified, sealed and published by rename.
2. **Journal** a durable run marker and, for each destination, its prior state and the intended change, before that destination is touched.
3. **Write the destination** after a final re-check. If it no longer matches what was observed, stop instead of overwriting.
4. **Flip `current`** with one atomic rename. This is the commit point.
5. **Run hooks.** Hook failures are reported and never roll the committed generation back.

Destination writes are not atomic across a whole profile: a program reading its configuration during step 3 can see one new file before its sibling.

## What is proved

The release gate uses [Charon and Aeneas](https://github.com/AeneasVerif/aeneas) to translate the dependency-free Rust crate [`gripsack-kernel`](https://github.com/gripsack-dev/gripsack/tree/main/crates/gripsack-kernel) to Lean 4. It rejects drift from the checked-in translation, builds the [proofs](https://github.com/gripsack-dev/gripsack/tree/main/proofs), and audits their axioms. Deliberately broken variants of the kernel must fail their designated theorems.

- **Commit classification.** After an interruption, recovery compares `current` with the previous and target selections recorded by the interrupted transaction. It is *committed* exactly when `current` equals the target, *uncommitted* exactly when the run was fresh with no `current` or `current` equals the previous selection, and *ambiguous* otherwise, which stops every further change. A higher generation number never grants authority; only identity does.
- **Ownership and drift.** A whole-file write is authorized only over absence, over what Gripsack last wrote there, or over an object you explicitly took over. The switch is authorized only after every destination has settled.
- **Managed blocks.** Replacing a block preserves every byte outside its markers. Applying the same block twice changes nothing. Removal requires the block to be intact.
- **Rollback.** A restore installs the identity the target generation recorded (bytes and mode, or link target) from retained content, only over absence or Gripsack's own write. If the host cannot reproduce that identity, rollback refuses before the switch.
- **Garbage collection.** GC refuses while recovery or hook delivery is pending. It never retires the current generation and deletes a store object only if no kept generation or recovery root names it.
- **Journal order.** A record is staged, its file synced, its name published and its directory synced, in that order. A destination write is commanded only after the host acknowledges that the intent is durable.
- **Crash evidence.** Before a journaled file is replaced, the run marker, the entry and the prior content are readable after process death and in every power-loss image the storage model allows. Recovery does not discard that evidence just because it sees a later edit.
- **Hooks.** Before each hook the machine requires a durable start record and an observation that its generation is still current.
- **Updates.** `grip update` writes a lock only when every selected package was checked, none failed and something changed.

## What is tested, not proved

- **Crash safety end to end.** Tests run the kernel machines against a crash-injecting in-memory filesystem: interrupt a rollback, interrupt recovery again, then check that each destination holds its prior or its target. This exercises the composition for those runs. It is not a theorem about every crash history on a real disk.
- **Directory changes.** The directory protocol is host code, checked by end-to-end tests.
- **Content integrity.** Downloads are hashed and verified before extraction; the store is sealed read-only and published by rename.

## What is assumed

- `rename` within a directory is atomic and replaces the target.
- File data is durable after `fsync` of the file, and a name after `fsync` of its parent directory.
- A kill loses nothing already in the page cache. A power loss may lose any operations not yet made durable.
- One Gripsack command at a time changes a home, enforced by an advisory lock.
- Equal SHA-256 digests mean equal bytes.
- The translation tools and Lean's kernel are correct. Running the program adds the Rust compiler, Linux and the hardware.

These hold for ordinary disk-backed Linux filesystems. On tmpfs a reboot discards everything. In WSL2, a mounted Windows volume (`/mnt/c`) does not give the same persistence or name matching as the guest filesystem.

## What is not claimed

- **The external-writer window.** Another process can change a destination between Gripsack's final re-check and its rename. That edit can be lost.
- **Effects outside managed files.** Hooks and the programs you deploy are not transactions. Rollback does not undo them.
- **Liveness.** The proofs say what recovery may leave behind, not that it always completes.
- **Tampering by the same user or by root** with the store, journals or records. `grip store-verify` can detect a changed payload after the fact.
- **Other platforms.** Linux x86_64 and WSL2 only.

## Further reading

- [Verified foundation RFC](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-11-08-verified-foundation.md) and its tracking issue [#306](https://github.com/gripsack-dev/gripsack/issues/306)
- [Proof sources](https://github.com/gripsack-dev/gripsack/tree/main/proofs)
- [Operations](Operations) for what to do after an interrupted apply
