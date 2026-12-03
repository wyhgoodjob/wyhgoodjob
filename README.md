# Yihao Wang

Storage and data infrastructure. Five years on the storage layer of a disaggregated
database — page I/O, caching tiers, replication, and recovery.

Shanghai. Open to storage / AI-infrastructure roles: `wyhgoodjob@gmail.com`

### Selected work

- **[dsh-checkpoint](https://github.com/wyhgoodjob/dsh-checkpoint)** — per-turn git tree
  snapshots in an isolated object DB; fork-and-reseed keeps the append-only session log
  intact, so an undo is itself undoable.
- **[io-uring-playground](https://github.com/wyhgoodjob/io-uring-playground)** — eight worked
  examples on the io_uring ring in Rust, from batch submission to thread-per-core. Learning
  project, not production code.
- **[lockfree-playground](https://github.com/wyhgoodjob/lockfree-playground)** — SPSC/MPSC/MPMC
  queues hand-written in Rust and C++, with the false-sharing benchmark that separates them
  (122.7 ms vs 26.0 ms, same computation, two cache lines).
- **[dsh-gloss](https://github.com/wyhgoodjob/dsh-gloss)** — a DeepSeek Harness plugin: select
  text in a reply, get a gloss in context, save it to a local glossary.

Elsewhere: [dsh-sisyphus](https://github.com/wyhgoodjob/dsh-sisyphus) ·
[leetcode](https://github.com/wyhgoodjob/leetcode)
