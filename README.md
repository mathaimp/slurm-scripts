# Turing Slurm Scripts

A collection of CLI helpers for working on the **Turing** Slurm cluster: launching sticky-node interactive GPU sessions, checking cluster/GPU availability, monitoring job queues and efficiency, and managing per-node `/scratch` caches.

All scripts can be installed simply by cloning this repository into `~/.local/bin/slurm-scripts` and adding that folder to your `PATH` (with `scratch_env` sourced from your shell profile). Non-executable files (`README.md`, `scratch_env`, `skills/`) are ignored by `PATH`.

## Quick Reference

| File | Type | Purpose |
| --- | --- | --- |
| [`sint`](./sint) | Executable | Launch interactive Slurm sessions (with sticky-node reuse), run non-interactive GPU commands (`-- <cmd>` / `--bg`), and shortcuts to cluster status scripts |
| [`srun_gpu`](./srun_gpu) | Executable | Thin wrapper (`sint --exec`) for non-interactive GPU runs (`srun` blocking or `sbatch` with `--bg`); shares all defaults with `sint` |
| [`gpu_free`](./gpu_free) | Executable | Free/total GPUs grouped by GPU type and the best single node per type |
| [`node_status`](./node_status) | Executable | Per-node CPU, memory, and GPU availability table |
| [`myjobs`](./myjobs) | Executable | Your running/pending jobs with plain-English pending reasons and estimated start times |
| [`myeff`](./myeff) | Executable | CPU, memory, and wall-time utilization for your jobs over the last N days |
| [`my_scratch`](./my_scratch) | Executable | Lists recently used compute nodes, GPU types, age (vs 7-day purge), and current GPU availability |
| [`job_gpu`](./job_gpu) | Executable | Runs live `nvidia-smi` inside a running Slurm job via `srun --overlap` |
| [`slogs`](./slogs) | Executable | Locates and opens/follows a job's `StdOut`/`StdErr` log file by JobID |
| [`pestat`](./pestat) | Executable | Detailed per-node status with 15-min CPU load, free RAM, anomaly flags, and running jobs (upstream [`Slurm_tools`](https://github.com/OleHolmNielsen/Slurm_tools/)) |
| [`scratch_env`](./scratch_env) | **Sourced** | Redirects `pixi`, `uv`, `pip`, Hugging Face, PyTorch, and Triton caches to per-node `/scratch/$USER` |
| [`keep_scratch`](./keep_scratch) | Executable | Refreshes timestamps under a given directory on the current node to prevent age-based scratch purges |
| [`skills/turing-slurm/SKILL.md`](./skills/turing-slurm/SKILL.md) | Agent Skill | Concise Turing Slurm playbook for AI coding agents (Antigravity, Claude Code, Codex, etc.) |

---

## Installation

### 1. Clone into `~/.local/bin/slurm-scripts`

```bash
mkdir -p ~/.local/bin
git clone https://github.com/mathaimp/slurm-scripts.git ~/.local/bin/slurm-scripts
# or over SSH:
# git clone git@github.com:mathaimp/slurm-scripts.git ~/.local/bin/slurm-scripts
```

> Any clone location works — `sint` and `srun_gpu` resolve sibling scripts and `scratch_env` relative to their own directory.

#### Migrating from existing copies in `~/.local/bin`

If you already have older copies of these scripts directly inside `~/.local/bin`, remove them first so they don't shadow the cloned repo on `PATH`:

```bash
rm -f ~/.local/bin/{gpu_free,job_gpu,keep_scratch,my_scratch,myeff,myjobs,node_status,pestat,scratch_env,sint,slogs,srun_gpu}
git clone https://github.com/mathaimp/slurm-scripts.git ~/.local/bin/slurm-scripts
```

Then update your `~/.bashrc` / `~/.zshrc` (replacing any old `source ~/.local/bin/scratch_env` line) as shown below, reload your shell, and verify with `which sint`.

### 2. Add to `PATH`, set `SLURM_ACCOUNT`, and source `scratch_env`

Add these lines to your `~/.bashrc` or `~/.zshrc` (**edit `SLURM_ACCOUNT` to your Slurm account**):

```bash
export PATH="$HOME/.local/bin/slurm-scripts:$PATH"
export SLURM_ACCOUNT="<your-slurm-account>"   # edit this (or edit DEF_ACCOUNT in sint)
[ -f "$HOME/.local/bin/slurm-scripts/scratch_env" ] && source "$HOME/.local/bin/slurm-scripts/scratch_env"
```

Then reload your shell (`source ~/.zshrc` or `source ~/.bashrc`).

### 3. Updating later

```bash
git -C ~/.local/bin/slurm-scripts pull
```

### 4. Configure `sint` defaults

All defaults for both [`sint`](./sint) and [`srun_gpu`](./srun_gpu) live in one place near the top of [`sint`](./sint). Edit them (or set `SLURM_ACCOUNT` in your shell rc) to match your partition, account, QOS, and preferred shell:

```bash
DEF_PARTITION=u22
DEF_ACCOUNT="${SLURM_ACCOUNT:-}"   # edit this or export SLURM_ACCOUNT in your shell rc
DEF_QOS=low
DEF_CPUS=16
DEF_GPUS=1
DEF_NODES=1
DEF_TIME="6:00:00"           # interactive jobs are capped at 6 h on this cluster
DEF_JOB_NAME=interactive
DEF_SHELL=zsh
STICKY_DAYS=29               # how far back to look for your last node (<= 29)
```

Optional: [`pestat`](./pestat) also reads per-user overrides from `~/.pestat.conf`.

### 5. (Optional) Install the Agent Skill

To let AI coding agents on Turing automatically discover these tools and avoid interactive-PTY pitfalls, symlink [`skills/turing-slurm`](./skills/turing-slurm):

```bash
# Antigravity (global)
mkdir -p ~/.gemini/config/skills
ln -sfn ~/.local/bin/slurm-scripts/skills/turing-slurm ~/.gemini/config/skills/turing-slurm

# Claude Code
mkdir -p ~/.claude/skills
ln -sfn ~/.local/bin/slurm-scripts/skills/turing-slurm ~/.claude/skills/turing-slurm
```

---

## Script Usage

### `sint` — Interactive Sessions & Status Shortcuts

Starts an interactive `salloc` + `srun --pty` session, automatically reusing the last node you used (if it currently has enough free CPUs and GPUs) so you keep access to your per-node `/scratch` files.

```bash
sint                         # 1 GPU, 16 CPUs, 6h on u22 (reusing last node if free)
sint -C l40s                 # 1 L40S GPU (reusing your last L40S node if free)
sint -g 2 -c 24 -C a100      # 2 A100 GPUs, 24 CPUs
sint -g 0 -c 8               # CPU-only session
sint -m 64G -t 2:00:00       # 64G RAM, 2-hour limit
sint -l                      # wait for your last matching node even if busy
sint --no-sticky             # ignore last node; let Slurm pick any node
sint -w node05               # request a specific node
sint -x node03               # exclude a node
sint -l -n                   # dry run: print the salloc/srun command without running
```

**Session options:**

| Option | Description | Default |
| --- | --- | --- |
| `-p, --partition P` | Partition (use `all` with `-S`/`-F`) | `u22` |
| `-a, --account A` | Slurm account | `$SLURM_ACCOUNT` (or Slurm default) |
| `-q, --qos Q` | QOS (`none` or `""` to omit) | `low` |
| `-c, --cpu N` | CPUs per node | `16` |
| `-g, --gpu N` | GPUs per node (`0` for CPU-only) | `1` |
| `-C, --constraint F` | Node feature / GPU type (e.g., `l40s`, `a100`, `rtx6000`) | none |
| `-N, --nodes N` | Number of nodes | `1` |
| `-t, --time T` | Time limit (e.g., `2:00:00`) | `6:00:00` |
| `-m, --mem M` | Memory per node (e.g., `64G`) | Slurm default |
| `--mem-per-cpu M` | Memory per CPU (e.g., `4G`) | Slurm default |
| `-w, --nodelist L` | Specific node(s), e.g. `node05` or `node[05-06]` | auto / sticky |
| `-x, --exclude L` | Nodes to exclude | none |
| `-l, --last-node` | Insist on your last node for this GPU type/partition (wait if busy) | off |
| `--no-sticky` | Do not prefer your last node | sticky on |
| `-r, --reservation R` | Slurm reservation | none |
| `-b, --begin T` | Defer start time (e.g., `16:00`, `now+1hour`) | now |
| `-d, --dependency D` | Job dependency (e.g., `afterok:12345`) | none |
| `-J, --name NAME` | Job name | `interactive` |
| `-s, --shell SH` | Shell to start inside the allocation | `zsh` |
| `-n, --dry-run` | Print the generated command without running it | off |

**Shortcut / utility commands (run and exit):**

```bash
sint --attach 123456         # open another shell inside a running job (srun --overlap)
sint -M                      # your queued/running jobs (runs myjobs)
sint -S                      # per-node availability across all partitions (runs node_status)
sint -p u22 -S               # per-node availability in a specific partition
sint -F                      # free GPUs by type in the selected partition (runs gpu_free)
sint -p all -F               # free GPUs by type across all partitions
sint -E [DAYS]               # efficiency of your recent jobs (runs myeff, default 7 days)
sint -L [DAYS]               # recent nodes & scratch age (runs my_scratch, default 14 days)
sint -i node05               # node_status + pestat for specific node(s)
sint -j 123456               # scontrol + sacct + seff details for one job
sint -v / -h                 # version / help
```

> **Note:** Sticky-node lookup scans your single-node `sacct` history over the last `STICKY_DAYS` (29) days.

---

### `srun_gpu` — Non-Interactive GPU Runner (Scripts & Agents)

Thin wrapper around `sint --exec` (shares all defaults from [`sint`](./sint) — partition, `$SLURM_ACCOUNT`, QOS, CPUs, GPUs, and optional `-l`/`--sticky`), automatically sourcing `scratch_env` on the compute node. You can also invoke it directly via `sint [options] -- <cmd>` or `sint [options] --bg -- <cmd>`.

```bash
# Blocking quick GPU test (streams stdout/stderr, returns exact exit code)
srun_gpu -t 0:10:00 -- python -c "import torch; print(torch.cuda.get_device_name(0))"
srun_gpu -C l40s -m 64G -- pytest tests/test_gpu.py
srun_gpu -g 0 -c 8 -- python preprocess.py
srun_gpu -l -- python eval.py                                   # reuse last node

# Background batch submission via sbatch (prints JOBID= and LOG=)
srun_gpu --bg -J train_v1 -C a100 -g 2 -t 6:00:00 -- python train.py --epochs 10
srun_gpu --bg -d afterok:123456 -J eval_v1 -- python eval.py

# Dry run (prints generated srun or sbatch command + script)
srun_gpu --bg -n -J test -- python train.py
```

---

### `gpu_free` — Free GPUs by Type

Aggregates free and total GPUs across the cluster (or selected partition(s)) by GPU type, and shows which single node has the most free GPUs of each type. Down, draining, reserved, allocated, or CPU/RAM-full nodes count as `0` free.

```bash
gpu_free              # all partitions
gpu_free u22          # only nodes in partition u22
gpu_free u22,u24      # multiple partitions
```

- **Colors:** Green = ≥50% free, Yellow = <50% free, Red = 0 free.

---

### `node_status` — Per-Node Availability

Prints a compact table of every node's state, free/total CPUs, free/total usable RAM (GB), free/total GPUs, and GPU type using a single `scontrol show node -o` call.

```bash
node_status           # all partitions
node_status u22       # only nodes in partition u22
```

- **State colors:** Green = `IDLE`, Yellow = `MIXED`, Red = `ALLOCATED`, Bold Magenta = `DOWN`/`DRAIN`/`FAIL`/`MAINT`/`REBOOT`/`RESERVED`/`NOT_RESPONDING`.
- **Resource colors:** Green = ≥50% free, Yellow = <50% free, Red = 0 free, Grey = none on node (`0/0`).

---

### `myjobs` — Your Queue with Readable Reasons

Lists your running and pending jobs with elapsed/remaining time, allocated or requested GPU count, partition, and — for pending jobs — a plain-English explanation of the Slurm reason code (including specific job dependencies like `afterok:12345`) plus Slurm's estimated start time.

```bash
myjobs
FORCE_COLOR=1 watch -c -n 5 myjobs   # live auto-refreshing view
```

- Pending reasons that indicate a job is stuck (`PartitionTimeLimit`, `PartitionNodeLimit`, `DependencyNeverSatisfied`, `JobHeld*`) are highlighted in red.

---

### `myeff` — Job Resource Efficiency

Queries `sacct` for your jobs over the last `N` days (default `7`) and computes CPU%, Memory% (`MaxRSS / ReqMem`), and Time% (`Elapsed / Timelimit`), plus overall averages for finished jobs.

```bash
myeff          # last 7 days
myeff 30       # last 30 days
```

- **Colors:** Green = ≥50%, Yellow = 25–49%, Red = <25% (signals you can request fewer resources to queue faster).

---

### `my_scratch` — Track Your Per-Node Scratch History

Queries `sacct` and `scontrol` to list every compute node you ran on over the last `N` days (default `14`), sorted most-recently-used first, with each node's GPU type, last-used timestamp, age, job count, and current free GPUs/state.

```bash
my_scratch          # nodes used in the last 14 days
my_scratch 30       # nodes used in the last 30 days
```

- **Age colors:** Cyan = `running`, Green = `<4d`, Yellow = `4–6d` (nearing weekly purge), Red = `7d+` (likely purged unless refreshed with `keep_scratch`).

---

### `job_gpu` — Live `nvidia-smi` for a Running Job

Runs `nvidia-smi` inside a running Slurm job via `srun --overlap --jobid`. If you omit `jobid` and have a single running GPU job, it selects it automatically (otherwise it lists your running GPU jobs).

```bash
job_gpu                  # auto-pick if 1 running GPU job
job_gpu 123456           # snapshot for a specific job
job_gpu -w 123456        # refresh every 2 seconds
job_gpu -i 5 -c 123456   # compact CSV summary every 5 seconds
```

---

### `slogs` — Open or Follow Job Logs by JobID

Resolves `StdOut` / `StdErr` via `scontrol` (falling back to `sacct` for older finished jobs) and opens or follows the log without hunting for output paths. If `jobid` is omitted, picks your newest running job (or most recent job in the last 7 days).

```bash
slogs                 # follow newest running job (or last 100 lines when piped); opens finished job in less
slogs 123456          # open/follow StdOut of job 123456
slogs -e 123456       # open/follow StdErr
slogs -n 100 123456   # print last 100 lines and exit
slogs -p 123456       # print log path(s) only
```

---

### `pestat` — Detailed Node Load & Running Jobs

Upstream [`pestat`](https://github.com/OleHolmNielsen/Slurm_tools/) script displaying 1 line per node with partition, state, CPU used/total, 15-minute load average, memory size/free, optional GPU GRES, and running jobs/users. Automatically flags overloaded, underutilized, low-memory, or unhealthy nodes with `*` in red/magenta.

```bash
pestat                       # all nodes (1 line per unique node)
pestat -p u22 -G             # nodes in u22 with GPU GRES usage per job
pestat -u "$USER"            # only nodes running your jobs
pestat -N -T                 # include job names and time used
pestat -f                    # only flagged (problematic) nodes
pestat -d                    # omit down/draining/maint nodes
pestat -w node[01-04]        # specific hostlist
pestat -j 123456             # nodes running a specific job
pestat -h                    # full option list
```

---

### `scratch_env` — Scratch-Backed Cache Environment

Source this file in your shell rc (`source ~/.local/bin/slurm-scripts/scratch_env`) to keep large ML/package caches off `$HOME` and on per-node scratch (`$SCRATCH_ROOT`, defaulting to `${SCRATCH:-/scratch/$USER}`). Because scratch is wiped weekly, it recreates the directories on every source and locks `$SCRATCH_ROOT` to `chmod 700`.

**Variables exported when scratch is available:**

| Variable | Path |
| --- | --- |
| `SCRATCH_ROOT` | `${SCRATCH:-/scratch/$USER}` |
| `PIXI_CACHE_DIR` / `RATTLER_CACHE_DIR` | `$SCRATCH_ROOT/cache/pixi` |
| `UV_CACHE_DIR` | `$SCRATCH_ROOT/cache/uv` |
| `PIP_CACHE_DIR` | `$SCRATCH_ROOT/cache/pip` |
| `HF_HOME` | `$SCRATCH_ROOT/hf` |
| `TORCH_HOME` | `$SCRATCH_ROOT/cache/torch` |
| `TRITON_CACHE_DIR` | `$SCRATCH_ROOT/cache/triton` |
| `TORCHINDUCTOR_CACHE_DIR` | `$SCRATCH_ROOT/cache/torchinductor` |
| `CUDA_CACHE_PATH` | `$SCRATCH_ROOT/cache/nv` |
| `MPLCONFIGDIR` | `$SCRATCH_ROOT/cache/matplotlib` |
| `WANDB_CACHE_DIR` | `$SCRATCH_ROOT/cache/wandb` |
| `WANDB_ARTIFACT_DIR` | `$SCRATCH_ROOT/cache/wandb-artifacts` |

It also creates `$SCRATCH_ROOT/pixi-envs` (useful if you place or symlink Pixi environments on scratch).

**Kept in `$HOME` (persistent & private):**
- `HF_TOKEN_PATH="$HOME/.cache/huggingface/token"`
- `TRACKIO_DIR="$HOME/trackio"`

---

### `keep_scratch` — Refresh Scratch Timestamps

Updates the access and modification timestamps (`touch -c -h`) of every file, directory, and symlink (without following symlinks or crossing filesystems) under a specified directory so age-based purges skip them. A directory path is required (there is no implicit default).

```bash
keep_scratch /scratch/$USER      # touch everything under /scratch/$USER
keep_scratch -n /scratch/$USER   # dry run: count items without modifying anything
keep_scratch /scratch/$USER/hf   # touch only a specific subdirectory
keep_scratch -h                  # show help
```

> **Important:** Scratch on Turing is **local per compute node**. Run `keep_scratch` **on the specific compute node** whose scratch you want to refresh (e.g., inside a `sint -w <node>` or `sint -l` session).

---

## Color Control

`sint`, `gpu_free`, `node_status`, `myjobs`, `myeff`, and `my_scratch` automatically enable ANSI colors when writing to a terminal and disable them when piped. Override with:

```bash
NO_COLOR=1 node_status
FORCE_COLOR=1 gpu_free | less -R
```

`pestat` uses `-C` (force colors ON) and `-c` (force colors OFF).
