# k8s-agent-security-lab

A hands-on lab hardening a Kubernetes cluster against agent-workload threats —
one security control per directory, each built attacker-first: prove the hole,
then close it.

Built on a prod-shaped local cluster: **kind** (3 nodes: 1 control-plane + 2 workers)
with **Calico** enforcing NetworkPolicies, on Windows / WSL2 / Ubuntu.

## Threat model

A compromised or prompt-injected workload tries to exfiltrate data and escalate.
Each control breaks one link of the kill chain.

```mermaid
flowchart LR
    A[compromised pod] --> B[reach the internet]
    B --> C[steal credentials]
    C --> D[escape to host]
    D --> E[exfiltrate data]

    B -. blocked by .-> NP[NetworkPolicy egress]
    C -. blocked by .-> SE[secrets scoping]
    D -. blocked by .-> PSS[Pod Security Standards]
    D -. blocked by .-> RC[RuntimeClass sandbox]
```

## Where each control attaches

```mermaid
flowchart TB
    subgraph life[a pod's lifecycle]
        direction TB
        AD[admission gate] --> RUN[running pod]
    end
    PROV[image provenance / cosign] -. before it runs .-> AD
    PSS2[Pod Security Standards] -. before it runs .-> AD
    RBAC[RBAC least-privilege] -. while running .-> RUN
    NPOL[NetworkPolicy egress] -. while running .-> RUN
    SEC[secrets scoping] -. while running .-> RUN
    RUNTIME[RuntimeClass isolation] -. how contained .-> RUN
```

## Exercises

| # | Control | Threat it breaks | Status |
|---|---------|------------------|--------|
| 01 | NetworkPolicy egress | data exfiltration | done |
| 02 | Secrets scoping | credential theft | done |
| 03 | Pod Security Standards | container escape via root | done |
| 04 | RuntimeClass isolation | kernel-level escape | done |
| 05 | Admission control (Gatekeeper) | non-compliant workloads | done |
| 06 | Supply chain (cosign) | poisoned images | planned |

Each exercise folder has a `NOTES.md` (what I did, what I found, the security claim)
and the manifests applied.

## Key findings

**01 — Egress is unrestricted by default.** A pod reached the open internet freely
(curl → 200). A default-deny NetworkPolicy closed it (→ 000, including raw-IP and
DNS). A scoped allowlist restored DNS while keeping web egress blocked — least
privilege, one destination at a time. DNS itself is an exfil channel, so egress
control must cover all outbound, not just web.

**02 — Secrets are encoded, not encrypted.** A mounted Secret was readable as
plaintext from inside the pod (env var) and trivially base64-decoded from outside
via API read access (`type: Opaque`). At rest in etcd it's the same base64 unless
encryption-at-rest is enabled. Mitigations: external vault, short-lived/rotating
credentials, tight RBAC on who can read Secrets.

**03 — Root-by-default is stopped at admission.** With no enforcement a root nginx
pod ran fine. Labelling the namespace `enforce=restricted` caused the same pod to
be rejected at admission (runs as root, privilege escalation, undropped
capabilities, no seccomp). A properly hardened pod was accepted — proving the
control is a filter, not a ban. Secure-by-default beats a wiki rule.

**04 — Runtime isolation is a node-level dependency.** A RuntimeClass (`gvisor` →
`runsc`) resolved and the pod scheduled, then failed at sandbox creation
(`no runtime for runsc is configured`). Selecting stronger isolation in the pod
spec is only half the control — the runtime (gVisor/Kata) must be installed and
registered on the node. Mechanism and dependency both demonstrated.

## The stance

Assume the workload will eventually be compromised, and design so it doesn't
matter: least privilege, controlled egress, enforced-at-admission restrictions,
verified provenance, and isolation chosen per workload. The same thinking applies
to an AI agent — assume it gets hijacked, limit what it can reach, contain what it
can do.
