# Publishing House hardening, 2026-11-28

Repository `kujolang/versionseal`, branch `main`. Baseline `24204650c784aa92155675fcd2872c42b8860789`.
Verified implementation `68585d0083a4fdc070bc0483432f43930c7bb715`.

Immutable approval and exact-version verification records. PressWire consumes compatible approval evidence.

## Findings

| ID | Priority | Area | Finding | Action | Status |
|---|---|---|---|---|---|
| VS-01 | P1 | Record reads | The retained-byte ceiling did not count filter misses or malformed record bytes. | Track source bytes read and skip computing record digests for listings. | Fixed |
| VS-02 | P1 | Artifact inspection | Whole-state validation could hash up to 1,000 attachments, and small expected files were opened with the 64 MiB ceiling. | Cap a bulk validation at 256 MiB of declared artifact reads and bound each digest by its stored size. | Fixed |
| VS-03 | P1 | Signature verification | The HMAC adapter compared computed tags using ordinary equality. | Use the runtime's constant-time verifier and keep lowercase hex. | Fixed |

## Behavior and verification

In a 160-record filtered fixture, the first page went from inspecting 160 candidates to 128 and disclosed a continuation. Traversal still reaches all 160. Five valid approvals with 64 MiB attachments now stop before the fifth hash and report `scan_incomplete`. The fifth still verifies by ID. The record format, CLI commands, supported legacy records and single-record receipts remain compatible. Callers must use the existing cursor for truncated listings. No speed or memory improvement is claimed.

Baseline and candidate passed `KUJO_BIN=<released Kujo 1.10.0> bash scripts/validate.sh`. The candidate also passed on published Kujo 1.5.0, with warnings about interpreter-mode `eprint` resolution. New focused audit and query checks failed on the baseline and passed after the fixes. Current gates cover 32 distinct writers, one same-ID winner and 16 concurrent recovery workers. `git diff --check` passed.

## Scope

The review followed the CLI and library interfaces, input and output limits,
immutable local storage, concurrency and recovery, fixtures, package and CI
configuration, API compatibility, and the factory's offline dependency graph.
The tool invokes no model. The CLI keeps its bounded JSON result and existing
evidence files. No dependency change or live publishing was required. The
Publishing House Factory fixture was run in an isolated checkout against the
current tools. Its installation lock still controls which revisions are
deployed.
