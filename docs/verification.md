# Verification strategy

This repository has no executable copy of the private application. The checks below describe what I ran against the real codebase without publishing its test data, security evidence, or operating thresholds.

## Checks used during development

| Check | What it catches |
| --- | --- |
| ESLint | Unsafe or inconsistent application code |
| TypeScript with no emit | Broken contracts between screens, routes, repositories, and adapters |
| Production build | Framework, bundling, rendering, and environment failures |
| Smoke script | The main authenticated workflow across the API and database |

The lint, TypeScript, and production-build checks passed when I prepared this case on July 21, 2026.

## Security checks

The private test set covers rejected authentication, wrong-role access, cross-scope record access, replay-sensitive tokens, TOTP-protected actions, WebSocket ticket expiry, origin checks, rate limits, malformed encrypted values, and invalid startup configuration.

I also reviewed the limited database role and row policies directly. A passing API test is not enough if the application connection can still bypass the intended scope.

## Operations checks

I tested migrations on clean and existing databases, service health checks, process restart behavior, backup creation, the documented restore path, degraded operation without optional external coordination, and concurrent HTTP/WebSocket scenarios.

## Review loop

```mermaid
flowchart LR
    M["Write the threat or failure case"] --> T["Create a check"]
    T --> F["Record the result"]
    F --> R["Fix code or configuration"]
    R --> V["Run the focused check again"]
    V --> G["Run the release gates"]
```

The useful artifact is the link between a risk, the change that addresses it, and a check another developer can run later. A one-time audit PDF would go stale too quickly.

## Claims I am not making

This was not a formal certification or an independent penetration test. I do not publish performance numbers because the public repository cannot reproduce the private environment, and I do not claim that the documentation can recreate the product.
