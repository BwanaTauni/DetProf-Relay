# DetProf Hybrid H2.5 interrupted WIP preservation
Source archive commit: 277b25b2c5a4c817624df00593e2d2d6324de9b3
Exact tested tree: deac77368a774bbd39d12f75c56dbb2a512134cd
Parent: fa55d439eb5f2825dafb71f8bfafc41873adaaa9
Candidate branch: research/detprof-h25-crash-wip

The worker ran 2/2 targeted tests in 8.400 s and recorded this exact tree before the workspace ran out of credits.
Coordinator preserved the staged patch unchanged in a separate archival commit, no independent test rerun or final worker qualification.
Only README and a new test changed; worker recorded local subprocess exits 72 and 73, one acceptance/one launch, missing observer/ledger/input HOLD, unknown outcome HOLD.
Source restore, strict fsck and 200 ZIP files matched. This is a research WIP, not a release, full regression, real model run or sandbox for arbitrary code.

| File | Bytes | SHA256 |
| --- | ---: | --- |
| DetProf-Hybrid-H25-interrupted.bundle | 443711 | bc040e05c6a60d12e45e353cf2e5f28c0a7091c9c2bd34527d032786f73d3f27 |
| DetProf-Hybrid-H25-interrupted.zip | 447773 | 31206b9a4661bf6c999f368ddccc1f2939277e904404fdbce67fdaccc1228c9d |
| DetProf-Hybrid-H25-interrupted-evidence.json | 3772 | 479e6fad63fb0850a5101a87f778cd55a24f57c91c3fd9bb06d1a8974c876e2f |
| H25-tested-tree.patch | 9003 | 9daad32da877b04267a3ceaaa9019ea2163ff08ab97600e62e2682223d95843c |
