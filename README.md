# DP-Hybrid H6.1 — research candidate with documented gates (2027-01-01)

Source branch: research/detprof-h61-quickstart
Source commit: 342eeb203626a9cdd571c811e6bae7468bacc9df
Source tree: 4f34b3dc135b77dcbbb375263c06f85e381cbaf1
Source parent: 31d7866ed8544b51bdf068033016fedf015d97b0

Only QUICKSTART-RU.md was added; runtime and tests identical to H6. H6 full regression: 210 PASS, 1 FAIL, 0 ERROR, 0 SKIP; 211 tests. Core and other Linux 191/191, CDP_FULL browser 4/4 and Web CLI 3/3, static/no-browser Web 12/12. DUMP_DOM_ONLY remains HOLD: two isolated actual-browser trials both executed JavaScript but timed out after 12 sec without stdout DOM (pinned Chromium 158.0.8127.0); exact internal cause unproved. Never fallback from mandatory CDP_FULL. Windows NOT_RUN. No repeated full suite for unchanged code.
CLI smoke on disposable Python project: init/context successful; baseline and build EVIDENCE_READY; promotion without approval HOLD; with synthetic test permission STABLE_PROMOTED; subsequent bad build HOLD and previous program/CURRENT.txt byte-identical.
Quickstart tested, Actualizer INDEXED without drift, restored 221 exact ZIP files, strict fsck. See prior H6 archive for full regression and fresh-process context handoff, this archive for H6.1 smoke and diagnostics.
Real project pilot pending; no claim of general autonomous application development or production readiness.
Main unchanged. Archive only; no source merge, release, production Seal or real project promotion.
Authorization: NONE.

## Artifacts (SHA-256, bytes)
58bc4474d19671be644eff8b382ef534cf04bd4e3b88ddbe89d9b6f0723acc81  18403  DetProf-Hybrid-H61-quickstart-evidence.json
99b758d40173d3fe6be91b9e9abf9778641c91f4d30268d8a5c0f0d49be8555f  526798  DetProf-Hybrid-H61-quickstart.bundle
e80452d995935382bfcdcd80bae617388278340658ba6d285908c9428702dc91  527897  DetProf-Hybrid-H61-quickstart.zip
1366a134456f7aeee95ed5af3dd8332e60f3197438333292bfb8fb8bbb085d0e  1435  Actualizer-baseline.json
7ab6c236213eeb955f7ba0d03ebf554b7b4740b6451337de44e9a3f27ab5d6b9  182132  Actualizer-map.json
d5bbd37297ade4c1148a1be43e4f1daaf3b8be1ebfb0b60bb88c4197dc7ad5f1  37371  Actualizer-registry.json
a4752a046110477165a40db34fc2fa4237c2aa00cfadb0f25a0174f2cd6240aa  10212  QUICKSTART-RU.md
