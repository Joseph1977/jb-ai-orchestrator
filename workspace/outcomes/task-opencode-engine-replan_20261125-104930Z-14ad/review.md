# Review — OpenCodeExecutionEngine implementation plan
Version: 18
Model: gpt-5.6-sol-medium
Verdict: CHANGES_REQUESTED

## Points
1. P028 [major] (D11, D18, A15, S1, T1, F1, V1, C-1, In-3, In-5, Done) Slice 3 validates a caller-supplied artifact but still names no immutable source or acquisition step, and its generated credential file is not connected to `OPENCODE_SERVER_CREDENTIAL`; a fresh checkout therefore cannot reproduce the pinned cycle or authenticate the adapter → Specify the verified acquisition/cache contract and exact credential handoff/loading path; test both from a clean checkout before fixture capture.
2. P029 [major] (A15, S1, T1, C-1, In-3, Done) `stop` sends SIGTERM/SIGKILL from a pid file, while “stale pid file handled” does not require process-identity verification; PID reuse or state tampering could kill an unrelated process → Persist and validate artifact identity plus a start token before signaling, refuse stale/tampered records without signals, and test reused-PID and tampered-state cases.

## Coverage
- D11, D18, F1, V1: P028
- A15, S1, T1: P028, P029
- ok: D4, D7, D8, D10, D15, R1

## Pushback assessment
