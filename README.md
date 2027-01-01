# DetProf Hybrid H2.4 research archive
Source head: fa55d439eb5f2825dafb71f8bfafc41873adaaa9
Tree: 43b72d061a4fab0723c61677cd30b90b28441275
Parent: 1eb0f89af9f9d3d7dafe0e843a5f8095dc0b9d6b
Candidate branch: research/detprof-h24-offline-demo

4/4 targeted checks in 33.638 s; trusted local subprocess with 275-byte context and one authorized edited file.
Single acceptance and duplicate handling, false PASS HOLD, timeout after early PASS stopped without repeat, debug evidence parity.
199 files match source Git. Fresh restore and strict fsck passed.
Demo: python3 -I -B stand/demo_edit.py
Production HOLD: cooperative local code only, no sandbox for untrusted code, no real models, Strategy Lab or live orders. No product merge or release.

## Separate H2.3 independent regression, not H2.4 qualification
Exact H2.3 source: 177 tests, 144 PASS, 25 ERROR, 8 SKIP, 0 FAIL in 659.682 s.
The 25 setup errors persisted in two isolated reruns (12 + 13): Git ancestor lookup failed with a non-repository marker in the execution environment. No product correctness claim for these cases. Browser cases explicitly NOT_RUN because configured executable/product/SHA absent.
Source status clean. Original stdout SHA256 cba75f52e75e67243628535e574238ef1907509a31d0e4f2305ed0f50a0a651c.
Original stderr SHA256 e153fda4df340a68e49409eb0f33d013c81e80c326fbcd6bfe4c8e4fa82a5a2a.
Full qualification remains HOLD.

| File | Bytes | SHA256 |
| --- | ---: | --- |
| DetProf-Hybrid-H24-offline-demo.bundle | 440329 | 91253174338a78e9d8dcedb98c94d14744fddefcea4fa927613d266c67c145fc |
| DetProf-Hybrid-H24-offline-demo.zip | 444621 | a67f5fe80904d2121e7866255b0b153009636ab23c3c32c2dd6596268f440dbf |
| DetProf-Hybrid-H24-offline-demo-evidence.json | 9949 | 9828edd4fdd6a0205e155704bf07e0c01b666f7c1448655bcb85e32fc4f78830 |
