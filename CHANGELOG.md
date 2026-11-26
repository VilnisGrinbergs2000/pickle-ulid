# Changelog

## 1.0.0 - 2026-11-26

- Initial release.
- `Ulid` with canonical 26-character Crockford base32 text.
- 48-bit timestamp and 80-bit random tail extraction.
- Parsing from text and bytes, with strict alphabet and length validation.
- Construction from a timestamp plus random bytes.
- Byte-order comparison, nil detection, and the minimum and maximum ULIDs.
