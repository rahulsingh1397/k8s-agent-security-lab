## What I did
Defined a RuntimeClass (name: gvisor, handler: runsc) and deployed a pod requesting it via runtimeClassName, to demonstrate per-pod runtime isolation.

## What I found
- The RuntimeClass resolved: the pod was scheduled to a node (name "gvisor" mapped to handler "runsc").
- The pod then failed at sandbox creation: "no runtime for runsc is configured". It never started, got no IP, and retried continuously.
- Expected on kind: gVisor (runsc) is not installed on the nodes.

## The security claim
RuntimeClass selects stronger per-pod isolation — runc (shared host kernel) vs gVisor/runsc (user-space kernel intercepting syscalls) vs Kata (micro-VM). But selection is only half the control: the runtime must be installed and registered on the node. The failure landed at the correct stage — class resolved, runtime absent — proving both the mechanism and its node-level dependency. For untrusted or agent workloads, gVisor/Kata via RuntimeClass contains a kernel-level escape without changing the app.

## Note
Demonstrates the mechanism and failure mode, not a running sandbox. Installing gVisor on the nodes and registering runsc with containerd would let the same pod run sandboxed.
