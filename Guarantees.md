# Guarantees

Gripsack changes files you care about. This page says what protects them: what is proved, what is tested, what is assumed and what is not claimed. If a sentence here is not true of the released code, that is a bug.

> Written for Gripsack 0.7, which is in development, from the deployment model of the accepted [0.7 RFC](https://github.com/gripsack-dev/gripsack/pull/491). 0.7 replaces the undo journal of 0.6x with a smaller model, so this page differs from the 0.63 documentation. Where a proof is planned and not yet done, it says so.

## The idea

The product was made easy to prove, instead of proving a complex product. Deployment is a store, one pointer and a small decision:

1. **Store.** Every object is immutable and named by its SHA-256: tool trees, file contents, and files Gripsack displaced.
2. **Generation.** One manifest: for each destination its mode, digest, executable bit and the digest of what it displaced, if anything. A generation never changes.
3. **Pointer.** `current` is a link to one generation, replaced by one atomic rename.
4. **Stable links.** A linked destination in your home directory points through `current`. Its target never changes, so switching generations switches every linked file and command in one rename, with no write in your home directory.
5. **Converge.** What remains is links to add or remove, and `copy` and `block` content. Each destination is reconciled by one pure decision and one atomic step, and reconciling twice changes nothing.

## What apply does

1. **Stage.** Fill the store, write the generation, check every destination. If one holds a file Gripsack does not own, refuse now. Nothing outside the state directory has changed.
2. **Commit.** Move `current`. From here the manifest it names is the only truth.
3. **Converge.** Bring each destination in line with the manifest.
4. **Run hooks** that are new or changed. Hook failures are reported and never undo the generation.

Recovery is "converge again". Rollback is "move the pointer to an older generation, converge". There is no undo journal, no capture of prior state and no cleanup order to get right.

The decision for one destination, between the generation left (`from`) and the generation entered (`to`):

| What is there | In `to` | Not in `to`, in `from` |
|---|---|---|
| Nothing | Install | Nothing to do |
| Gripsack's own: the stable link, or bytes equal to `from`'s digest | Install `to` | Remove, and put back what `from` displaced |
| Bytes equal to `to`'s digest, in any form | Install. Nothing can be lost: the bytes are in the store | |
| Anything else | Leave it and report drift. With `--take-over`, move it into the store as displaced, then install | Leave it |

**Displace, never destroy.** No step unlinks or overwrites user-visible bytes in place. An install into an occupied destination exchanges the new object in atomically and then examines what came out. If it is not what the decision expected, a concurrent writer raced the check: the object goes into the store as displaced and is reported.

## What is proved

The release gate uses [Charon and Aeneas](https://github.com/AeneasVerif/aeneas) to translate the dependency-free Rust crate [`gripsack-kernel`](https://github.com/gripsack-dev/gripsack/tree/main/crates/gripsack-kernel) to Lean 4. It rejects drift from the checked-in translation, builds the [proofs](https://github.com/gripsack-dev/gripsack/tree/main/proofs), and audits their axioms.

Four pure functions are the production code under proof: the decision table above, the managed-block splice, the retained set and deletion set of garbage collection, and generation numbering.

In 0.7.0:

- **Managed blocks: proved.** Installing or removing a block leaves every byte outside its markers unchanged.
- **Garbage collection: proved** relative to the list of roots it is given. `grip gc` deletes no object that a kept generation, a displaced entry of one, or a listed running `grip run` or `grip shell` needs. Gathering that list is tested.
- **Generation numbering: proved.** "Generation 7" means one thing forever.
- **The decision table: checked by exhaustive enumeration**, not yet by proof.

Planned for 0.7.4 ([#490](https://github.com/gripsack-dev/gripsack/issues/490)), without changing behaviour: a closed Lean model that contains the user and the crash as operations, and these theorems over every interleaving of apply, rollback, `gc`, edits by you or any application, and crashes:

| | Statement |
|---|---|
| T1 Old or new | Every destination holds what the old generation put there, what the new one puts there, or something an edit put there. Never a partial write and never a third generation |
| T2 Recovery | From any reachable state, converging every destination reaches a state where each one equals the new generation's entry or is reported as drifted. Doing it again changes nothing |
| T3 Nothing silently lost | Whenever Gripsack replaces or removes an object at a destination, its bytes are in the store: under a kept generation, or as displaced and reported |
| T4 Atomic switch | For a destination linked in both generations, the bytes read through it change exactly at commit |
| T5 Collection is safe | `gc` deletes nothing reachable from a kept generation, a displaced entry or a running process |
| T6 Blocks | Installing or removing a block leaves every byte outside it unchanged |
| T7 Idempotence | Applying a manifest equal to the current one creates no generation and writes nothing |

## What is tested, not proved

- **The driver.** The code that performs the renames is tested against the model by cutting it at every step.
- **Reading `gripsack.toml`, the lock, inference, discovery and shell activation.** These get no proofs. The lock's digests are checked on every fetch, which is the guarantee.
- **Content integrity.** Downloads are hashed and verified before extraction, and store objects are named by their hash.
- **The product.** End-to-end tests run the real binary.

## What is assumed

- `rename` and `renameat2` replace or exchange a name atomically within a filesystem.
- Data is durable after `fsync` of the file and of its directory, and stage syncs before commit.
- One Gripsack command at a time changes a home, enforced by a lock.
- Equal SHA-256 digests mean equal bytes.
- Only Gripsack writes under its state directory.
- The translation tools and Lean's kernel are correct. Running the program adds the Rust compiler, Linux and the hardware.

These hold for ordinary disk-backed Linux filesystems. A destination on a filesystem without atomic rename, such as a Windows volume mounted in WSL2 (`/mnt/c`), is deployed on a best-effort basis, and `grip status` says so.

## What is not claimed

- **Effects outside managed files.** Hooks and the programs you deploy have arbitrary effects and no guarantee. Rollback does not undo them.
- **Tampering by the same user or by root** with the state directory. `grip doctor --store` can detect a changed object after the fact.
- **Secrecy.** The store is not a secret store.
- **Other platforms.** Linux x86_64 and WSL2 only.

Deleting the state directory loses the rollback history and the displaced files, and nothing else: tools come back from the lock, files from the workspace.

## Further reading

- The [0.7 RFC](https://github.com/gripsack-dev/gripsack/pull/491): deployment model, Lean model, and what was removed from the kernel
- [Verified foundation RFC](https://github.com/gripsack-dev/gripsack/blob/main/docs/rfcs/2026-11-08-verified-foundation.md): the rings, toolchain and gate, which stay
- [Proof sources](https://github.com/gripsack-dev/gripsack/tree/main/proofs)
- [Operations](Operations) for what to do after an interrupted apply
