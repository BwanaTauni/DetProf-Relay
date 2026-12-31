# DetProf v4 recovery archives — 2026-12-31

Archive-only backup; not a product release or production Seal approval.
No development code is promoted to main by this branch.

| Bundle | Bytes | SHA-256 | Original head | Tree |
|---|---:|---|---|---|
| DetProf-v4-P16-integrated.bundle | 339772 | 9a8effbef93cff78090b454abd310691a3bf16bf31e84ccb2503eda42f135291 | 5e24abd8d39348d2f13fccda6cc02bd3253f32ef | c1ffbf22c9ffbfe34506f0192b953a8cb801cf3f |
| DetProf-v4-P2-build-cli.bundle | 316683 | db7d899a996765ee084019666ccfc8ce30c43c4d3d1e117a4fcb2719e3733b82 | 96ea0141de2b3114d924e08b390e51867ae36fd3 | 3119684e4572861ac497b0dfa3bc7c5967ab8f16 |
| DetProf-Research-Standalone.bundle | 13430 | c542bb8f7f4a28664ce0155d9e72e3b023f88bc4f3f5f1684dc93bbbd99d9f5e | f5c56bd5e557db169c7464e094e8a90afad042bb | fe7b3e77212e50d290e065e8ba9532a64a71a4a9 |

P1.6 contains P2, with two subsequent commits. Standalone is a separate research prototype, not an accepted production baseline. All three are complete Git bundles. Original uploaded filenames had the suffix "(1)" before ".bundle"; bytes are unchanged.

Restore in a new disposable repository:

```sh
git init recovered
git -C recovered bundle verify /absolute/path/DetProf-v4-P16-integrated.bundle
git -C recovered fetch /absolute/path/DetProf-v4-P16-integrated.bundle 'refs/heads/*:refs/heads/*'
git -C recovered fsck --full --strict
git -C recovered switch research/detprof-v4-p16
git -C recovered rev-parse HEAD HEAD^{tree}
```

Compare SHA-256 and exact HEAD/tree against the table first. This branch preserves the original Git history as bundle bytes, not as native remote v4 refs.
