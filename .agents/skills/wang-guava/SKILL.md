---
name: wang-guava
description: "Use small deterministic Wang string, collection, precondition and token bucket helpers."
---

<!-- wang-library-agent-skill:v1 -->
# wang-guava

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-guava`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `713ae10bf46107ec17ac9fc2d9f27d6142b85d1f` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `guava = { git = "https://github.com/neko233-com/wang-guava", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import guava;`. Do not silently update an existing lock.

## Choose the API

`IsBlank`, `Distinct`, `CheckArg`, `StartStopwatch`, `NewRateLimiterAt`, `TryAcquireAt`

- Use explicit clock token-bucket methods for deterministic game-loop tests; inspect signatures before choosing string case conversions.

## Boundaries

- No hidden shared distributed rate limiter; preconditions may fail rather than return business validation errors.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Guava.test.wang`.
- Example from repo root: `wang test tests/Guava.test.wang --strict -j 1` and `wang test tests/Guava.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
