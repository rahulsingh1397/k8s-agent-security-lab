## What I did
Installed OPA Gatekeeper, then wrote a custom admission policy requiring every Pod to carry a "team" label. Two objects: a ConstraintTemplate (reusable rule type, with Rego logic) and a Constraint (the specific rule: Pods must have label "team").

## What I found
- Pod with no labels: REJECTED at admission — "[pods-must-have-team] missing required label: team". The message is the custom text from the Rego.
- Pod with team=platform: ACCEPTED and created.
- Gatekeeper's audit also flagged existing pods already violating the rule (retroactive visibility, not deletion).

## The security claim
Gatekeeper is programmable admission control — it extends the API server via a validating webhook to enforce custom, org-specific policy that built-in Pod Security Standards can't express (required owner labels, banned registries, no :latest tags, signed-images-only). It runs as data-plane pods doing a control-plane job; the API server calls out to it before admitting. This is where compliance becomes mandatory at the door instead of a wiki rule.

## Operational notes
- The API server blocks on the webhook, so its availability matters: fail-open vs fail-closed is a real design choice.
- Who can register admission webhooks is itself a hardening question — lock it down with RBAC.
- A PodDisruptionBudget on Gatekeeper keeps enough replicas running during node drains so enforcement doesn't go dark.
