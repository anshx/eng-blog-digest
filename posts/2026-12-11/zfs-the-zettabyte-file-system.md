---
title: "The Zettabyte File System"
source: https://web.mit.edu/6.1800/www/papers/zfs.pdf
author: Jeff Bonwick, Matt Ahrens, Val Henson, Mark Maybee, Mark Shellenbaum
company: Sun Microsystems
date_posted: 2004-03-01
date_digested: 2026-12-11
---

# The Zettabyte File System

## What's new to learn

1. **Copy-on-write (CoW) tree** — every write allocates new blocks and traces a new path from modified leaf to tree root; the old path remains valid until explicitly freed, so the filesystem never contains a partially-written state.
2. **Variable-width RAID-Z parity stripe** — eliminates the RAID-5 write hole by ensuring every write updates a full-width stripe atomically; because writes never touch existing stripes, there is no phantom-parity problem after a crash.
3. **Checksums stored in parent block pointers (not in the data block itself)** — this lets ZFS detect and self-heal silent data corruption ("bit rot") that RAID hardware cannot see, by cross-referencing redundant copies when a checksum mismatch fires.

## Prerequisites

- Inodes, block pointers, and superblocks — how traditional UNIX filesystems map a file to on-disk blocks.
- RAID-5 and the write hole — why a partial stripe update followed by a power failure leaves parity inconsistent with data.
- Merkle trees at the level of git objects — the idea that a hash stored in a parent node validates its children.
- Why fsync is necessary (and expensive) in traditional filesystems — the problem ZFS's CoW design solves.

## The core idea

