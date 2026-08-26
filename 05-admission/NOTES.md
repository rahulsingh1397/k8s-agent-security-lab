## What I did

Installed Gatekeeper on the kind cluster and applied a `ConstraintTemplate` plus
a `Constraint` that requires every Pod in the `admission-demo` namespace to carry
an `owner` label. Then tested with and without the label.

## What I found

- Without the constraint, an unlabeled pod is accepted by the API server and
  runs normally.
- With the constraint active, the same pod is REJECTED at admission with
  `admission webhook "validation.gatekeeper.sh" denied the request: Pod missing
  required labels: {"owner"}`.
- A pod with `metadata.labels.owner` set is accepted.

## The security claim

Gatekeeper (OPA-based admission) extends Kubernetes validation with custom
policies. It catches non-compliant objects before they are persisted, giving
a second line of defense after Pod Security Standards. Custom policies can
enforce labeling, resource limits, image registries, and other organizational
controls. The key is that the violation is blocked at admission — the pod never
reaches the node.
