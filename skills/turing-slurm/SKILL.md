---
name: turing-slurm
description: >-
  How to run GPU jobs, inspect nodes/queues/logs/efficiency, and manage per-node
  /scratch on the Turing Slurm cluster using the slurm-scripts helper tools.
  Use whenever working on Turing or submitting/monitoring Slurm jobs.
---

# Turing Slurm Cluster Guide

## Cluster Rules & Environment

- **Login node has no GPUs:** Never run training, evaluation, or heavy compute on the login node. Run GPU/compute workloads on compute nodes via `srun_gpu` or `sbatch`.
- **Defaults:** Partition `u22`, account `$SLURM_ACCOUNT` (or Slurm default), QOS `low` (use `-q none` if another partition rejects `low`).
- **Per-node `/scratch`:** `/scratch/$USER` is **local to each compute node** and **wiped weekly**.
- **Small `$HOME` quota:** Keep datasets, checkpoints, and caches (`HF_HOME`, `TORCH_HOME`, `PIXI_CACHE_DIR`, `UV_CACHE_DIR`, `CUDA_CACHE_PATH`, `TORCHINDUCTOR_CACHE_DIR`) on `/scratch/$USER` by sourcing `~/.local/bin/slurm-scripts/scratch_env`.
- `scratch_env` is **source-only** (`source ~/.local/bin/slurm-scripts/scratch_env`), never executed directly. `HF_TOKEN_PATH` and `TRACKIO_DIR` stay in `$HOME`.

## Helper Scripts (`~/.local/bin/slurm-scripts` on `PATH`)

All scripts automatically disable ANSI colors when piped (non-TTY).

| Goal | Command |
| --- | --- |
| Free GPUs by type + best node | `gpu_free [partition]` (e.g. `gpu_free u22`) |
| Per-node CPU/RAM/GPU availability | `node_status [partition]` |
| Your running/pending jobs + reasons & dependencies | `myjobs` |
| CPU/RAM/time efficiency of recent jobs | `myeff [days]` (default 7) |
| Which nodes have your per-node `/scratch` data & age | `my_scratch [days]` (default 14) |
| Live GPU utilization/VRAM of a running job | `job_gpu -c [jobid]` (compact CSV snapshot) |
| Read stdout/stderr logs of a job | `slogs -n 100 <jobid>` (add `-e` for stderr, `-p` for paths) |
| Run a short GPU command (blocking) | `srun_gpu -t 0:15:00 -- <cmd> [args...]` |
| Submit a background batch job | `srun_gpu --bg -J <name> -t 4:00:00 -- <cmd> [args...]` |
| Detailed node load & running jobs | `pestat [-p u22] [-G] [-w node]` |
| Refresh scratch timestamps (on-node only) | `keep_scratch [-n] /scratch/$USER` |

## Standard Agent Workflow

1. **Check availability first** (especially before choosing `-C <gpu_type>` or `-w <node>`):
   ```bash
   gpu_free u22
   ```
   If reusing cached datasets/models on scratch, check `my_scratch` to see which nodes already have your files and have free GPUs.

2. **Quick GPU test / verification (blocking):**
   ```bash
   srun_gpu -t 0:15:00 -C l40s -- python -c "import torch; print(torch.cuda.get_device_name(0))"
   ```
   `srun_gpu` applies Turing defaults, sources `scratch_env` on the compute node, streams output, and returns the command's exit code. Use `-g 0` for CPU-only work.

3. **Longer training / batch runs (background):**
   ```bash
   srun_gpu --bg -J train_v1 -C a100 -g 1 -t 6:00:00 -- python train.py
   ```
   Outputs `JOBID=<id>` and `LOG=<path>`. Chain follow-up jobs with `-d afterok:<id>`.

4. **Monitor & inspect:**
   - Queue state & pending reasons: `myjobs`
   - Live GPU usage/VRAM: `job_gpu -c <jobid>`
   - Tail recent logs safely: `slogs -n 100 <jobid>` (or `slogs -e -n 100 <jobid>` for stderr)
   - Post-run efficiency / OOM check: `myeff` (or `sacct -j <jobid> -o JobID,State,ExitCode,MaxRSS,Elapsed`)

## Guardrails (Do NOT)

- **Never run bare `sint`** from an agent shell — without `-- <cmd>` it starts an interactive PTY shell (`salloc` + `srun --pty`) and will hang. Always use `srun_gpu` (which delegates to `sint --exec`) instead.
- **Never run streaming flags (`job_gpu -w`, `slogs -f`)** in synchronous commands — they run forever. Use `job_gpu -c <id>` and `slogs -n 100 <id>`.
- **Never run `keep_scratch` on the login node** expecting it to refresh compute-node `/scratch` — run it via `srun_gpu -g 0 -c 1 -t 0:10:00 -w <node> -- keep_scratch /scratch/$USER`.
- **Do not write custom `sbatch` boilerplate** without `source ~/.local/bin/slurm-scripts/scratch_env` if the job downloads Hugging Face/PyTorch/Pip/Pixi/UV artifacts or uses `torch.compile`.
