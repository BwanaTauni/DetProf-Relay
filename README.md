# DetProf Hybrid H2.3 research archive
Source head: 1eb0f89af9f9d3d7dafe0e843a5f8095dc0b9d6b
Tree: e0e31211441e497081f3be48736f7111078878b0
Parent: 8e6ca12390439d8ba78c3802d983ef53e0517381
Candidate branch: research/detprof-h23-reserve

Reproduced reservation failure and added RESERVED state with rollback, same-attempt replay, and single preparation.
Candidate targeted checks 12/12 PASS. Full candidate regression NOT RUN.
Baseline H2.2 full initial run 146 PASS, 1 FAIL, 26 ERROR of 173; separate reruns cleared all 26 ERROR.
DUMP_DOM_ONLY repeatedly timed out at 12 s; actual CDP and Web CLI tests passed (4 each).
196 files match source Git. Fresh restore and strict fsck passed.
Production HOLD; real workers and actual Strategy Lab untested. No release or product merge.

| File | Bytes | SHA256 |
| --- | ---: | --- |
| DetProf-Hybrid-H23-reservation.bundle | 433326 | 64f5bd4a081865fc25703759b17fb7985a1ba9906250c7fc403f25fb30908f4e |
| DetProf-Hybrid-H23-reservation.zip | 437680 | d10ad101a60c7af3a8ed0dd0478fb37d3b0ce9150df5ed0149197e5badca5630 |
| DetProf-Hybrid-H23-reservation-evidence.json | 40306 | a51b879453f80812088d013ea437166facaeef22a21c15b4cf6e5216c9583a84 |
