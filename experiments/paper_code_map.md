# Paper-to-code map

Paper version: arXiv:2608.05597v1
Code version: `399960ce5fea5a3aa98084beaf44d92c2def9774`

## Model and scoring

| Paper component | Paper reference | Repository implementation | Configuration |
|---|---|---|---|
| Frozen DINOv3 encoder | Eq. 16, Appendix B.1 | `uanwm/models/dino_encoder.py` | `model.encoder_name`, `freeze_encoder`, `image_size`, `patch_size` |
| Token compressor | Eq. 17 | `uanwm/models/token_compressor.py` | `compressed_tokens: 32`, `d_model: 384` |
| Delta encoder/decoder | Eqs. 18--22, 32--35 | `uanwm/models/delta_tokenizer.py` | `model.delta_aware` |
| Action-conditioned causal predictor | Eqs. 23--25 | `uanwm/models/causal_transformer.py`, `uanwm/models/adaln.py` | depth 6, heads 6, action dim 4 |
| Token fuser / deterministic mean | Eq. 26 | `uanwm/models/token_fuser.py` | two cross-attention blocks, 196 outputs |
| Autoregressive world model | Eqs. 12--14 | `uanwm/models/world_model.py` | context 4, rollout 8 |
| HEP basis prediction | Eqs. 27--30 | `uanwm/models/hep.py` | scales 1/2/7/14, rank 2, contextual cross-attention |
| Deterministic score | Eq. 40 | `uanwm/eval/scoring.py` | `score_metric=dinov3_cosine` |
| HEP residual score | Eqs. 41--42 | `uanwm/models/hep.py`, `uanwm/eval/scoring.py` | `score_metric=hep` |

Important inference invariant: both scorers use the same checkpoint and deterministic rollout. HEP changes only final trajectory scoring; it is not fed back into dynamics.

## Training

| Stage | Paper description | Entry point | Frozen/trainable modules | Official steps |
|---|---|---|---|---:|
| 1 | representation and delta-tokenizer training | `uanwm/staged_train.py` via `scripts/train_all.sh` | DINO frozen; compressor, fuser, delta encoder/decoder trainable | 10,000 |
| 2 | deterministic action-conditioned prediction | same | representation modules mostly frozen; predictor trained; eight-step rollout | 24,000 |
| 3 | HEP training | `uanwm/train_hep.py` via `scripts/train_all.sh` | deterministic backbone frozen; HEP trainable | 8,000 |

The single source of truth is `configs/ua_nwm.yaml`. `scripts/train_all.sh` derives a head-free backbone config with batch 12 and a HEP config with batch 48.

## Offline evaluation

| Paper result | Entry point | Raw evidence | Aggregate evidence |
|---|---|---|---|
| Table 1, 8/16/32 ranking | `scripts/eval_ranking.sh` | `results/airgoal10k/offline_ranking/<strategy>/per_case.json` | `metrics.json` |
| Table 2, standalone planning | `scripts/eval_planning.sh` | `results/airgoal10k/offline_planning/<strategy>/per_case.json` | `metrics.json` |
| ATE/RPE recomputation | `scripts/compute_metrics.sh` | existing `per_case.json` | regenerated `metrics.json` |
| HEP qualitative analysis | `scripts/visualize_uncertainty.sh` | DINO latent, goal/pseudo-goal, predicted subspace | PNG panels under `visualization/` |

Ranking performs one rollout and dumps both scorers. Planning performs two separate CEM runs because each scoring function defines its own optimization objective.

## Public-code boundary

The current repository does not provide a paper-equivalent top-level runner for Table 3 online AirSim experiments or for training every third-party baseline in Tables 1--3. The `deploy/` directory is a real-world adapter, not a complete reproduction package for the paper's simulator or hardware setup. These results are not part of the initial core reproduction.
