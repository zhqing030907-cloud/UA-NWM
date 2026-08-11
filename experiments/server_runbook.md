# First-server runbook

Run every command from the repository root. Stop at the first failed gate and record the failure before changing code or configuration.

## 1. Repository verification

```bash
git checkout codex/reproduce-baseline
git pull --ff-only origin codex/reproduce-baseline
git rev-parse HEAD
git status --short
```

Expected frozen baseline: `399960ce5fea5a3aa98084beaf44d92c2def9774` plus the Phase 0 documentation commit.

## 2. Environment

```bash
conda create -n uanwm python=3.10 -y
conda activate uanwm
pip install torch==2.5.1 torchvision==0.20.1 --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
python -c "import torch, transformers; print(torch.__version__, torch.cuda.is_available(), transformers.__version__)"
```

## 3. Artifacts

Authenticate with Hugging Face only on the server. Never place a token in shell history, a config committed to Git, or an experiment record.

```bash
hf auth login
hf download facebook/dinov3-vitb16-pretrain-lvd1689m --local-dir pretrained/dinov3-vitb16
hf download DurYi/UA-NWM-Checkpoints ua-nwm/ua-nwm_best.pt --local-dir pretrained
hf download DurYi/AirGoal-10k --repo-type dataset --local-dir data --include "airgoal10k/**"
```

Optional visualization artifact:

```bash
hf download DurYi/UA-NWM-Checkpoints raev2-dinov3b-k1-airgoal10k-ft/step_0010000.pt --local-dir pretrained
```

## 4. Cheap smoke tests

Ranking, evenly sampled small subset:

```bash
CUDA_VISIBLE_DEVICES=0 python uanwm/eval/ranking_eval.py \
  --config configs/ua_nwm.yaml \
  --checkpoint pretrained/ua-nwm/ua-nwm_best.pt \
  --root data/airgoal10k/test \
  --score_metric hep --dump_deterministic --dump_raw \
  --max_cases 4 \
  --output_dir results/smoke/offline_ranking/UA-NWM
```

Planning, one case:

```bash
CUDA_VISIBLE_DEVICES=0 python uanwm/eval/planning_eval.py \
  --config configs/ua_nwm.yaml \
  --checkpoint pretrained/ua-nwm/ua-nwm_best.pt \
  --root data/airgoal10k/test \
  --score_metric hep \
  --sampler anchor --num_samples 32 --topk 16 --opt_steps 3 --deterministic \
  --dump_raw --max_cases 1 \
  --output_dir results/smoke/offline_planning/UA-NWM
```

Do not compare smoke-subset metrics with the paper.

## 5. Full released-checkpoint reproduction

```bash
GPU=0 bash scripts/eval_ranking.sh
GPU=0 bash scripts/eval_planning.sh
```

Copy the matching templates before running and fill them immediately after each result is produced.

## 6. Visualization

```bash
TRAJ=traj_000364 MODE=both GPU=0 \
PSEUDO_GOAL=data/airgoal10k/pseudo_goals/test/traj_000364 \
bash scripts/visualize_uncertainty.sh
```

RAEv2 output is qualitative only; all actual scoring remains in DINO latent space.

## 7. Release checklist before deleting a rented server

- push all code/document changes;
- save self-trained checkpoints, metrics, raw per-case JSON, logs, curves, and selected figures;
- record SHA-256 for self-trained checkpoints;
- record the final Git commit and config checksum;
- verify that copied artifacts open correctly away from the server;
- public datasets and public pretrained weights do not need redundant backup.

## Training continuity warning

The current training entry points are safely separable after a stage has completed, but they do not provide exact mid-stage continuation. `staged_train.py --resume` reloads model weights while the optimizer, scheduler, and stage step counter restart; `train_hep.py` exposes no resume argument. Before renting hardware for full training, reserve a continuous window for each stage or implement and review exact checkpoint-state restoration. Never describe a weight warm-start as an exact resumed paper run.
