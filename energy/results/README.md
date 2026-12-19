# Energy study results (NVIDIA T4, Ettin-68M)

Outputs of the run saved in `../GAINER_energy.ipynb`.

| File | Contents |
|---|---|
| `table_energy_ettin68m.csv` | One row per method and precision, as printed in section 7 of the notebook (values rounded to 4 decimals) |
| `energy_summary.json` | Fit of energy against compute, correlations, and the GAINER (budget 0.50) summary in FP32 and FP16, as printed in section 7 |
| `figures/` | The three figures of section 8: nDCG@10 against energy, energy against compute, and mean power |

Columns of `table_energy_ettin68m.csv`:

| Column | Meaning |
|---|---|
| `method`, `base`, `precision` | Method name, the name without the precision tag, and `fp32` or `fp16` (FP16 weights) |
| `compute` | Realised compute: share of full-depth candidate-layer computation actually run |
| `ndcg_q` | nDCG@10 over the 175 measured queries (25 per dataset) |
| `ndcg_full` | nDCG@10 over all 3,776 test queries (leave-one-dataset-out, seed 0; FP32 only) |
| `ms` | Mean GPU latency per query (one BM25 pool of 50 candidates per call; tokenization excluded) |
| `j`, `j_sd` | GPU energy per query in joules (NVML energy counter), mean and standard deviation over 3 rounds |
| `e_ratio`, `dyn_ratio` | Energy relative to full-depth FP32, total and after subtracting idle power |
| `power` | Mean GPU power during the measurement windows, in watts |
