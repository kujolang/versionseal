# Replica merge performance

VersionSeal resolves revocation precedence first, then compares replica versions. Only equal-version records need canonical JSON comparison for divergence. Source validation, conflict order and sorted record output follow the existing contract.

Three alternating samples merged 600 synthetic version upgrades on Kujo 1.10.0 and Intel macOS. Against baseline 8883067b751a72004200acbd22d9a021c5bb779d, median merge time dropped from 539.38 ms to 202.45 ms, a 62.5% reduction. All six complete merge results had identical SHA-256 hashes. This measures only the in-memory merge.

Both revisions passed `scripts/validate.sh`, including contention and concurrent recovery. New assertions cover both version arrival orders and precedence for an older revocation.
