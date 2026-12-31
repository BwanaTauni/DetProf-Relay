# DetProf DP-Hybrid H1.1 bounded queue research backup — 2027-01-01

10/10 focused checks, including 7 earlier scenarios; zero model calls inside tests. Deterministic priority/project/job ordering, persistent capacity and atomic reservation, cancellation request retains slot until acknowledged, stale results stay historical. Three projects / two dispatchers, cap 2; 0→1→2→2→1→0. Relay optional. Production HOLD; schema migration, cold recovery, Windows, real adapters not qualified.

HEAD e6faedd05b3dc4650ea1a7df1ad5c986042002c7, tree 8d2fd8e2367c50f499bf1e8bc8b1907b2c52ae9a, parent 283cd298576e8f0b58914ecb82957bef29805ce4.

| File | Bytes | SHA-256 |
|---|---:|---|
| DetProf-Hybrid-H11-queue.bundle | 383310 | 83b26dc4ea33389aae235e2025874373f4f185e922f204e19e6d05f3a674cc84 |
| DetProf-Hybrid-H11-queue.zip | 389592 | b39d90fecaf19a068981881c55b9e8fafc5cb07d78575872c793ee87339f69d5 |
| DetProf-Hybrid-H11-queue-evidence.json | 19186 | 4b32e2f140113c5319095c6ba256966a5923abdbf6d0a9ac22c773ce6d7e422b |

Original research ref is contained in the Git bundle. Archive-only branch, not native product ref. No production release or main/Seal modification.
