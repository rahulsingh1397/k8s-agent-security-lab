## What I did
Enforced the Pod Security Standard "restricted" on a namespace via label, then tested it with a root pod and a hardened pod.

## What I found
- No enforcement: a root nginx pod runs fine — the baseline hole (matches the foundations finding that nginx runs as uid 0).
- Label enforce=restricted applied: the same root pod is REJECTED at admission (Forbidden), never starts. Four violations: allowPrivilegeEscalation != false, unrestricted capabilities (must drop ALL), runAsNonRoot != true, seccompProfile not set.
- A hardened pod (runAsNonRoot, runAsUser 1000, drop ALL capabilities, allowPrivilegeEscalation false, seccompProfile RuntimeDefault, unprivileged image) is ACCEPTED and runs.

## The security claim
Pod Security Standards enforce a security baseline at admission — over-privileged pods can't even start, no wiki rule to ignore. Three levels (privileged/baseline/restricted), three modes (enforce/warn/audit); roll out with warn first, then enforce. Note: stock nginx needs root to bind port 80, so hardening the spec isn't enough — the image itself must be built to run unprivileged. This is the direct fix for the root-by-default finding from foundations.
