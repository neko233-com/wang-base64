# wang-base64

English | [简体中文](README-CN.md)

- `Encode`, `EncodeUrlSafe`, `EncodeUnpaddedUrlSafe` accept UTF-8 text. Matching `Decode`, `DecodeUrlSafe`, `DecodeUnpaddedUrlSafe` reject invalid decoded UTF-8 rather than substituting or exposing partial text.
- `EncodeBytes`, `EncodeUrlSafeBytes`, `EncodeUnpaddedUrlSafeBytes` accept raw bytes. Matching `DecodeBytes`, `DecodeUrlSafeBytes`, `DecodeUnpaddedUrlSafeBytes` return the exact compiler-owned `BaseEnc.Decoded` (owned `data`, `ok`, `code`, `at`); no duplicate Base64 codec or copy.
- Explicit standard or URL-safe alphabet, padded or unpadded mode; canonical pad bits required, no whitespace or implicit fallback. Decoder output limit 16,777,216 bytes.
- Text result `Decoded.Ok/Code/At/Text`: wire error At is input byte index, `invalid_utf8` At is decoded-byte index (first invalid scalar). Failure Text is empty. `IsValid`, `IsValidUrlSafe`, `IsValidUnpaddedUrlSafe` validate wire shape independently of text UTF-8.

Use exact dependency alias `Base64` in the consumer and `import Base64;`. Distribution package name unchanged. Version 0.2.0 corrects incompatible invalid-input/typed API behavior; historical tags unchanged. Actual compiler 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 strict root/test/smoke source; 7/7 VM tests, smoke actual. CWANG=0, no new native claim.
