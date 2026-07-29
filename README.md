# Secure real-time platform

I built this system for a controlled environment where teams needed the same live state, the wider internet could fail, and personal data had a short lifetime.

The source stays private. This repository records the architecture, security boundaries, dated checks, and trade-offs I can discuss without exposing the product or its users.

## What I worked on

I handled the Next.js and React application, API routes, PostgreSQL data model, repository layer, authentication flows, WebSocket service, encrypted storage adapter, Docker deployment, and the security review loop.

The application is a modular monolith with one small real-time process beside it. I kept it that way on purpose. Splitting every module into a service would have made deployment and recovery harder without fixing a problem the project had.

| Part | Implementation |
| --- | --- |
| Web | Next.js App Router, React, TypeScript, Tailwind CSS, installable PWA |
| Data | PostgreSQL, Drizzle ORM, versioned migrations, repositories, row-level security |
| Real time | Node.js WebSocket gateway with short-lived signed tickets |
| Security | Encrypted sensitive fields and media, keyed identifiers, hardened cookies, TOTP, CSP, origin checks, rate limits, audit logs |
| Runtime | Docker Compose, TLS reverse proxy, health checks, migration job, scheduled backups |
| Storage | Small provider interface for encrypted local or S3-compatible object storage |

## The shape of the system

```mermaid
flowchart LR
    subgraph Clients["Role-specific clients"]
        U["End-user PWA"]
        O["Operations screens"]
        A["Admin console"]
    end

    P["TLS reverse proxy"]
    W["Next.js web + API"]
    R["WebSocket gateway"]
    D[("PostgreSQL\nlimited app role + RLS")]
    S["Encrypted object storage"]
    B["Backup and migration jobs"]

    U --> P
    O --> P
    A --> P
    P --> W
    P --> R
    W --> D
    W --> S
    W -. "internal event" .-> R
    B --> D
```

The API decides whether an action makes sense. PostgreSQL then applies its own scope rules through a non-owner connection and default-deny row policies. That second check matters: a forgotten filter in one route should not turn into unrestricted database access.

## The parts that took the most thought

### WebSocket access

The real-time server never receives the main application session. An authenticated API route issues a short-lived ticket for a specific set of channels. The gateway verifies the signature, expiry, and scope before subscribing the connection.

### Local operation

The important workflows run near the users. External coordination is optional and outbound-only, so losing the wider internet does not stop the main on-site workflows.

### Sensitive data

Recoverable private fields use authenticated encryption. Values needed only for equality checks use keyed hashes. Uploaded media is encrypted before storage, and keys stay outside the database.

### Session expiry

Encryption was not enough for this project. I also added explicit rules for collection, access, retention, and deletion. Most user data is tied to a short operational session instead of being kept by default.

## Checks I ran

On July 21, 2026, the private codebase passed:

- `npm run lint`
- `npx tsc --noEmit`
- `npm run build`

The project also has smoke scripts, authorization and replay tests, load scenarios, a STRIDE threat model, remediation notes, and restore procedures. Those inputs and results stay with the private repository.

Alongside those, a set of database-backed suites each pin one decision rather than one output: crossing two station passwords must fail in both directions, reading a conversation must not signal anything to the other participant, an internal screen must not receive a face photo it has no use for, and every table in the schema must have row-level security. They exist because a review found each of those, and finding it once was not enough.

## On screenshots

This repository has none, by the rule in the publication boundary. The product handles national identifiers, face photos, and location-adjacent data for real people, and a screenshot is an export of the private project regardless of how careful the framing is. The interface work is described in the architecture notes instead, with recreated diagrams. I would rather walk through the real screens in a call than publish them.

## What is in this repository

- [Architecture](docs/architecture.md)
- [Security model](docs/security-model.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Verification strategy](docs/verification.md)
- [Publication boundary](PUBLICATION_BOUNDARY.md)

There is no install command because there is no public implementation here. I can walk through the generalized design and my decisions in an interview without disclosing the private code or operating data.

## Author

[Kauê Natan Jungles](https://github.com/devjungleskaue), Web and Full-Stack Developer based in Brazil and open to remote international roles.
