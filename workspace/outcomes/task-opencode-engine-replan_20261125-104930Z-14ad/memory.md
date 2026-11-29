# Memory — OpenCodeExecutionEngine implementation plan (continued)

## Settled decisions
- D9 — P025 (v17): OpenCode reports `workspace_free=true`.
- D10 — P025 (v17): `workspace_free` gate removed; legacy global AG-UI tool gate added; hooks gate passes for runs with no workspace.
- D11 — P025 (v17): sessions tagged by scope id (`run_pk` or `legacy:<execution_id>`).
- D12 — P025 (v17): MCP-only listing without a `LocalToolContext`; bearer bound to the scope id.
- D14 — P025 (v17): stop sequence keyed by scope id; legacy response waits for it.
- D15 — P025 (v17): sweep covers legacy scopes; legacy crash residual stated.
- D20 — P025 (v17): unclaimed legacy scopes use the scope stopping flag; `lost` cannot occur.
- D24 — P025 (v17): deadline also created at legacy entry for OpenCode.
- D25 — P025 (v17): hook reload only when a `LocalToolContext` exists.
- D28 — P025 (v17): bounded unclaimed runner for legacy `executeRequest` under OpenCode.
- S1 — P025 (v17): Delivery slices anchored; Slices 5–6 exits cover D28, workspace-free AG-UI and legacy.
- T1 — P025 (v17): Test matrix anchored and merged; workspace-free AG-UI and legacy tests added.
- F1 — P025 (v17): Files anchored; `unclaimed.py` added; readme notes MCP-only workspace-free and legacy runs.
- R1 — P025 (v17): Risks anchored; legacy deadline and crash residuals added; lines reworded to not start with anchor IDs.
- V1 — P025 (v17): Validation anchored; Slice 6 manual run covers legacy and workspace-free AG-UI.
## Coverage
Audit: done v17
- verified v17: Q1, Q5, C-2, C-3, C-4, C-6, C-7, C-8, In-1, In-6, Out-1, Out-2, Out-4, W1, G1, D1, D2, D3, D6, D12, D13, D14, D16, D17, D19, D20, D21, D22, D23, D24, D25, D26, D27, D28, A3, A8, A14
- open Q2: P026
- open Q3: P027
- open Q4: P027
- open Q6: P026, P027
- open Q7: P028
- open Done: P026, P027, P028
- open C-1: P028
- open C-5: P026
- open In-2: P026
- open In-3: P028
- open In-4: P027
- open In-5: P028
- open Out-3: P027
- open D4: P026
- open D5: P026
- open D7: P026
- open D8: P027
- open D9: P027
- open D10: P027
- open D11: P028
- open D15: P028
- open D18: P028
- open A1: P028
- open S1: P028
- open T1: P026, P027
- open F1: P028
- open R1: P028
- open V1: P028
## Open points
- P026 [major] (D4, D5, D7, T1, Q2, Q6, C-5, In-2, Done) new v17: D7 checks an await row against its parent `Execution` only on orchestrator resume; AG-UI and legacy resolve from the row alone, so inconsistent durable identit…
- P027 [major] (D8, D9, D10, T1, Q3, Q4, Q6, In-4, Out-3, Done) new v17: OpenCode v1 reports `durable_resume=false`, but D10 defines no resume-path capability gate; a valid `opencode`/1 await row on an enabled deployment can therefo…
- P028 [major] (D11, D15, D18, A1, S1, F1, R1, V1, Q7, C-1, In-3, In-5, Done) new v17: The plan assumes an operator-launched pinned sidecar, but no slice owns a reproducible acquisition/startup configuration, optional server credential, shutdown…
## Observations
## Closed points
- pre-memory: P001, P002, P003, P004, P005, P006, P007, P008, P009, P010, P011, P012, P013, P014, P015, P016, P017, P018, P019, P020, P021, P022, P023, P024 closed before memory (no detail carried)
- P025 [major] (legacy) closed v17 fixed: D9–D10 set `workspace_free=false` and always reject legacy `/v1/agent/executeRequest` and workspace-free AG-UI, so the engine resolver at those entry points ca…
## User decisions / retired IDs
## Round log
- pre-memory trend: v1=1, v2=3, v3=2, v4=4, v5=1, v6=1, v7=3, v8=2, v9=2, v10=1, v11=1, v12=1, v13=1, v14=1, v15=1, v16=1
- seed v16: memory started, audit pending
- v17 audit: responses 1 (accepted 1, partly 0, pushed back 0, closed by user 0); CHANGES_REQUESTED open 0/3/0; new 3, late 0, observations 0, maintained 0, closed 1
