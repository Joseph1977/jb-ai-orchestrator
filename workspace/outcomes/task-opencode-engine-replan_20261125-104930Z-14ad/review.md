# Review — OpenCodeExecutionEngine implementation plan
Version: 17
Model: gpt-5.6-sol-medium
Verdict: CHANGES_REQUESTED

## Points
1. P026 [major] (D4, D5, D7, T1, Q2, Q6, C-5, In-2, Done) D7 checks an await row against its parent `Execution` only on orchestrator resume; AG-UI and legacy resolve from the row alone, so inconsistent durable identities can resume through a different engine despite D5's invariant → Require engine/version equality between `LLMState` and `Execution` on all three resume paths before any claim, and test both mismatch directions for AG-UI and legacy.
2. P027 [major] (D8, D9, D10, T1, Q3, Q4, Q6, In-4, Out-3, Done) OpenCode v1 reports `durable_resume=false`, but D10 defines no resume-path capability gate; a valid `opencode`/1 await row on an enabled deployment can therefore be claimed and passed to an engine that has no resume mode → Gate every resume entry point on `durable_resume` immediately after identity validation and before claim/run creation, with no state mutation, and test the exact REST and AG-UI errors.
3. P028 [major] (D11, D15, D18, A1, S1, F1, R1, V1, Q7, C-1, In-3, In-5, Done) The plan assumes an operator-launched pinned sidecar, but no slice owns a reproducible acquisition/startup configuration, optional server credential, shutdown policy, or cleanup; Slice 3 fixture capture and V1 manual validation therefore lack an executable prerequisite → Make Slice 3 produce and validate a pinned start/stop procedure or artifact, define credential and crash-survival ownership, and name teardown and smoke checks while keeping production packaging in Out-3.

## Coverage
- Q2, C-5, In-2, D4, D5, D7: P026
- Q3, Q4, In-4, Out-3, D8, D9, D10: P027
- Q6, T1: P026, P027
- Q7, C-1, In-3, In-5, D11, D15, D18, A1, S1, F1, R1, V1: P028
- Done: P026, P027, P028
- ok: Q1, Q5, C-2, C-3, C-4, C-6, C-7, C-8, In-1, In-6, Out-1, Out-2, Out-4, W1, G1, D1, D2, D3, D6, D12, D13, D14, D16, D17, D19, D20, D21, D22, D23, D24, D25, D26, D27, D28, A3, A8, A14
