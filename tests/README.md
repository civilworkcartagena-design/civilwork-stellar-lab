# Test plan
Pending implementation and execution. Record version, environment, test ID, expected/actual outcome and evidence.
- T01: funding 100 units sends 30 and retains 70.
- T02: authorized approval releases retained balance once.
- T03: unauthorized approval or refund fails.
- T04: insufficient balance fails atomically.
- T05: rounding conserves integer base units.
- T06: disputes prevent ordinary release; authorized resolution follows specified policy.
- T07: expiry/refund policy and deadline boundaries.
- T08: repeat calls, invalid amounts and initialization.
- T09: storage expiry, event reconciliation, network isolation.
No test is claimed passed until executed and recorded.
