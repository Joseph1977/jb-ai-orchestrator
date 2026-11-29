# Review — OpenCodeExecutionEngine implementation plan
Version: 19
Model: gpt-5.6-sol-medium
Verdict: CHANGES_REQUESTED

## Points
1. P028 [major] (D11, D18, D29, A15, S1, T1, F1, V1, C-1, In-3, In-5, Done) `start` generates a new credential while `validate_config` reads the credential file once; after the sidecar crash/restart D11/D15 require operators to perform, the live orchestrator keeps the old value and cannot authenticate, so restart does not restore service without an unstated orchestrator restart → Preserve the verified credential across sidecar restarts or specify coordinated orchestrator reload/restart, and test crash→forget/start→authenticated segment with the intended operator procedure.
2. P029 [major] (D29, A15, S1, T1, R1, V1, C-1, In-3, Done) Linux opens the pidfd after identity validation, leaving the exact exit/PID-reuse race between check and handle acquisition; macOS explicitly retains a check-to-kill race, so an unrelated process can still be signalled despite P029's requirement → Acquire and retain an identity-bound handle before validation and signal only through it; where unavailable, use a safe shutdown mechanism or refuse signalling, and test reuse precisely between validation and signal-handle acquisition.

## Coverage
- D11, D18, F1: P028
- D29, A15, S1, T1, V1: P028, P029
- R1: P029
