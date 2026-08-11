# UA-NWM reproduction workspace

This directory stores lightweight, version-controlled evidence for the UA-NWM reproduction. Large datasets, pretrained weights, generated predictions, visualizations, and training checkpoints remain outside Git.

## Reproduction scope

The primary target is the paper-faithful offline workflow directly supported by the official repository:

1. reproduce the two in-paper rows, `UA-NWM` and `Deterministic Baseline (Ours)`, in AirGoal-10k trajectory ranking;
2. reproduce the same two methods in standalone CEM planning;
3. recompute ATE/RPE from raw `per_case.json` dumps;
4. inspect HEP qualitatively through the released DINO-latent visualization;
5. after all pretrained-checkpoint checks pass, train Stage 1--3 from scratch and repeat the offline evaluation.

The following are deliberately outside the initial scope: retraining every external baseline, online AirSim evaluation, real-UAV deployment, HEP ablations, alternative encoders, new datasets, and new methods. They may be reconsidered only after the core reproduction is complete.

## Files

- `phase0_summary.md`: frozen repository state, completed preparation, and remaining account-side actions.
- `paper_code_map.md`: mapping from the paper's equations/components to repository files.
- `reproduction_plan.md`: gated execution sequence organized by compute requirement.
- `environment.md`: environment and artifact manifest to fill on the future server.
- `server_runbook.md`: commands and stop/go gates for the first GPU server.
- `paper_targets.json`: machine-readable reference values from the paper.
- `templates/`: experiment records to copy when each run is executed.

## Recording rule

Every server run must record the Git commit, configuration checksum, command, GPU model, dependency versions, dataset/checkpoint provenance, random seed, output paths, final metrics, and whether the run is a smoke test or a paper-comparison run.
