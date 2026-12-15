# Security handoff for RQ-LOCUS7A111822Q8

The job requires an uncommitted handoff and has no PR to enqueue. During the real-binary smoke, the authority client in `crates/locus-core/src/authority_anchor.rs` reported `Operation not permitted (os error 1)` when connecting to its Unix socket. A standalone probe reproduced the error for both Unix and loopback TCP connections. The offline CI cases passed.

The change touches `.github/workflows/ci.yml` and `scripts/hub-smoke-home-exit-cleanup.test.mjs`. Test counts and commands are in [BRIDGE_NOTES.md](BRIDGE_NOTES.md).

## RQ-LOCUS8A111822Q8

The offline regression in `scripts/hub-smoke-home-exit-cleanup.test.mjs` passed. This environment denied Unix socket connections with `Operation not permitted (os error 1)`, blocking the real-binary broker path exercised by `scripts/hub-smoke.sh` through `crates/locus-core/src/authority_anchor.rs`. Six Node cases and one Bash case in the broader suite failed. The change is an uncommitted handoff with no PR to enqueue. See [BRIDGE_NOTES.md](BRIDGE_NOTES.md) for commands and counts.

## RQ-LOCUS18A111822Q8

The job requires an uncommitted handoff. There is no job PR to enqueue. The regression is in `scripts/tests/dogfood-tmpdir.sh`. See [BRIDGE_NOTES.md](BRIDGE_NOTES.md) for verification.

## RQ-LOCUS5A121023Q8

The requested regression already landed in PR #1172 in `scripts/tests/dogfood-tmpdir.sh` and runs in `.github/workflows/ci.yml`. There is no job PR to enqueue. The offline case passed. This runner denies loopback TCP connections with `EPERM`, so the live HTTP cases in `scripts/dogfood-mt-tmpdir-containment.test.mjs` and `scripts/dogfood.test.mjs` failed. See [BRIDGE_NOTES.md](BRIDGE_NOTES.md) for verification.
