# Proposed architecture
Status: design, not deployed.

Components: web frontend for agreement creation and milestone review; wallet signing by users; Soroban escrow contract; event indexer and read-only dashboard; off-chain evidence store with hashes (no personal data on-chain); optional Stellar Classic asset verification.

First vertical: construction supplier or contractor payments. A buyer funds an agreed amount of a designated test asset; 30% is paid to the seller and 70% retained in escrow. Authorized milestone approval releases the balance. Disputes, expiry and refunds must be explicitly specified and tested. Blockchain alone does not verify physical work; the approval actor must be identified.

MVP boundaries: one agreement per instance initially, one test asset, no exchange or custody service, no real funds, no investment promises. Assess fees, rounding, authentication, storage TTL, recovery, data protection and contract upgrade policy before deployment.

Official technical reference: https://developers.stellar.org/
