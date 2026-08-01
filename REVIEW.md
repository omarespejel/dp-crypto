# Review Guidance

## Soundness And Totality

- Treat proof bytes, decoded proof fields, dimensions, round counts, and vector
  lengths as hostile input.
- Reject malformed proofs with a typed error. No proof-controlled `panic!`,
  `assert!`, `unwrap`, `expect`, or unchecked index may be reachable through a
  public verification API.
- Validate exact arity before indexing, allocating from a claimed dimension,
  mutating verifier state, or adding data to the Fiat-Shamir transcript.
- Preserve challenge order, domain separation, and transcript contents for
  every valid proof.
- Flag silent truncation between verifier-requested and proof-provided data.
- Reject oversized or undersized sumcheck round and evaluation vectors before
  doing work derived from their claimed dimensions.

## Implementation Boundaries

- Prefer narrow typed-error propagation to catch-all error conversion or broad
  verifier refactors.
- A panic-catching test may demonstrate the old bug, but `catch_unwind` is not
  an acceptable production repair because release profiles may use
  `panic = "abort"`.
- Keep public API changes minimal and explicitly account for downstream callers.
- Flag unrelated dependency or `Cargo.lock` drift.

## Required Evidence

- Keep an honest proof round trip as the compatibility control.
- Require deterministic rejection tests for incomplete rounds, extra rounds,
  wrong evaluation counts, inconsistent claims, and the exact malformed
  serialized proof being fixed.
- Exercise the public verifier API, not only an internal helper.
- Confirm malformed inputs return `Err` without relying on unwind behavior.
- State focused and workspace-level validation commands and separate any
  pre-existing failures.

Important findings identify the violated invariant, the proof-controlled input,
the reachable failure or attack, and the smallest safe fix. Do not raise generic
style or refactoring suggestions.
