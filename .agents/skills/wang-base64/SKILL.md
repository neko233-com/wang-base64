---
name: wang-base64
description: "Encode and strictly decode standard or URL-safe Base64 data."
---

<!-- wang-library-agent-skill:v1 -->
# wang-base64

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-base64`, manifest version `0.2.0`, entry `src/Base64.wang`.
- Source revision: `ea926325ac0e049c2fea4b91b1a5632b7f75b5d2` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Base64.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Base64 = { git = "https://github.com/neko233-com/wang-base64", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Base64;`. Do not silently update an existing lock.

## Choose the API

- `Encode`, `EncodeUrlSafe`, `EncodeUnpaddedUrlSafe` accept UTF-8 text. Matching `Decode`, `DecodeUrlSafe`, `DecodeUnpaddedUrlSafe` reject invalid decoded UTF-8 rather than substituting or exposing partial text.
- `EncodeBytes`, `EncodeUrlSafeBytes`, `EncodeUnpaddedUrlSafeBytes` accept raw bytes. Matching `DecodeBytes`, `DecodeUrlSafeBytes`, `DecodeUnpaddedUrlSafeBytes` return the exact compiler-owned `BaseEnc.Decoded` (owned `data`, `ok`, `code`, `at`); no duplicate Base64 codec or copy.
- Explicit standard or URL-safe alphabet, padded or unpadded mode; canonical pad bits required, no whitespace or implicit fallback. Decoder output limit 16,777,216 bytes.
- Text result `Decoded.Ok/Code/At/Text`: wire error At is input byte index, `invalid_utf8` At is decoded-byte index (first invalid scalar). Failure Text is empty. `IsValid`, `IsValidUrlSafe`, `IsValidUnpaddedUrlSafe` validate wire shape independently of text UTF-8.

## Boundaries

- Encodings are not cryptography or authentication; preserve all explicit size and decoding errors.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Base64.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Base64.test.wang --strict -j 1` and `CWANG=0 wang test tests/Base64.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual source SHA256 `15de45ee94e55ca0da00043b8a0c82a6dbe04a32a60d560f6fcd57172a3017c4`, exact strict compiler 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 CWANG=0, root/test/smoke strict, primary 7/7; earlier source revision is historical catalog provenance. No new native or cross-platform claim.
