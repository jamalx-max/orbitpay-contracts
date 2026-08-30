# Contract Invariants

## Treasury signer-set consistency

A withdrawal request is bound to the signer-set version present when it is created. Adding or removing a signer, or changing the approval threshold, advances that version and makes all earlier pending or approved requests stale. Stale requests cannot be approved or executed and return `StaleSignerSet`; a replacement withdrawal must be created under the current version. This prevents approvals collected under different signer sets or thresholds from being combined.
