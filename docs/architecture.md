# Architecture

The private application runs in a small, controlled environment. It needs predictable recovery more than automatic global scaling, so the deployment stays deliberately boring: a web application, a WebSocket process, PostgreSQL, encrypted storage, a reverse proxy, and maintenance jobs.

Names, routes, schemas, addresses, and provider details are left out of this document.

## Runtime boundary

```mermaid
flowchart TB
    subgraph Device["User device"]
        UI["Installable web client"]
    end

    subgraph Site["Controlled runtime"]
        TLS["TLS termination and routing"]
        APP["Web application and API"]
        WS["Real-time gateway"]
        JOB["Migration, backup, and lifecycle jobs"]
        DB[("PostgreSQL")]
        OBJ["Encrypted object storage"]
    end

    EXT["Optional external coordination"]

    UI -->|"HTTPS"| TLS
    UI -->|"WSS + signed ticket"| TLS
    TLS --> APP
    TLS --> WS
    APP -->|"limited role"| DB
    APP --> OBJ
    APP -->|"internal event"| WS
    JOB --> DB
    Site -. "outbound-only" .-> EXT
```

Only the reverse proxy is reachable from user devices. The database, storage, application process, and maintenance jobs remain on internal networks. External coordination is not part of the local request path.

## Application code

```mermaid
flowchart LR
    V["Pages and route handlers"] --> S["Shared use cases"]
    S --> R["Repositories"]
    R --> D[("PostgreSQL")]
    S --> I["Auth, crypto, storage, real-time adapters"]
```

Route handlers validate input, resolve the correct session type, and check the requested action. Repositories own database access. A service exists only when a workflow is shared or needs a transaction across repositories.

I avoided a service layer for one-off reads and writes. In those cases, route-to-repository is easier to follow and test.

## A normal request

1. The reverse proxy terminates TLS and routes the request.
2. A request-wide policy adds security headers, checks mutation origins, and applies global throttling.
3. The route validates the body and loads the correct authentication context.
4. Authorization checks the action and resource scope.
5. The database call uses a limited application role.
6. Row-level policies apply an independent record-scope check.
7. Security-sensitive operations append an audit record.
8. If another screen needs an update, the API emits a small internal event to the WebSocket process.

## Real-time connection

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant G as WebSocket gateway

    C->>A: Ask for real-time access
    A->>A: Authenticate and resolve allowed channels
    A-->>C: Short-lived signed ticket
    C->>G: Connect with ticket
    G->>G: Verify signature, expiry, and channel scope
    G-->>C: Subscribe to the allowed channels
```

This keeps the gateway stateless and stops it from becoming another place that understands every application session type.

## Data lifecycle

The system collects data for an active workflow, returns small projections to each screen, and expires records through explicit lifecycle rules. Recoverable private values are encrypted. Lookup-only identifiers are keyed hashes. Aggregated operations data is kept separate from identifiable records.

## Deployment and recovery

Docker Compose packages the application, database, proxy, and maintenance jobs. Startup validates every required secret before accepting traffic. Migrations are versioned and run through a one-shot job. Health checks restart failed processes, while scheduled database backups follow a written restore procedure.

A container orchestrator would add another failure surface here. I would revisit that choice only if the deployment model or scaling needs change.
