# Security model

Most mistakes in this kind of application happen at boundaries: the wrong session reaches a route, a query forgets a scope, or a real-time connection keeps more authority than it needs. I designed the controls around those failure cases.

This is a defensive summary. It does not include private findings, exploit steps, token formats, or infrastructure identifiers.

## What needs protection

- Sessions and authentication material.
- Sensitive user fields and uploaded media.
- Role assignments and administrative settings.
- Real-time channel membership.
- Audit records and operational configuration.
- Encryption, signing, and infrastructure credentials.

## Control map

| Failure case | Application control | Backstop |
| --- | --- | --- |
| Forged session | Signed sessions, hardened cookies, credential hashing | Short expiry and explicit session shutdown |
| Cross-scope query | Route guards and scoped repositories | Default-deny row-level policies |
| Forged mutation | Origin validation and same-site cookies | Narrow mutation routes and audit records |
| Script injection | Content Security Policy and safe rendering patterns | Restricted asset sources and security headers |
| Storage leak | Small response projections and data minimization | Field and media encryption, keyed identifiers |
| WebSocket abuse | Expiring tickets scoped to allowed channels | Connection, channel, and payload limits |
| Stolen admin session | Separate roles and explicit permission checks | TOTP step-up for high-impact actions |
| Misconfiguration | Central configuration schema | Startup refuses incomplete configuration |

## Authorization is checked twice

The application has separate session types for end users, operational stations, and staff accounts. A cookie accepted by one interface is not automatically accepted by another.

The application database connection is not an owner. Row-level policies default to denial and receive only the session context needed for the current transaction. API checks still matter because they understand the action; the database is there to limit the damage when application code is wrong.

## Stored data

Recoverable fields use authenticated encryption. Identifiers used only for equality lookup use keyed hashing. Passwords use a slow derivation function with per-value salts. Uploaded media is encrypted before reaching the configured storage provider.

Keys live outside PostgreSQL. The process validates their format at startup rather than discovering a bad key during the first user request.

## High-impact admin actions

High-impact actions need a fresh TOTP code even when the administrator already has a valid session. Applying one records who did it, what changed, why it changed, and when.

## How I reviewed it

The private repository contains a STRIDE threat model, an attack-surface inventory, authorization tests, dependency and container reviews, load scenarios, and remediation notes. Findings were tied to a code or configuration change, then checked again.

I do not claim formal certification, a third-party penetration test, or zero vulnerabilities. The point of the review was to find concrete failure paths and leave a repeatable check behind after each fix.


## Data minimization between internal screens

Encryption protects data at rest. It does nothing about an internal screen receiving a field it has no use for, and that turned out to be the more common failure in practice.

One operational screen was receiving the URL of a person's face photo. The photo exists so the door desk can recognize someone returning, and so security can respond to an alert. The screen in question hands items over a counter by calling out a nickname, and it stays powered on all night facing a room.

Removing the image from the component would not have fixed it. The URL still traveled in the response, so it remained in that browser's network tab, cache, and any screenshot of the developer tools. The field had to stop being selected at the query, not filtered at the route.

```mermaid
flowchart LR
    Q["Query selects only<br/>what this screen uses"] --> R["Route returns<br/>the same shape"]
    R --> S["Screen renders it"]
    X["Field the screen<br/>does not need"] -.->|never selected| Q
```

The rule I settled on: not selecting a field is stronger than selecting and discarding it, because the shortest path back to a leak is someone spreading the whole object in a later refactor.

## Making the safe state the default

Three tables reached the schema without row-level security across the project's life. None were reachable at the time, which is exactly why nobody noticed. The correction was not a reminder; it was a check that enumerates every table in the schema and fails on any that lacks it.

The same principle applies above the database. A site does not join the cross-site safety signal because a secret exists in the environment; it joins because an operator enabled it for that site. A new site starts closed, outside the signal, with no per-station password separation claimed until someone actually separates them. Where the system cannot make the safe state automatic, it states the unsafe truth plainly rather than showing a reassuring default.

That last point came from a real correction. The setup routine used to seed both station passwords with the same value so a new site could open the same night. The panel then displayed "changed today" for both, which read as "these are configured separately" when they were identical. A security indicator that misleads is worse than no indicator, so the routine now writes nothing and the panel reports "never changed" until it is true.