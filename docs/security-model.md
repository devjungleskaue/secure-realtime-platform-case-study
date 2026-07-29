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
