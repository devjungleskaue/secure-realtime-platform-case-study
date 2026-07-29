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

## Why I kept a modular monolith

The UI, API, and domain workflows are deployed together and usually change together. Moving them behind network calls would create more deployment work without creating a useful ownership boundary.

The WebSocket gateway is separate because long-lived connections, fan-out, and backpressure have different behavior from HTTP requests. That is the one split that paid for itself.

## Why PostgreSQL also checks scope

The API knows whether an action is allowed. PostgreSQL knows which rows the current session may touch. Keeping both checks makes refactors safer because data scope does not depend on every future query remembering the same filter.

## Why the system runs close to users

The target environment values local availability over global scale. Keeping the request path local cuts external dependencies. Optional coordination sends only aggregated state and can fail without stopping the main workflows.

## Why deletion is part of the model

Encryption lowers the impact of a storage leak, but it does not answer how long the data should exist. The system treats collection, access, retention, and deletion as separate decisions. A short session should not quietly become permanent history.
