# Code-and-data-for-the-submitted-paper-on-DASFAA-2027
From Alert Floods to Evidence-Linked Attack Chains: An Assurance-Oriented Framework and Benchmark


# Evidence-Linked Attack Chains: Experiment Code and Data

Anonymous experiment release for the DASFAA 2027 submission:

&gt; **From Alert Floods to Evidence-Linked Attack Chains: An Assurance-Oriented Framework and Benchmark**

This folder contains the current implementation, final experimental outputs, dataset-generation metadata, and the automatically generated numeric macros and tables used by the latest submission. It supersedes the earlier lightweight experiment folder by adding the complete chain-calibration controls, five-seed ordered-stage stress study, hybrid/GraphSAGE paired significance analysis, and formal THEIA temporal-order and adapter-dependence results.

## Contents

- `code/`: event normalisation, seven-dimension association, constrained chain search, threat assessment, MEGA-Bench generation, baselines, ablations, calibration, robustness, prediction, GraphSAGE, LLM/agent studies, THEIA adapters, and result aggregation.
- `results/`: final JSON/NPZ outputs for the reported experiments, including the formal twelve-run THEIA order matrix and its summary CSV/JSON.
- `data/mega_bench/`: counts and SHA-256 manifests for the twelve deterministic generated datasets. Large serialized payloads are intentionally omitted.
- `data/theia_raw_manifest.txt`: public DARPA TC THEIA input filenames.
- `manuscript/`: the final `numbers*.tex` and `tab_*.tex` files included by the paper, allowing direct inspection of the reported values.
- `run_all.sh`: principal CPU experiment sequence.
- `rebuild_reported_outputs.sh`: regenerate aggregate results, numeric macros, tables, and figures from the supplied final outputs without retraining.
- `validate_release.py`: verify file hashes and parse the released result files.
- `FILE_MANIFEST.sha256`: integrity hashes for all release files.

Failed retries, smoke tests, invalid diagnostics, server logs, local caches, private API configuration, confidential operational records, and third-party raw datasets are not included.

## Environment

Python 3.11 or newer is recommended.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Install `requirements-gpu.txt` for GraphSAGE and local LLM experiments. Install `requirements-theia.txt` for the compact THEIA adapter. PyTorch should be installed with the CUDA build appropriate for the local driver.

## Quick checks

```bash
python validate_release.py
cd code
python run_agents.py --offline-test
python run_main.py --scale S1 --seeds 11 --methods B1 B2 MDATA --jobs 1 --out ../results/smoke_main_S1.json
```

The command-line label `MDATA` is retained as a legacy implementation identifier for the full framework so that existing result schemas and entry points remain compatible. The released paper title and framework description do not depend on that identifier.

## Principal CPU experiments

Run from the repository root:

```bash
bash run_all.sh
```

The main entry points are:

```bash
cd code
python run_main.py --scale S2 --seeds 11 22 33 44 55 --methods B1 B2 B3 B4 MDATA A1_no_asset A2_no_intel A3_no_time A4_no_evidence --jobs 4
python run_perturb.py --which sens --scale S1 --seeds 11 22 33
python run_perturb.py --which rob --scale S1 --seeds 11 22 33
python run_order_robustness.py --scale S1 --seeds 11 22 33
python run_order_robustness.py --scale S2 --seeds 11 22 33 44 55
python run_engineering.py --scales S1 S2 S3
python run_engineering_stress.py --scales S4 --out ../results/engineering_stress.json
python run_calibration.py
python run_calibration.py --degraded mask30
python run_calibration_analysis.py
python run_learned_weights.py
python run_uncertainty_revamp.py
python run_adaptive_adv.py
python run_prediction.py
```

Headline detection and chain experiments use S2 over five seeds. Most perturbation studies use S1 over three seeds. The ordered-stage stress study reported in the final paper uses S2 over five seeds. Engineering measurements are single-seed reference measurements, not production scalability claims.

## GraphSAGE and chain-objective controls

GraphSAGE experiments require the GPU dependencies. The final controls preserve fit/validation-only model and threshold selection and leave the test split untouched until evaluation.

```bash
cd code
for seed in 11 22 33 44 55; do
  python run_gnn_chain_calibration.py --scale S2 --seed "$seed"
  python run_full_chain_calibration.py --scale S2 --seed "$seed"
done
python complete_chain_calibration_metrics.py
python compare_hybrid_graphsage.py
```

The supplied `results/` files include all five seeds, so the aggregation and significance analyses can be checked without retraining.

## LLM and agent studies

Local model experiments use `run_llm.py` and `run_agents_local.py`. API-based agent experiments use `run_agents.py` and `run_agents_strict.py`. For API runs, copy `code/llm_api.example.json` to `code/llm_api.json` and supply a private endpoint and key. Never commit `llm_api.json`. No private endpoint, key, or provider account information is included in this release.

## MEGA-Bench data

MEGA-Bench is generated locally by `code/datagen.py`; it is not a third-party dataset that must be downloaded. The generator is deterministic for a fixed scale and seed. The standard rerun path calls `datagen.generate(seed, scale)` directly, so the omitted serialized datasets are not required.

The manifest covers S1 and S2 with seeds 11, 22, 33, 44, and 55, plus S3 and S4 with seed 11. Every exported dataset contains records, behaviours, campaigns, and world state. All exported MEGA-Bench records are synthetic. The confidential real operation is represented only by anonymised aggregate calibration anchors.

## DARPA TC THEIA data

THEIA is a public third-party dataset and is not redistributed here. See `code/README_DARPA_TC.md` for official download resources, preprocessing notes, and the adapter/order-stress entry points. Raw archives, parsed caches, DuckDB databases, model checkpoints, and the third-party PIDSMaker repository are excluded because of size and redistribution concerns.

The final package includes both original/reduced-keyword adapter outputs and the complete twelve-run order-stability matrix. THEIA ordered-chain ground truth is not available; these outputs measure detection and output stability, not ordered-chain reconstruction accuracy.

## Rebuilding reported aggregates

To regenerate derived outputs from the supplied final experiment files:

```bash
bash rebuild_reported_outputs.sh
```

Two macro-generation scripts have output-path-only portability changes so that they write to this release's single `manuscript/` directory. The final `finalize_manuscript.py` step derives the reported GraphSAGE and full-framework macros and tables exclusively from the calibration-only controls. Earlier `gnn_S2` and `gnn_decoder_S2` outputs are retained for auditability, but are not used for the final submission values. Experimental inputs and numerical results are unchanged.

## Confidentiality and anonymity

No confidential operational records, author names, institutional affiliations, private server paths, API keys, or private model endpoints are intentionally included. Do not add such material when uploading this folder.
