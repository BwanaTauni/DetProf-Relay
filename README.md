# DetProf Hybrid H3.1 verified research archive
Source head: 7adbe66e89774da897c5487284c4cfa9d590e275
Tree: 5f21597632e41aa95c420668c869c1ba23e92ce2
Parent/precommit: 9ff95b1d597b7110c035cf17f14bf4bbfb00dd9a
Base H3.0: 33211b7a3159623de35fc7b179e506c1e431b77d
Candidate branch: research/detprof-h31-holdout

3/3 targeted tests. H3.0 holdout only IDs, no actual bytes, remains NOT_RUN. New separate synthetic H3.1 campaign precommitted worker SHA, frozen frontier, eight queries and absolute thresholds before generating fixture.
Run255 681 bytes/1283 reads; Literal 4097/8; both reproduced all 4096 bytes of independent oracle and met prior limits. Seven tamper/missing-evidence scenarios HOLD, plus nonqueried corruption and both limit violations. No reranking or adaptation. Authorization NONE.
Demo: python3 -I -B stand/demo_holdout.py
208 files match source Git. Fresh restore and strict fsck passed.
Published synthetic holdout is now regression only; future independent qualification requires a new closed set. Production HOLD, full regression not run, no real Strategy Lab or actual model/market; main/stable/Seal unchanged. No release.

| File | Bytes | SHA256 |
| --- | ---: | --- |
| DetProf-Hybrid-H31-holdout.bundle | 457193 | 9cce638955a11df1361beec1b0230691f9d2492d89d4d8f6504ea9ec9a930703 |
| DetProf-Hybrid-H31-holdout.zip | 461176 | b05776da4136c07d2c8f3bdabd0303ab26bd73e19a400e6d170c9b93702d41ab |
| DetProf-Hybrid-H31-holdout-evidence.json | 8262 | 35e8823025bf7466dfa82bc64cc87e3928e79fe6ec7f6b3c228c4212a8fde1fd |