Traditional filesystems update data *in place*: they overwrite the old block at the same location. This requires a separate journal or write-ahead log to recover from mid-write crashes. ZFS makes in-place update structurally impossible. Every write allocates a new block at a fresh location; the indirect blocks (the internal nodes of the file's block tree) are also re-allocated to point at the new data; that re-allocation propagates up to the pool's root object. The *uberblock* — a single 512-byte record that holds the root pointer — is then updated atomically. Because the old tree is never touched, any crash leaves the old tree intact, fully consistent, forever readable. The new tree becomes visible only when the uberblock swap succeeds.

This one invariant — *never overwrite, only allocate-new-then-repoint* — makes the following properties fall out for free:

| Property | Traditional FS | ZFS |
|---|---|---|
| Crash consistency | Journal/WAL + replay | CoW: old tree always intact |
| O(1) snapshots | Copy-all-blocks | Save old root pointer |
| O(1) clones | Full copy or reflink patch | Fork at root; diverge lazily |
| Self-healing | Out-of-band scrub only | Checksum mismatch → fetch redundant copy, re-verify |
| RAID write hole | Needs NVRAM or RAID-6 | Impossible: no partial stripe rewrites |

## Mechanics

### Block pointers and the Data Management Unit (DMU)

Every 128-byte block pointer in ZFS carries:
- **Three DVAs** (Device Virtual Addresses): vdev ID + offset for up to three redundant copies
- **Data size** (logical and physical, accommodating compression)
- **Checksum** of the pointed-to block — not the block's own checksum of itself
- **Birth transaction group** (txg): the TXG when this pointer was last written
- **Fill count**: number of live data blocks in the sub-tree (used by scrub to skip empty holes)

Files, directories, and pool metadata are all *DMU objects* stored in object sets. An object set is itself stored in the pool tree. Everything — user data and filesystem metadata — is a node in the same CoW tree.

### Transaction groups (TXGs)

Writes are batched into *transaction groups*, committed roughly every 5 seconds (or when the dirty-data threshold is hit). Within a TXG:
1. Writes land in RAM (the ARC write cache) and are tagged as dirty.
2. At commit time, ZFS walks the dirty list, allocates new block locations, and writes new blocks to disk.
3. Once all new blocks are durable, the **uberblock ring** (128 candidate slots) is updated: the new entry has a higher TXG counter, so it beats all previous entries in a tie-breaking scan on the next mount.
4. Old blocks enter a *pending free* list that is not processed until the next TXG, to prevent a concurrent reader from seeing freed blocks.

The uberblock ring is structurally the same as Raft's leader epoch: a monotonically increasing counter where higher wins, and state from an earlier epoch is implicitly superseded once a new epoch commits.

### Snapshots and clones

A **snapshot** (`zfs snapshot pool/dataset@name`) does exactly one thing: it retains a reference to the current dataset's root block pointer, preventing any CoW-freed blocks that the snapshot still references from being returned to the pool's free list. Creating a snapshot is O(1) — it is a pointer copy. Destroying a snapshot scans the diff between the snapshot's tree and the live tree and frees blocks that exist only in the snapshot.

A **clone** is a snapshot that is writable. It starts life sharing every block with its origin snapshot. As writes happen, new blocks are allocated and the clone's tree diverges from the snapshot's tree. Space consumption is proportional to divergence, not to the original dataset size. This is structurally identical to git's fork model: a branch starts at the same commit as its parent and diverges only as new commits are added.

### RAID-Z: eliminating the write hole by design

RAID-5 write hole: to update one data block you must recompute the parity block. If a power failure hits after the data write but before the parity write, the parity is now inconsistent with the data. Traditional RAID recovers using NVRAM-backed write journals or by accepting the risk.

ZFS's RAID-Z eliminates this at the filesystem level:
- Because ZFS never updates an existing block in place, it never updates an existing stripe in place. Every "update" is a new allocation at a new location.
- The new allocation is a **full-width stripe**: parity is computed across all data columns in one shot, and all columns (data + parity) are written as a single POSIX write-scatter operation.
- Stripe width is **variable**: a 512-byte write uses a narrow stripe (data column + parity column across 2 drives); a 128 KB write uses a wide stripe spanning all drives. Each write is a complete stripe, so there is never a partial state to recover from.

RAID-Z2 and RAID-Z3 extend this to double- and triple-parity (tolerating 2 or 3 simultaneous failures) using the same variable-width principle.

### End-to-end checksumming

Traditional RAID checksums are computed inside the RAID controller. The operating system sees only "clean" data; it cannot detect corruption that happened *above* the controller (in the HBA driver, the host bus, or the controller's RAM). This is the classic end-to-end argument violation: checking at the wrong layer.

ZFS stores each block's checksum **in its parent block pointer** — not in the block itself. When ZFS reads block B, it computes the checksum of B's raw bytes and compares it to the checksum stored in B's parent pointer. If they mismatch:
1. ZFS fetches the second (or third) redundant copy from a different DVA.
2. It recomputes the checksum of the redundant copy.
3. If the redundant copy is good, it transparently heals the bad copy in the background.
4. All of this happens without application involvement.

Because the checksum is in the *parent*, not the block, a corrupted metadata block is detected when its parent is read — which is what a periodic scrub (`zpool scrub`) forces by traversing the entire tree.

### The pool model and storage allocator

Traditional storage stacks: `application → VFS → ext4 → LVM → mdraid → HBA → disks`. Each layer duplicates concepts (extents in LVM, extents in ext4, stripe width in mdraid).

ZFS unifies these: a **pool** (zpool) is the single layer that owns raw devices (or partitions). **Datasets** (filesystems, volumes, snapshots) are sub-trees within the pool. All datasets share pool space without pre-allocation; there are no volume sizes to resize.

The pool allocator divides each device into ~200 **metaslabs**, each using a **space map**: a log-structured append-only record of allocations and frees, compacted periodically into an AVL tree in memory. This turns what would be a random-access allocation table into a sequential write workload — and it's the same log-structured trick that LSM trees use for write-heavy workloads.

## Where it breaks

1. **Fragmentation** — CoW always writes to free space. After heavy random in-place updates, the on-disk layout becomes fragmented. Sequential reads degrade. `zpool rebalance` helps but no live defragmentation exists.
2. **High RAM requirement** — the ARC (Adaptive Replacement Cache, the equivalent of a buffer pool) works best with 8–32+ GB of RAM. ZFS on memory-constrained systems performs poorly; the cache thrashes.
3. **Write amplification from deep CoW trees** — a 512-byte random write requires rewriting the data block + all indirect blocks up to the root (up to 4–5 extra writes on a large dataset). On spinning disk with many small random writes, this is expensive.
4. **Deduplication is memory-bound** — block-level dedup stores a 320-byte DDT (Dedup Table) entry per unique block in the ARC. A 1 TB pool with average 128 KB block size requires ~2.5 GB of DDT — most of which must be in RAM to avoid thrashing. In practice, dedup is rarely cost-effective.
5. **Pool is the unit of migration** — moving data between pools requires `zfs send/recv` (a full data copy). There is no equivalent of LVM's `pvmove`.
6. **No native encryption until OpenZFS 0.8 (2019)** — the original ZFS design omitted encryption. Applications needing encryption had to layer LUKS/geli beneath the pool, partially defeating the end-to-end checksum benefit.
7. **Snapshot accumulation** — snapshots are so cheap that administrators accumulate them without noticing. Each holds old blocks in the free list indefinitely. `zfs list -t snapshot` becoming pages long is a common operational problem.

## Why it works

The deeper principle: **immutable persistent data structures make consistency, versioning, and self-repair *structural properties* rather than add-on features**.

If you commit to never overwriting a block:
- **Consistency is free**: the most recently valid root pointer is always self-consistent; there is no log to replay.
- **Versioning is O(1)**: a snapshot is a tagged tree root; divergence is automatic because new writes create new paths.
- **Self-repair is automatic**: parent pointers carry checksums; a mismatch triggers background healing from redundant copies.
- **Atomic multi-block transactions fall out**: the entire dirty batch becomes durable when the uberblock pointer swaps — the same reasoning as a single-word CAS making a compare-and-swap atomic.

This principle appears in every system in the archive where "time travel" or "consistency without coordination" matters:

| System | Immutable unit | "Root pointer" | "Snapshot" |
|---|---|---|---|
| **ZFS** | 512-byte block | Uberblock (TXG counter) | Retained tree root |
| **Git** | Blob/tree/commit | Branch → commit SHA | Any commit SHA |
| **Apache Iceberg** | Parquet data file | Metadata snapshot + manifest | Snapshot ID |
| **Kafka** | Log segment | Consumer offset | Any offset |
| **PostgreSQL** | Heap tuple (xmin/xmax) | Active transaction set | MVCC snapshot |
| **Snowflake** | S3 micro-partition | Table version | Clone = new metadata pointer |
| **Delta Lake** | Parquet file | `_delta_log/` transaction log | MVCC transaction ID |

The uberblock ring is structurally identical to Raft's monotonic term: both use a simple counter where the highest value wins and all lower values are superseded. The difference is that Raft replicates the counter across machines while ZFS persists it across power cycles — but the fundamental mechanism (append-new-epoch, invalidate-old-epoch) is the same.

The checksum-in-parent design is a direct application of the **End-to-End Argument** (covered in this archive): checking data integrity at the layer that uses the data (the filesystem) rather than at the layer that stores it (the RAID controller) is the only check that is complete. A RAID controller sees clean data; ZFS sees what actually reached the application buffer.

## Going deeper

1. **"OpenZFS Basics" by Matt Ahrens and George Wilson (USENIX LISA 2013)** — a 90-minute deep dive into the pool allocator, metaslabs, and space maps; the best technical walkthrough of the internals beyond the original paper.
2. **OpenZFS source code** (`github.com/openzfs/zfs`) — `module/zfs/dmu.c` for the Data Management Unit, `module/zfs/spa.c` for the Storage Pool Allocator, `module/zfs/vdev_raidz.c` for RAID-Z geometry — each file is well-commented and matches the paper's vocabulary exactly.
3. **"ZFS Dedup" by Matt Ahrens (Oracle blog, 2009)** — explains the DDT design and why per-block dedup is memory-bound; a worked example of why the pool model's global address space enables dedup to work at all, and why it's usually not worth it.
