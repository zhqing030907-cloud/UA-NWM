# Environment and artifact manifest

Fill this file on the selected server before the first full evaluation.

## Frozen software target

- Repository commit: `399960ce5fea5a3aa98084beaf44d92c2def9774`
- Branch: `codex/reproduce-baseline`
- Baseline config SHA-256: `B0E8F04100179FFFF8ED823673A6AE93881BBC1EBAC7C3F9D1FB8B29EFD58F76`
- Python: 3.10
- PyTorch: 2.5.1+cu121
- torchvision: 0.20.1+cu121
- transformers: 5.3.0
- NumPy: 2.2.6
- CUDA wheel build: 12.1

## Server record

```text
Provider / instance:
GPU model and count:
VRAM per GPU:
Driver version:
OS:
Disk type and free space:
Persistent disk path:
Python executable:
Conda environment path:
```

## Artifact paths and provenance

```text
pretrained/dinov3-vitb16/
  source: facebook/dinov3-vitb16-pretrain-lvd1689m
  resolved revision / file hashes:

pretrained/ua-nwm/ua-nwm_best.pt
  source: DurYi/UA-NWM-Checkpoints
  SHA-256:

pretrained/raev2-dinov3b-k1-airgoal10k-ft/step_0010000.pt
  source: DurYi/UA-NWM-Checkpoints
  SHA-256:

data/airgoal10k/
  source: DurYi/AirGoal-10k
  resolved revision:
  train / val / test counts:
  action_stats.json SHA-256:
```

## Mandatory sanity output

```bash
python -c "import torch, transformers, numpy; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0)); print(transformers.__version__); print(numpy.__version__)"
nvidia-smi
git rev-parse HEAD
git status --short
```
