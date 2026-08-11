# Official-checkpoint planning run

Status: planned

```text
Date/time:
Git commit:
Config path and SHA-256:
GPU:
Python / torch / transformers:
Dataset revision:
Checkpoint SHA-256:
Command:
CEM parameters:
Wall-clock time:
Peak GPU memory:
Output directory:
```

## Results

| Strategy | ATE | RPE | Paper ATE | Paper RPE | Difference |
|---|---:|---:|---:|---:|---|
| UA-NWM deterministic | | | 1.26 | 0.35 | |
| UA-NWM | | | 1.22 | 0.33 | |

## Validation

- [ ] CEM used 32 samples, 16 elites, and 3 iterations.
- [ ] Deterministic algorithms and fixed seeds were enabled.
- [ ] Both strategies ran their own CEM optimization.
- [ ] Full test split was used.
- [ ] Raw dumps and recomputed metrics agree.
- [ ] Any discrepancy from the paper has a written investigation.
