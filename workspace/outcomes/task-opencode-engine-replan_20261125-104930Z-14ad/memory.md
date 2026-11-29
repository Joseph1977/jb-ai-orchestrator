# Memory — OpenCodeExecutionEngine implementation plan (continued)

## Settled decisions
- D9 — P025 (v17): OpenCode reports `workspace_free=true`.
- D10 — P025 (v17), P027 (v18): never-waivable `durable_resume` resume gate after D7 on all three resume paths, exact errors, no state mutation.
- D11 — P025 (v17): sidecar operator-owned via the Slice 3 script, outlives orchestrator crashes; scratch-dir cleanup; server credential sent when set.
- D12 — P025 (v17): MCP-only listing without a `LocalToolContext`; bearer bound to the scope id.
- D14 — P025 (v17): stop sequence keyed by scope id; legacy response waits for it.
- D15 — P025 (v17): sidecar crash or restart behaviour stated; nothing restarts it automatically.
- D20 — P025 (v17): unclaimed legacy scopes use the scope stopping flag; `lost` cannot occur.
- D24 — P025 (v17): deadline also created at legacy entry for OpenCode.
- D25 — P025 (v17): hook reload only when a `LocalToolContext` exists.
- D28 — P025 (v17): bounded unclaimed runner for legacy `executeRequest` under OpenCode.
- S1 — P025 (v17), P026 (v18), P027 (v18): Slice 2 exit adds row/parent equality; Slice 3 delivers and proves `scripts/opencode_sidecar.py`; Slice 4 exit adds the resume gate.
- T1 — P025 (v17), P026 (v18), P027 (v18): AG-UI and legacy mismatch-direction tests, resume-gate tests, sidecar script tests, credential redaction.
- F1 — P025 (v17): sidecar script, `sidecar.json`, script test and readme sidecar section added.
- R1 — P025 (v17): operator-owned sidecar crash risk added.
- V1 — P025 (v17): Slice 3 start/stop cycle; Slice 6 teardown and sidecar-crash checks.
- D4 — P026 (v18): resume resolves from the await row only after D7's row/`Execution` equality check, then the D10 resume gate.
- D7 — P026 (v18): row/`Execution` engine and version equality required on orchestrator, AG-UI and legacy resume before any claim; check points updated; divergence message added.
- D8 — P027 (v18): names the D7 and D10 refusals of an `opencode`/1 await row.
## Coverage
Audit: done v17
- verified v17: Q1, Q5, C-2, C-3, C-4, C-6, C-7, C-8, In-1, In-6, Out-1, Out-2, Out-4, W1, G1, D1, D2, D3, D6, D12, D13, D14, D16, D17, D19, D20, D21, D22, D23, D24, D25, D26, D27, D28, A3, A8, A14
- verified v18: Q2, Q3, Q4, Q6, C-5, In-2, In-4, Out-3, D4, D5, D7, D8, D9, D10, D15, R1
- open Q7: P028
- open Done: P028, P029
- open C-1: P028, P029
- open In-3: P028, P029
- open In-5: P028
- open D11: P028
- open D18: P028
- open A1: P028
- open A15: P028, P029
- open S1: P028, P029
- open T1: P028, P029
- open F1: P028
- open V1: P028
## Open points
- P028 [major] (D11, D18, A15, S1, T1, F1, V1, C-1, In-3, In-5, Done) maintained v18: Slice 3 validates a caller-supplied artifact but still names no immutable source or acquisition step, and its generated credential file is not connected to `OP…
- P029 [major] (A15, S1, T1, C-1, In-3, Done) new v18: `stop` sends SIGTERM/SIGKILL from a pid file, while “stale pid file handled” does not require process-identity verification; PID reuse or state tampering could…
## Observations
## Closed points
- pre-memory: P001, P002, P003, P004, P005, P006, P007, P008, P009, P010, P011, P012, P013, P014, P015, P016, P017, P018, P019, P020, P021, P022, P023, P024 closed before memory (no detail carried)
- P025 [major] (legacy) closed v17 fixed: D9–D10 set `workspace_free=false` and always reject legacy `/v1/agent/executeRequest` and workspace-free AG-UI, so the engine resolver at those entry points ca…
- P026 [major] (D4, D5, D7, T1, Q2, Q6, C-5, In-2, Done) closed v18 fixed: D7 checks an await row against its parent `Execution` only on orchestrator resume; AG-UI and legacy resolve from the row alone, so inconsistent durable identit…
- P027 [major] (D8, D9, D10, T1, Q3, Q4, Q6, In-4, Out-3, Done) closed v18 fixed: OpenCode v1 reports `durable_resume=false`, but D10 defines no resume-path capability gate; a valid `opencode`/1 await row on an enabled deployment can therefo…
## User decisions / retired IDs
## Round log
- pre-memory trend: v1=1, v2=3, v3=2, v4=4, v5=1, v6=1, v7=3, v8=2, v9=2, v10=1, v11=1, v12=1, v13=1, v14=1, v15=1, v16=1
- seed v16: memory started, audit pending
- v17 audit: responses 1 (accepted 1, partly 0, pushed back 0, closed by user 0); CHANGES_REQUESTED open 0/3/0; new 3, late 0, observations 0, maintained 0, closed 1
- v18 converge: responses 3 (accepted 3, partly 0, pushed back 0, closed by user 0); CHANGES_REQUESTED open 0/2/0; new 1, late 0, observations 0, maintained 1, closed 2
