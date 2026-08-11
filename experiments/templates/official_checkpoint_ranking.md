# Official-checkpoint ranking run

Status: planned

```text
Date/time:
Git commit:
Config path and SHA-256:
GPU:
Python / torch / transformers:
Dataset revision:
Dataset counts:
Checkpoint SHA-256:
Command:
Wall-clock time:
Peak GPU memory:
Output directory:
```

## Results

| Strategy | Candidates | ATE | RPE | Paper ATE | Paper RPE | Difference |
|---|---:|---:|---:|---:|---:|---|
| UA-NWM deterministic | 8 | | | 1.39 | 0.38 | |
| UA-NWM | 8 | | | 1.26 | 0.35 | |
| UA-NWM deterministic | 16 | | | 1.33 | 0.36 | |
| UA-NWM | 16 | | | 1.17 | 0.33 | |
| UA-NWM deterministic | 32 | | | 1.27 | 0.35 | |
| UA-NWM | 32 | | | 1.09 | 0.30 | |

## Validation

- [ ] `per_case.json` exists for both strategies.
- [ ] `compute_metrics.sh` reproduces the saved aggregate metrics.
- [ ] Full test split was used.
- [ ] HEP improves over the deterministic scorer at 8/16/32 candidates.
- [ ] Any discrepancy from the paper has a written investigation.
