# Foundations — Lab Findings

## Cluster Configuration

- **kind** cluster with Calico CNI (`disableDefaultCNI: true`)
- 1 control-plane + 2 worker nodes
- Config: `cluster/kind-calico.yaml`

## Key Findings

### 1. Pod Respawn Behavior

When a pod is deleted (e.g. via `kubectl delete pod`), the ReplicaSet/controller
immediately recreates it. This is expected behavior for deployments managed by a
controller — deleting the pod alone does not stop the workload. To actually stop
a pod, you must scale down the deployment, delete the deployment, or cordon/drain
the node.

**Implication for security work:** Killing a suspicious pod is not enough — the
controller will respawn it. You need to address the deployment/controller, not
just the pod instance.

### 2. Root-by-Default in Containers

Most container images run as root by default unless a `USER` directive is set in
the Dockerfile or `runAsNonRoot` is enforced via PodSecurityPolicy /
PodSecurity Admission. This means any process inside the container has UID 0
privileges within the container's namespace.

**Implication for security work:** Without explicit pod security constraints
(`runAsNonRoot`, `runAsUser`, admission control), workloads run with elevated
privileges. This is the baseline attack surface — the lab's `03-pod-security`
and `05-admission` modules address this directly.

## Next Steps

- Apply Calico CNI manifests after cluster creation
- Configure egress filtering (`01-egress`)
- Enforce restricted Pod Security Standards (`03-pod-security`)
- Deploy runtime class for sandboxed execution (`04-runtime-class`)
