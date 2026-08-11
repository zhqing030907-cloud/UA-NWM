# Phase 0 completion record

Date: 2026-08-11 (Asia/Shanghai)

## Frozen upstream state

- Paper: *Uncertainty-Aware World Model for Aerial Image-Goal Navigation*, arXiv:2608.05597v1.
- Official repository: <https://github.com/DurYi/UA-NWM>
- Upstream branch: `main`
- Frozen upstream commit: `399960ce5fea5a3aa98084beaf44d92c2def9774`
- Commit date: 2026-08-07 14:24:57 +08:00
- Local reproduction branch: `codex/reproduce-baseline`
- Personal fork / `origin`: `https://github.com/zhqing030907-cloud/UA-NWM.git`
- `configs/ua_nwm.yaml` SHA-256: `B0E8F04100179FFFF8ED823673A6AE93881BBC1EBAC7C3F9D1FB8B29EFD58F76`

Do not silently advance the frozen commit during a reproduction run. If upstream changes are adopted, record the new commit and the reason in a new experiment entry.

## Completed locally

- Fetched the official repository and configured it as `upstream`.
- Created a dedicated reproduction branch from the frozen official commit.
- Verified the repository layout and all official entry points.
- Parsed `configs/ua_nwm.yaml` and checked paper-critical hyperparameters.
- Verified split-list counts: 9,000 train / 1,000 validation / 1,000 test.
- Ran Python bytecode compilation for `uanwm/` and `scripts/` successfully.
- Added version-controlled experiment documentation and result templates.
- Confirmed that data, checkpoints, results, visualization outputs, logs, and local tools are ignored by Git.
- Recorded paper reference metrics in `paper_targets.json`.

## Static consistency findings

The released config agrees with the paper on the core offline recipe:

- frozen DINOv3 ViT-B/16, input 224 x 224, 196 patch tokens, feature dimension 768;
- context length 4, prediction horizon 8, 32 compressed tokens of dimension 384;
- six-layer, six-head causal predictor with AdaLN action conditioning;
- HEP scales `[1, 2, 7, 14]`, rank 2, ridge coefficient `1e-3` in code;
- Stage 1/2/3 maximum steps `10000 / 24000 / 8000`;
- Stage 1+2 per-GPU batch 12 under four-GPU DDP, effective batch 48;
- Stage 3 single-GPU batch 48 with a frozen deterministic backbone;
- ranking candidate counts 8/16/32;
- planning CEM uses 32 samples, 16 elites, and 3 iterations.

The local static compilation used Python 3.13.9 only to detect syntax errors. It is not a substitute for the required Python 3.10 + CUDA runtime validation on the future server.

## Training continuity finding

`uanwm/staged_train.py --resume` loads model weights but does not restore the saved optimizer, scheduler, or global step into `run_stage`; `uanwm/train_hep.py` has no resume argument. Consequently, completed Stage 1 and Stage 2 checkpoints can be transferred between servers, but an interruption inside a stage is not an exact continuation with the released entry points. Server planning should provide a continuous window for each individual stage, or a separately reviewed exact-resume patch must be implemented before full training.

## Scope limitation found during Phase 0

The public repository directly exposes scripts for staged training, offline ranking, offline planning, metric recomputation, DINO-latent visualization, and a deployment adapter. It does not expose an equivalent one-command reproduction workflow for the paper's online AirSim table or for retraining all external baselines. The initial reproduction therefore targets the official offline UA-NWM and deterministic-baseline rows. This is a deliberate scope boundary, not an unnoticed omission.

## Remaining account-side prerequisites not stored in Git

- GitHub CLI authentication must be completed, or another authenticated Git credential path must be available.
- The user must request/accept access to the gated DINOv3 ViT-B/16 model on Hugging Face.
- A future server needs an authenticated Hugging Face session for the gated model.

No access token, device code, credential, dataset, or model weight should ever be committed.
