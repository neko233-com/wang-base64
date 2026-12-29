---
name: wang-base64
description: "Encode and strictly decode standard or URL-safe Base64 data."
---

<!-- wang-library-agent-skill:v1 -->
# wang-base64

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-base64`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `ea926325ac0e049c2fea4b91b1a5632b7f75b5d2` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `base64 = { git = "https://github.com/neko233-com/wang-base64", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import base64;`. Do not silently update an existing lock.

## Choose the API

`Encode`, `EncodeUrlSafe`, `EncodeUnpaddedUrlSafe`, `Decode`, `DecodeUrlSafe`

- Choose standard versus URL-safe alphabet intentionally and inspect Decoded.Ok before using bytes.

## Boundaries

- Encoding is not encryption or authentication; malformed padding/alphabet must be rejected.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Base64.test.wang`.
- Example from repo root: `wang test tests/Base64.test.wang --strict -j 1` and `wang test tests/Base64.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
