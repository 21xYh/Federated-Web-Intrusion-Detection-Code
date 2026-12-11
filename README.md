# Federated Web Intrusion Detection

Reproducibility resources for an empirical evaluation of centralized and federated multiclass web-attack detection under Non-IID and out-of-distribution conditions.

Authors: Yaqub Hossen, Ishtiaq Ahammad, and Md. Ashikur Rahman Khan.

**Status: code-release candidate; pending author approval. Full end-to-end reproduction has not been verified.**

## Contents

- `notebooks/IDS_Experiments.ipynb`: historical Kaggle code, with saved outputs and execution metadata removed; code cells unchanged.
- `notebooks/IDS_Experiments_Local_Candidate.ipynb`: path-adapted fresh-run candidate, with outputs and execution metadata removed.
- `data/README.md`: instructions for locally supplied inputs; no raw or cleaned datasets included.
- `config/input_fingerprints.json`: historical input hashes and counts.
- `results/`: 18 historical aggregate CSV tables, not newly reproduced.
- `requirements.txt`: recorded dependency versions, not a validated environment lock.
- `DATA_SOURCES.md`: known source links and unresolved provenance.

## Experimental design

Four classes: Benign (0), XSS (1), SQLi (2), LFI (3). Seeds 42, 123, 2026; group-aware 70/10/20 split; main similarity threshold 0.90. Main features: 5,000 character 3–4 gram hashing buckets and three structural features. Centralized and local-only baselines, FedAvg and FedProx, three Non-IID levels, scalability to 120 simulated clients, OOD evaluation, statistical analysis and Gradient SHAP. This is a simulation, not a formal privacy guarantee.

## Running the experiments

1. Obtain the exact compiled CSV inputs lawfully, as explained in `DATA_SOURCES.md`. Place them in `data/` and compare their SHA-256 hashes with `config/input_fingerprints.json`. The original source links are not sufficient to reconstruct the exact compilation.
2. Create a compatible Python environment and install `requirements.txt`. Historical environment: Python 3.13.16, PyTorch 2.11.0+cu130, CUDA 13.0, Tesla T4. Select a suitable PyTorch build separately.
3. Start Jupyter from the repository root, then open `notebooks/IDS_Experiments_Local_Candidate.ipynb`. Run phases in order, beginning with 0–3 to regenerate preprocessing and split artifacts in `working/IDS_REVISION/`. The candidate replaces the historical external backup-discovery step with a local fresh-run path.
4. Continue phases 4–10 and 12, checking assertions, dependencies and generated outputs. Pilot, recovery and export cells are retained. Compare aggregate metrics against `results/`.

The historical Kaggle notebook requires its original inputs and a Phase 0–3 backup at the recorded location for the recovery step. The backup is not included. Use the local candidate for a fresh-run attempt. Both notebooks have been syntax checked, not executed end-to-end for this release.

## Data and reproducibility limitations

The exact compiled inputs, cleaned datasets, per-record split manifests, full model checkpoints and full publication archive are not included. Dataset redistribution rights and record-level source provenance remain unresolved. Researchers may contact the corresponding author to discuss lawful access, subject to source permissions; access is not guaranteed. The source code includes a few short generic filenames and record identifiers used for label-conflict audit assertions, not full dataset records.

The supplied results are historical aggregate metrics. Complete multiclass ROC/PR reporting and full independent reproduction have not been established. No license for third-party datasets is granted by this repository. A code license should be selected by the authors before release.
