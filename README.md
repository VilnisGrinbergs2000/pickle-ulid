# pickle-ulid

ULIDs for [PickleScript](https://picklescript.dpdns.org): 128-bit,
lexicographically sortable identifiers written as 26 characters of Crockford
base32. No dependencies beyond the standard library.

- **Package:** `vilnisgrinbergs2000/pickle-ulid`
- **Version:** 1.0.0
- **License:** MIT

## Install

```sh
pickle add vilnisgrinbergs2000/pickle-ulid
```

## Quick start

```pickle
import { newUlid, parse } from pickle_ulid

fn main() {
    if (let some(id) = newUlid()) {
        println(id.toString())     // 01K9Z6...  (26 characters)
        println(id.timestampMs())  // 1795...
    }

    if (let some(id) = parse("01ARZ3NDEKTSV4RRFFQ69G5FAV")) {
        println(id.timestampMs())  // 1469922850259
        println(len(id.bytes()))   // 16
    }
}
```

`newUlid` returns `Ulid?` because it reads the operating system CSPRNG
(`std.crypto.randomBytes`), which can fail. `parse` and `fromBytes` return
`Ulid?` for invalid input.

## Layout

A ULID is 16 bytes:

```text
 0                   6                   16
 +-------------------+-------------------+
 | 48-bit timestamp  |   80 random bits  |
 +-------------------+-------------------+
```

The 48-bit millisecond timestamp is the most significant part, so plain string
order is creation order at millisecond granularity. Two ULIDs created in the
same millisecond sort by their random tails, not by creation order; the
library keeps no monotonic counter.

The 26-character text uses the Crockford base32 alphabet:

```text
0123456789ABCDEFGHJKMNPQRSTVWXYZ
```

`I`, `L`, `O`, and `U` are absent, so the text cannot be confused with digits.
Parsing accepts either case. The first character is always `0` through `7`,
because 26 base32 characters hold 130 bits while a ULID is 128 bits.

## API

### Functions

| Function | Result |
| --- | --- |
| `newUlid() -> Ulid?` | Current timestamp plus 80 CSPRNG bits. |
| `parse(text: string) -> Ulid?` | Parse 26-character text; surrounding whitespace is ignored. |
| `isValid(text: string) -> bool` | Whether `text` parses. |
| `fromBytes(data: List<byte>) -> Ulid?` | Build from exactly 16 bytes in network order. |
| `fromParts(timestampMs: int, randomness: List<byte>) -> Ulid?` | Build from a 48-bit timestamp and exactly 10 random bytes. |
| `minUlid() -> Ulid` | `00000000000000000000000000`. |
| `maxUlid() -> Ulid` | `7ZZZZZZZZZZZZZZZZZZZZZZZZZ`. |

### `Ulid`

| Method | Result |
| --- | --- |
| `toString() -> string` | 26-character uppercase Crockford base32 text. |
| `timestampMs() -> int` | The 48-bit Unix millisecond timestamp. |
| `randomness() -> List<byte>` | A fresh copy of the 10 random bytes. |
| `bytes() -> List<byte>` | A fresh copy of all 16 bytes. |
| `isNil() -> bool` | Whether every byte is zero. |
| `compare(other: Ulid) -> int` | Byte-order comparison (`-1`, `0`, `1`). |
| `equals(other: Ulid) -> bool` | Byte-for-byte equality. |

## Parsing

`parse` accepts the canonical uppercase form, lowercase, and surrounding
whitespace:

```text
01ARZ3NDEKTSV4RRFFQ69G5FAV
01arz3ndektsv4rrffq69g5fav
  01ARZ3NDEKTSV4RRFFQ69G5FAV
```

It rejects a wrong length, characters outside the alphabet (including `I`,
`L`, `O`, and `U`), and a first character above `7`. It does not silently
repair ambiguous characters.

## Ordering

`compare` compares the 16 bytes from most significant to least significant.
For values created in different milliseconds that is chronological order.
Within one millisecond the random tail decides, so sorting is stable but not
creation-ordered.

## Development

Run the example from the repository root:

```sh
pklc run examples/demo.pkl
```

The suite is a standard `test fn` module (`tests/pickle_ulid_test.pkl`) and
runs under the compiler's test driver in a toolchain checkout. It covers the
specification example, known byte vectors, lowercase and whitespace handling,
malformed input, timestamp and randomness extraction, input copying, byte-order
comparison, CSPRNG output shape, and uniqueness across repeated generation.

## License

MIT. See [LICENSE](LICENSE).
