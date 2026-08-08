## What I did
Controlled a compromised-workload pod's egress with NetworkPolicy, one hole at a time.

## What I found
- Baseline: curl to example.com returned 200 — open exfiltration path.
- Default-deny egress: same curl 000; raw-IP curl (1.1.1.1) also 000 — blocks all outbound.
- DNS broke too: nslookup timed out — a DNS query is itself egress.
- Scoped allowlist (port 53 only): nslookup resolves again, but curl still 000 — DNS and web are separate holes, opened deliberately.

## The security claim
Egress is unrestricted by default; a compromised pod can exfiltrate anywhere. Default-deny plus explicit allowlist closes it. DNS must be allowed explicitly, and DNS is itself an exfil channel, so controlling egress means all outbound, not just web.
