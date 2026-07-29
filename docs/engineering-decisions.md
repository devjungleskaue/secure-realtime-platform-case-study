# Engineering decisions

These are the choices I would expect to discuss in a technical interview. They came from the deployment constraints of this project, not from a generic reference architecture.

| Choice | Reason | Cost I accepted |
| --- | --- | --- |
| Keep the core runtime local | Main workflows must survive loss of external connectivity | Backups and recovery need clear on-site procedures |
| Use a modular monolith plus one WebSocket process | Business logic changes together, while connection lifecycle has different needs | Two processes share a small internal event contract |
| Check access in the API and PostgreSQL | A missed filter should not expose every row | Row policies add migration and test work |
| Connect through a non-owner database role | Least privilege is enforced at the connection boundary | Maintenance jobs need a separate privileged path |
| Issue short-lived WebSocket tickets | The gateway does not need the main session | Every connection starts with a small ticket request |
| Encrypt before storage | A database or object-store leak should not reveal useful plaintext | Key rotation becomes an operations job |
| Hide storage behind a small adapter | Local storage and an object store can use the same domain code | The adapter must stay narrow |
| Validate configuration at startup | A broken deployment fails before serving partial behavior | Provisioning is strict |
| Version database changes | Upgrades are reviewable and repeatable | Developers must keep migration discipline |
| Ask for TOTP again before destructive controls | A stolen admin cookie is not enough | The operator takes one extra step |
| Use Docker Compose | It fits a small, controlled runtime | Horizontal scaling is manual |
| Make a network-wide safety signal opt-in per site, off by default | An isolated site is the safe state; participating is a decision someone takes, not a default inherited from the environment | The feature ships complete and unused until an operator turns it on |
| Let a network signal advise the door, never block it | A false positive at the entrance carries reputational harm, and the person with context is standing there | Operators need training on what the advisory means |
| Keep a read side-channel out of the messaging feature | Read receipts were never requested, and in an anonymity-first product they leak behavior | The counter is one-directional, which is unusual enough to need a comment |
| Return one generic error for absent, expired, and consumed invite codes | Distinguishing them lets someone probe for valid codes | Support cannot tell the three apart from the response either |
| Log authentication failures with the reason separated, while the response stays generic | Whoever investigates later needs to tell a disabled account from a wrong password; the caller does not | The audit trail carries the attempted login name, which is a deliberate exception |

## Why I kept a modular monolith

The UI, API, and domain workflows are deployed together and usually change together. Moving them behind network calls would create more deployment work without creating a useful ownership boundary.

The WebSocket gateway is separate because long-lived connections, fan-out, and backpressure have different behavior from HTTP requests. That is the one split that paid for itself.

## Why PostgreSQL also checks scope

The API knows whether an action is allowed. PostgreSQL knows which rows the current session may touch. Keeping both checks makes refactors safer because data scope does not depend on every future query remembering the same filter.

## Why the system runs close to users

The target environment values local availability over global scale. Keeping the request path local cuts external dependencies. Optional coordination sends only aggregated state and can fail without stopping the main workflows.

## Why deletion is part of the model

Encryption lowers the impact of a storage leak, but it does not answer how long the data should exist. The system treats collection, access, retention, and deletion as separate decisions. A short session should not quietly become permanent history.


## What I decided not to build

Turning things down shaped the system as much as building them.

A cross-site reputation signal was designed, reviewed, and written, and it ships **disabled**. The written opinion recommends waiting until more than one site is live, because the benefit only exists at that point while the privacy cost exists immediately. The identifier is a keyed hash whose secret never leaves the edge; if that secret leaks, the identifier becomes brute-forceable back to a national ID. That single fact is why the feature is opt-in per site rather than a configuration default.

Automated face matching for re-entry was requested and declined for now. It is biometric data under the applicable regulation, and it deserves its own written assessment before it becomes code, the same way the cross-site signal did. The current flow keeps a human comparing a photo, which is slower and accountable.

A per-area occupancy heatmap was replaced by coarse bands. A precise map of where people are, in a venue that sells anonymity, works against the product even when every individual record stays private.

Distributed rate limiting was left out because the deployment is one instance per site. Adding shared state for a problem the topology does not have would buy a dependency and no safety.

## What I would do differently

I would write the schema-wide row-security check on the first day rather than after the third omission. The three misses had the same shape: a new table, a busy session, and no path that reached it yet. Nothing in the code review process was going to catch that, because the problem was absence, not content.

I would also treat writing operator documentation as a testing activity. Describing a flow in plain language for the person who will run it exposed a missing input field that type checking and the test suite had both accepted, because every layer behind it was complete.