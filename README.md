# HIR

HarnessIR local open-source implementation + interactive A/B version + full evaluation results.

## Contents

- `HarnessIR-main/` — original automatic HarnessIR pipeline (adapted to local Qwen3-VL + Qwen-Image-Edit-2511)
  - `harness/`, `prompts/`, `configs/`, `docs/`, `run_harness.py`, `run_baseline.py`, `compute_iqa.py`, `compute_df.py`
  - service scripts: `serve_qwen3_vl.sh`, `serve_qwen_image_edit.py/.sh`
- `HarnessIR-interactive/` — new interactive A/B version
  - `harness/interactive.py`, `run_interactive.py`, `export_preferences.py`
  - supports `--reuse-run` to reuse an automatic run as candidate A and generate only B
  - human review choices A/B/T/R/Q; exports DPO/RLHF preference pairs
- `HIR_results_20261224.tar.gz.part-*` — full run outputs and metrics:
  - `Real-NoGT-200` and `Real-Paired-200` delivered images (`results/`)
  - `record.json`, `summary.json`, `config.json`, `df_record.json`, `iqa_record.json`
  - per-image non-image metadata (`record.json`, diagnosis/tool/prompt JSON/TXT)
- `*.log` — generation/postprocess/download logs for audit

## Not included (too large / environment-specific)

- `.venv` (~3GB), model weights (`models/` ~88GB: Qwen3-VL-32B-Instruct-FP8, Qwen-Image-Edit-2511),
  dataset (`data/` ~1.3GB), tool checkpoints (`HarnessIR-main.gemini/checkpoints`), large per-image diagnostic maps.
- To run: install `requirements.txt`, obtain model weights and tool checkpoints, edit `env.sh`, then
  `source env.sh` and run `python run_harness.py ...` or `python run_interactive.py ...`.

## Combine split results archive

```bash
cat HIR_results_20261224.tar.gz.part-* > HIR_results_20261224.tar.gz
sha256sum -c HIR_results_20261224.tar.gz.sha256
tar xzf HIR_results_20261224.tar.gz
```

## Key evaluation results

- Real-NoGT-200: D=81.42, F=79.35, DF-Score=77.18
- Real-Paired-200: D=81.97, F=83.38, DF-Score=77.53
  - PSNR 23.17, SSIM 0.7250, DISTS 0.1852, LPIPS 0.3298
