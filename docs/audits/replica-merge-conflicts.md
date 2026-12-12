# Replica merge conflict coverage

VersionSeal now detects disagreements for every observed record ID, revocation class, and version in a merge. Previously the candidate selected for output was also the comparison baseline, so processing a newer decision first could hide a disagreement between two older records. The selected records still follow revocation precedence and version ordering. The existing conflict receipt format is preserved.

This change retains one comparison record per distinct rank within the existing 10,000-input bound. It compares canonical JSON only when two records share a rank.

Baseline and candidate both passed `bash scripts/validate.sh`, including storage, audit, recovery, contention, and offline signature fixtures. The new merge tests check both version arrival orders and identical duplicates. Local validation used the installed Kujo runtime because the repository's referenced release binary was absent.
