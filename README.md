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
    E -. blocked by .-> RC[RuntimeClass sandbox]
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
| 02 | Secrets scoping | credential theft | planned |
| 03 | Pod Security Standards | container escape via root | planned |
| 04 | RuntimeClass isolation | kernel-level escape | planned |
| 05 | Admission control (OPA) | non-compliant workloads | planned |
| 06 | Supply chain (cosign) | poisoned images | planned |

Each exercise folder has a `NOTES.md` (what I did, what I found, the security claim)
and the manifests applied.

## Key finding so far

**Egress is unrestricted by default.** A pod reached the open internet freely
(curl → 200). A default-deny NetworkPolicy closed it (→ 000, including raw-IP and
DNS). A scoped allowlist restored DNS while keeping web egress blocked — least
privilege, one destination at a time. DNS itself is an exfil channel, so egress
control must cover all outbound, not just web.# k8s-agent-security-lab
