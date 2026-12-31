# DetProf DP-Hybrid H2.1 cold recovery research backup — 2027-01-01

5/5 focused tests (2 new, 3 regressions). SQLite managed backup includes WAL changes, restored snapshot matches exactly. Eight negative cases HOLD. No duplicate launch after replay; eligible next job launches once. Research synthetic Linux with independent observer retained. Loss of observer, live workers, detailed debug, full regression, production HOLD. Private queue snapshot is excluded.

HEAD 41f05f8b0f2f53790821eceaa37b83fd947c9700, tree 8691b44b4ecac8d84ea7454a6d41d76fb36b0d42, parent 932ac534b954d01c9a4ba67cb92063e890fdef96.

| File | Bytes | SHA-256 |
|---|---:|---|
| DetProf-Hybrid-H21-recovery.bundle | 411089 | 5da26b1225111d78cf71809f3cf5a629d05fdde416d5052cfab4d775ae99c21c |
| DetProf-Hybrid-H21-recovery.zip | 417036 | 5bfb109e0acd81d61c464e9c1096ef43aef5ecf45fb9fd4d307cd622b637261b |
| DetProf-Hybrid-H21-recovery-evidence.json | 11256 | 8afdd1f4986d9e7b0f05b5027545a804778e9ec0b33bae26c8e33b0181eeb74a |

Archive-only research backup, not native product ref. No main/Seal modification.
