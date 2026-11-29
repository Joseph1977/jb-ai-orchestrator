# Review — OpenCodeExecutionEngine implementation plan
Version: 20
Model: gpt-5.6-sol-medium
Verdict: CHANGES_REQUESTED

## Points
1. P028 [major] (D29, S1, T1, F1, R1, V1, C-1, In-3, Done) The required `start → stop --forget → start` credential test cannot pass: D29 makes `--forget` delete control state without signalling the live supervised child, while `start` must refuse its still-bound port; the same conflict leaves the documented restart procedure ambiguous → Replace it with an executable sequence (for example stop normally, or manually terminate an orphan before forgetting stale state), then align Slice 3, tests, docs, risk, and validation while still proving the credential survives.

## Coverage
- ok: D11, D15, D18, D25
- D29, S1, T1, F1, R1, V1: P028
