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

Short data lifetime is the product, not a compliance checkbox, and that changes what the default looks like. Records expire through explicit rules rather than accumulating until someone remembers to prune them.

Each screen gets a small projection built for what it does, and nothing more. That sounds obvious and is the rule I broke most often: it is easy to reuse a wide query and let a screen ignore the fields it does not need, which works right up until the field is a photograph of someone's face.

Values that must be recovered are encrypted. Values only ever compared for equality are keyed hashes, so the stored form is useless on its own. Aggregated operational figures live apart from anything identifiable.

## Deployment and recovery

Docker Compose packages the application, database, proxy, and maintenance jobs. Startup validates every required secret before accepting traffic. Migrations are versioned and run through a one-shot job. Health checks restart failed processes, while scheduled database backups follow a written restore procedure.

A container orchestrator would add another failure surface here. I would revisit that choice only if the deployment model or scaling needs change.


## Interface work, described rather than shown

The publication boundary keeps product screenshots out of this repository, so this section describes the interface problem and the reasoning instead. The diagrams below are recreations with generic names, not exports.

The product had a working but generic look, and the brief was to move it to an approved visual direction across every screen. Two findings mattered more than any styling choice.

**The typefaces were different.** The approved reference used one type family and the running application used another. Every other token could match and the result would still read as a different product, because the shape of each letter was wrong. This was the single largest cause of the mismatch, and it was invisible in a color-by-color comparison.

**The reference was drawn at model scale.** Its frames were roughly three quarters the width of a real handset, so every literal size in it was proportionally smaller. Copying values directly would have produced text at around eight pixels on a real phone. The port multiplied dimensional values by a fixed factor and recorded that factor in the stylesheet header, so the next person changing a size knows which space it lives in.

```mermaid
flowchart TB
    R["Approved reference<br/>drawn at model scale"] -->|"typeface match"| A["Application"]
    R -->|"dimensions x scale factor"| A
    A --> C["Automated comparison<br/>reference value vs applied value"]
    C -->|"mismatch fails"| A
```

Rather than judging fidelity by eye, a script compares specific declarations in the reference against what the application applies, accounting for the scale factor. It covers colors, concentric corner radii, the type scale, and letter spacing. Two early failures were the comparison's own fault: it compared `.24` against `0.24` as text rather than as numbers.

That script has one deliberate limit. It only covers pieces the application actually uses. An earlier version of the port copied the entire reference stylesheet "for completeness" and sixteen classes arrived with no consumer at all. Removing them broke the comparison, which was still demanding one of the deleted pieces, and a checker that requires fidelity to dead code forces you to keep dead code.

## What automated visual checks cannot reach

Everything above was measured in a headless browser at a fixed viewport. That catches structure and contrast, and it is worth running. It also stops well short of the things that actually go wrong at a door: a shutter button you have to find by touch in a dark room, or a code that scans fine on a monitor and fights you on a dark textured background under venue lighting.

Those remain open until the system runs on real hardware in the real space. I would rather name that gap than let a green check imply coverage it does not have.