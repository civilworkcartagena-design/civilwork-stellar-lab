# Escrow MVP specification
Status: specification only; implementation pending.

Actors: buyer, seller, milestone approver, optional dispute resolver. Authenticate all state-changing actions with the relevant address. Define whether roles may overlap before implementation.

States: Created -> Funded -> Released or Refunded; Funded -> Disputed -> Released or Refunded. Funding sends 30% to seller and retains 70%, atomically; compute amounts in integer base units with explicit rounding and conservation of funds. Refund applies to retained funds only, not the already-paid advance. Define deadlines and dispute resolution policy before coding. No automatic proof of physical milestones.

Acceptance: authorized funding and approval, unauthorized action rejection, insufficient balance rollback, duplicate action rejection, correct rounding and conservation, dispute freezes release, expiry/refund behavior, event consistency, TTL and recovery testing.

Use Testnet only. SDK/CLI versions to be selected and pinned after checking official documentation. No production deployment.
