# Data sources and redistribution status

**The compiled raw and cleaned datasets are withheld from this code-release candidate because redistribution rights are unverified.**

The manuscript and original notebook identify the following candidate source resources. They do not establish the origin of every individual record.

| Manuscript reference | Resource | Historical version / collection date / record counts | Redistribution status |
|---|---|---|---|
| [40] | [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Unknown; commit not recovered | Original notebook records repository-level MIT; verify applicable historical license and third-party material before redistribution |
| [41] | [SQL injection dataset](https://www.kaggle.com/datasets/syedsaqlainhussain/sql-injection-dataset) | Unknown | Not verified |
| [42] | [CSIC 2010 Web Application Attacks](https://www.kaggle.com/datasets/ispangler/csic-2010-web-application-attacks) | Unknown | Not verified |
| [43] | [Cross site scripting XSS dataset for Deep learning](https://www.kaggle.com/datasets/syedsaqlainhussain/cross-site-scripting-xss-dataset-for-deep-learning) | Unknown | Not verified |

The manuscript records an access date of 2026-09-15. This is not proof of collection dates or historical dataset versions. Exact per-source class counts, record-level provenance, and full OOD source/selection records are unavailable in the supplied materials. The OOD set is similarity-filtered, not demonstrated to be source-independent. Do not infer missing provenance or claim that redistribution is authorized.

## Input files

- `FINAL_DATASET_SHUFFLED_FIXED.csv`: 86,516 raw rows, one missing payload on pandas parsing.
- `OOD_FINAL_600.csv`: 600 raw rows, 150 per class.
- Both use columns `text`, `label`, `attack_type`. SHA-256 fingerprints are in `config/input_fingerprints.json` and match the notebook's saved Phase 0.2 output.
- Expected cleaned primary count: 86,511. Expected OOD counts at thresholds 0.80/0.90/0.95: 484/516/523. These are historical notebook/manuscript results, not newly reproduced by this packaging operation.

Researchers may contact the corresponding author to discuss lawful access to the exact compiled inputs, subject to source permissions. Access cannot be guaranteed. Downloading the listed source resources alone does not recreate the exact merged datasets. A checksum does not replace provenance or permission.
