## What I did
Created a Kubernetes Secret, mounted it into a pod as an env var, then read it two ways.

## What I found
- Inside the pod: env printed DB_PASSWORD in plaintext — any code or attacker in the pod reads mounted secrets instantly.
- From outside: get secret -o yaml shows the value as base64 (type Opaque); base64 -d decodes it in one line. Anyone with API read access to the Secret cracks it without touching the pod.

## The security claim
Kubernetes Secrets are base64-encoded, not encrypted. Opaque means arbitrary key/value, not protected. At rest in etcd it's the same base64 unless encryption-at-rest is explicitly enabled. Two exposures: plaintext in the pod env, and trivial decode via API read. Mitigations: external vault, short-lived/rotating credentials, tight RBAC on who can read Secrets.
