# Verification strategy

This repository has no executable copy of the private application. The checks below describe what I ran against the real codebase without publishing its test data, security evidence, or operating thresholds.

## Checks used during development

| Check | What it catches |
| --- | --- |
| ESLint | Unsafe or inconsistent application code |
| TypeScript with no emit | Broken contracts between screens, routes, repositories, and adapters |
| Production build | Framework, bundling, rendering, and environment failures |
| Smoke script | The main authenticated workflow across the API and database |

The lint, TypeScript, and production-build checks passed when I last updated this case on July 27, 2026.

## Turning a review finding into a permanent check

The suite grew from failures, not from a coverage target. Each entry below started as something a review caught, and became a check because catching it once was not enough.

| What a review found | Why it mattered | What the check now asserts |
| --- | --- | --- |
| A new table shipped without row-level security, three separate times | Each one held credentials or sensitive text. None were reachable that day, which is what made the omission invisible | Every table in the schema has row-level security enabled; the check fails on any new table that does not |
| A shared operator password for two different stations, with the role taken from the request body | Whoever held one station's password could open the other, and one of them exposes door-desk data | Crossing the passwords returns unauthorized in both directions, and the application role cannot read the password hashes |
| Read receipts implied by an unread counter | A "seen" signal nobody asked for changes how people behave in a product that sells anonymity | Reading marks only the reader's side, and the other participant observes no change |
| A face photo traveling to a screen that did not need it | Hiding it in the component was not enough; the URL still reached that browser through the network tab and cache | The field is absent from the query result, and its path appears nowhere in the serialized response |
| Two money-path tests that passed by day and failed after midnight | A window built from "now plus one hour" silently became an overnight window during the exact hours the product runs | Windows are anchored, and the overnight case exercises both branches of the rule |

The last one is the reason I distrust a green suite that has never run at an unusual hour. The rule was correct; the test was lying, and it lied only during operating hours.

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

Two habits came out of this loop. First, a check that encodes a *decision* is worth more than one that encodes an output: "reading does not notify the other side" survives a refactor that renames every function involved. Second, when the same mistake happens three times, the fix is not more discipline. It is a check that walks the whole schema, because the fourth time is already scheduled.

## Claims I am not making

This was not a formal certification or an independent penetration test. I do not publish performance numbers because the public repository cannot reproduce the private environment, and I do not claim that the documentation can recreate the product.
