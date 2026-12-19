# GAINER: Gain-Aware Allocation of Transformer Depth for Efficient Cross-Encoder Re-Ranking

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23341180.svg)](https://doi.org/10.5281/zenodo.23341180)

This repository contains the code and the registered runs of the paper

> I. Mohd Jamadi, S. Anuar, and M. H. H. Roslan, "GAINER: Gain-Aware Allocation of Transformer Depth for Efficient Cross-Encoder Re-Ranking," *International Journal of Advanced Computer Science and Applications (IJACSA)*, vol. 17, no. 11, pp. 710–720, 2026.

and, from version 1.1.0, a GPU energy study of the same implementation (`energy/`).

GAINER (Gain-Aware Allocation for Neural Re-ranking) treats a block of cross-encoder layers as a unit of computation that can be spent on any active candidate. At each intermediate checkpoint, small rankers trained on counterfactual nDCG@10 gains order the active candidates, and an exact-budget schedule decides how many advance. A leak test verifies that every allocation decision uses only computation that has already been paid for, and latency is measured with true conditional execution.

## Contents

| Path | Description |
|---|---|
| `GAINER_v3.ipynb` | Google Colab notebook of the main registered run (hypotheses H1–H3): BEIR data and BM25 pools, trajectory extraction for both backbones, exit heads, the GAINER controller, all baselines (Current Rank, Boundary, Random, Fixed depth, FixedResidual, Patience, SEE, Oracle), the leave-one-dataset-out driver, measured latency, statistics, tables and figures. Saved with the outputs of the registered run. |
| `GAINER_v3_1.ipynb` | Notebook of the second registered family (H4–H6): calibrated uncertainty heads and the label-free value-of-computation (VOC) rule. It reads the cached data of the v3 run. Saved with the outputs of the registered run. |
| `results/v3/`, `results/v3_1/` | For each run: the pre-registration file, the run manifest (package versions, device and configuration), per-query results for every backbone, seed, held-out dataset, method and budget (`raw/*.parquet`), measured latency (`latency_ettin68m.parquet`), and all tables and figures |
| `energy/GAINER_energy.ipynb` | Energy study (v1.1.0): per-query GPU energy of GAINER and its baselines, measured with NVML's energy counter on an NVIDIA T4, in FP32 and FP16. It loads `GAINER_v3.ipynb` at a pinned commit (checked by SHA-256) and runs it unchanged. Saved with the outputs of the run. |
| `energy/results/` | Outputs of the energy run: the results table, the summary of the energy–compute fit, and the figures (see `energy/results/README.md`) |
| `requirements.txt` | Package versions of the registered runs |

## Pre-registration

| Run | Pre-registration file | SHA-256 |
|---|---|---|
| v3 (H1–H3) | `results/v3/preregistration_v3.json`, registered 2026-10-05 13:37 UTC | `e77241073ba22c17b36151adcffacaf3e7f47ff36b3fd38cbebae413026b4746` |
| v3.1 (H4–H6) | `results/v3_1/preregistration_v3_1.json`, registered 2026-10-05 14:56 UTC | `1f4050281d4dbf8a27543aa6672f7295ea86880db50d1aecea2818ec52ef11b1` |

Each notebook writes its pre-registration file before any of its results exist and stops if the registered settings are changed afterwards. The digest is the SHA-256 of the file's contents without its `created_utc` and `sha256` fields (`json.dumps(..., indent=2, sort_keys=True)`).

## Reproducing the results

1. Open `GAINER_v3.ipynb` in Google Colab with a GPU runtime and run all cells. The BEIR datasets (ArguAna, FiQA-2018, NFCorpus, SCIDOCS, SciFact, TREC-COVID and Touché-2020) are downloaded from their public releases, and every stage is cached in Google Drive, so an interrupted run resumes where it stopped.
2. Then run `GAINER_v3_1.ipynb`, which reuses the cached pools and trajectories of the v3 run.

Setting `QUICK_TRIAL = True` in the configuration cell runs an end-to-end check on two datasets with one seed, written to separate folders.

## Energy study

`energy/GAINER_energy.ipynb` asks whether the compute saved by early exit turns into GPU energy saved. It reruns the GAINER pipeline for Ettin-68M (seed 0, main configuration, leave-one-dataset-out on the seven BEIR datasets), then measures every method on 175 test queries (25 per dataset), one BM25 pool of 50 candidates per call:

* **Energy** comes from NVML's cumulative energy counter, over windows of at least 15 s that repeat the query set, with methods in a random order in each of three rounds. Idle power is measured before each round and subtracted for a dynamic-energy figure.
* **Methods:** full depth, fixed-depth exits, GAINER, Current Rank, SEE and Patience at budgets 0.25–0.65, and MiniLM-L6 at full depth; the main methods are repeated with FP16 weights.
* **Effectiveness** is nDCG@10 over all test queries and over the measured queries; the run reproduces the published nDCG@10 of `GAINER_v3.ipynb` (for example 0.4655 against 0.4657 for GAINER at half compute).

Main results on an NVIDIA T4 (70 W limit): energy follows realised compute almost exactly (slope 0.99, r = 0.9998, 21 FP32 settings); GAINER at half compute uses 51% of full-depth energy and keeps 96.4% of nDCG@10; FP16 weights cut full-depth energy to 38%, and GAINER with FP16 needs 9.2 J instead of 45.4 J per query (4.9× less).

The notebook runs on Google Colab (T4 GPU; it saves to Google Drive and resumes after a disconnect) or Kaggle (GPU T4 x2, internet on); a full run takes about 3 hours on a T4. Setting `QUICK_TRIAL = True` runs a shorter end-to-end check.

## Use in later work

The same implementation is used without modification, with a multilingual data layout and a leave-one-language-out driver, in [SEAFact-Bench](https://github.com/ibrahimjamadi98/SEAFact-Bench).

## Paper and preprint

The paper is published in IJACSA, vol. 17, no. 11, pp. 710–720 ([PDF](https://thesai.org/Downloads/Volume17No11/Paper_59-GAINER_Gain_Aware_Allocation_of_Transformer_Depth.pdf)). The earlier preprint is on Zenodo: [doi:10.5281/zenodo.23340638](https://doi.org/10.5281/zenodo.23340638).

## Citation

Code and results: Zenodo, [doi:10.5281/zenodo.23341180](https://doi.org/10.5281/zenodo.23341180) (all versions).


```bibtex
@article{mohdjamadi2026gainer,
  author  = {Mohd Jamadi, Ibrahim and Anuar, Syahid and Roslan, Muhammad Hamirul Hamizan},
  title   = {{GAINER}: Gain-Aware Allocation of {T}ransformer Depth for Efficient Cross-Encoder Re-Ranking},
  journal = {International Journal of Advanced Computer Science and Applications},
  volume  = {17},
  number  = {11},
  pages   = {710--720},
  year    = {2026}
}
```

## Contact

Ibrahim Mohd Jamadi, Faculty of Artificial Intelligence and Frontier Technologies, UNITAR International University, and Faculty of Artificial Intelligence, Universiti Teknologi Malaysia (ibrahim98@graduate.utm.my).

## License

The code is released under the MIT License (see `LICENSE`). Each dataset keeps the licence and terms of its original release.
