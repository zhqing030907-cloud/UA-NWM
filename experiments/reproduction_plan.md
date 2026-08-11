# Gated reproduction plan

## Gate A: local preparation

Status: complete except for the personal GitHub fork and external gated-model approval.

Exit criteria:

- frozen upstream commit recorded;
- dedicated branch created;
- paper-to-code map and reference metrics recorded;
- large artifacts ignored;
- local static checks pass;
- GitHub fork and DINOv3 access are ready.

## Gate B: one-GPU environment smoke test

Compute: one GPU; no training.

Tasks:

1. create the pinned Python 3.10 environment;
2. download DINOv3, the released UA-NWM checkpoint, and AirGoal-10k directly on the server;
3. verify expected paths and dataset counts;
4. load one batch and one checkpoint;
5. run one ranking case with both scorers;
6. run one planning case;
7. record peak memory and wall-clock time.

Exit criteria: data loading, DINO encoding, model rollout, HEP scoring, deterministic scoring, raw-result dumping, and metric parsing all succeed.

## Gate C: released-checkpoint offline reproduction

Compute: one GPU.

Tasks:

1. full trajectory ranking on all test cases;
2. CPU-only metric recomputation from raw dumps;
3. full deterministic CEM planning for both scorers;
4. CPU-only metric recomputation;
5. selected HEP visualizations.

Exit criteria: all own-method rows in `paper_targets.json` have reproduced values or a documented discrepancy analysis.

## Gate D: local analysis while no server is available

Compute: local CPU.

Tasks:

- compare raw and aggregate metrics;
- inspect per-case changes between HEP and deterministic scoring;
- build error distributions and identify failure cases;
- compare qualitative projections with the paper;
- finish the released-checkpoint reproduction report.

## Gate E: reduced training smoke test

Compute: one GPU.

Purpose: verify training plumbing only. Reduced-step results must never be reported as paper reproduction numbers.

Tasks: tiny-subset Stage 1, Stage 2, Stage 3, checkpoint handoff, resume behavior, and a few evaluation cases.

Exit criteria: loss is finite, checkpoints are written and reloadable, stages connect correctly, and runtime can be projected.

## Gate F: full training

Compute: four GPUs for Stage 1+2; one GPU for Stage 3 and evaluation.

Order:

1. Stage 1: 10k steps;
2. Stage 2: 24k steps, eight-step rollout;
3. Stage 3: 8k steps on frozen backbone;
4. ranking, planning, metric recomputation, and report.

Do not begin full training until Gates B--E pass. If server availability is fragmented, split only at completed stage boundaries and preserve `stage1_best.pt`, `stage2_best.pt`, and final HEP checkpoints. The released `--resume` path is a weight warm-start rather than an exact optimizer/scheduler/global-step resume, and Stage 3 has no resume argument. Each individual stage therefore needs a continuous execution window unless an exact-resume patch is implemented and validated first. Do not change the paper batch configuration merely to fit a single card.
