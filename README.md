# `sqids` — Pure Blood Zero-Alloc Sqids ID Encoder & Decoder

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/sqids@v0.1.0 --name sqids` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room, zero-allocation **Sqids short unique ID library** in pure **Blood `v0.0.26`**
with full bit-for-bit parity against [`sqids/sqids-rust`](https://github.com/sqids/sqids-rust)
(`sqids` `0.4.2`, 543K+ downloads, `MIT`).

## Capabilities & Scope

- **Core Generator & Fluent Builder (`types.blood`):**
  - `DEFAULT_ALPHABET` (`62` URL-safe ASCII alphanumeric characters).
  - `Sqids.default()`, `Sqids.with_min_length(u8)`, `Sqids.from_parts(alphabet, min_length, use_default_blocklist)` — **zero heap allocations** on construction for any valid alphabet (`3..=128` unique 1-byte ASCII bytes).
  - `Sqids.builder()` (`SqidsBuilder`) with `.alphabet(str)`, `.min_length(u8)`, `.blocklist([str])`, `.blocklist_vec(Vec<str>)`, `.empty_blocklist()`, and `.build()`.
  - Typed `SqidsError` (`AlphabetMultibyteCharacters`, `AlphabetLength`, `AlphabetUniqueCharacters`, `BlocklistMaxAttempts`, `BufferTooSmall`) with exact upstream error messages via `.message()`.
- **Complete 560-Word Zero-Heap Default Blocklist (`blocklist_tables.blood`, `blocklist.blood`):**
  - Includes all **560** official words from `sqids 0.4.2` `src/blocklist.json` in compact static tables (`~9.3 KiB` total) — zero runtime JSON parsing and zero heap allocation.
  - Exact Sqids specification matching rules:
    - **Bucket A (7 len-3 words):** exact case-insensitive equality (`id.len() == 3`) via packed 24-bit comparison.
    - **Bucket B (358 digit-containing words, len >= 4):** O(1) 2-char prefix & suffix digram lookup (`starts_with` / `ends_with` only).
    - **Bucket C (195 letter-only words, len >= 4):** maximal `'a'..='z'` run skipping (`< 4` skipped in O(1)) + O(1) 2-letter digram lookup with 4-byte fast rejection (`contains`).
  - Automatic alphabet subset filtering (zero heap allocation even for custom subset alphabets like hex `"0123456789abcdef"`).
  - `default_blocklist() -> Vec<str>` returns all 560 sorted official words.
- **High-Performance Zero-Alloc & Owned Codec (`codec.blood`):**
  - Inline `[u8; 128]` shuffled alphabet + `[u8; 128]` O(1) inverse ASCII lookup table (eliminates `HashSet<char>` allocation and linear `position()` scans on every `decode`).
  - Single-number fast paths avoid alphabet buffer copies in both `encode_into` and `decode_into`.
  - **Zero-allocation hot API (`@budget(max_heap_allocs: 0)`):** `encode_into`, `encode_one_into`, `decode_into`, `decode_one_bytes`, `is_blocked_bytes`.
  - **Ergonomic owned API:** `encode`, `encode_one`, `decode`, `decode_bytes`, `decode_one`, `is_blocked`, `is_canonical`, `is_canonical_bytes`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** construction (`Sqids.default`, `with_min_length`, `from_parts`), `encode_into` (including `DEFAULT_BLOCKLIST` collisions and `min_length` padding), `decode_into`, `decode_one_bytes`, and `is_blocked_bytes` all pass `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **64-bit exact across native and WASM32:** uses full 64-bit `v % alpha_len` for offset calculation on all targets (avoiding the 32-bit `v as usize` truncation in upstream `sqids 0.4.2` on `wasm32`).
- **Verified & fuzz-hardened:** 63 tests across `sqids_tests.blood` and `budget_property_tests.blood` porting 100% of the official `sqids 0.4.2` test suites (`encoding`, `alphabet`, `minlength`, `blocklist`), exhaustive 560-word default blocklist verification, 6 `@budget(max_heap_allocs: 0)` proofs, 6 `std.Tape` property tests, and 3 zero-trap fuzz suites.

## Installation

Add `sqids` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "sqids", git: "https://github.com/Blood-Libs/sqids", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Encode & Decode

```blood
let s: sqids.Sqids = sqids.Sqids.default()

let id: str = s.encode([1u64, 2u64, 3u64])?
assert id == "86Rf07"

let nums: Vec<u64> = s.decode(id)
assert nums.len() == 3u64 && nums[0u64] == 1u64 && nums[1u64] == 2u64 && nums[2u64] == 3u64
```

### Custom Alphabet, Minimum Length & Blocklist

```blood
let s: sqids.Sqids = sqids.Sqids.builder()
    .alphabet("0123456789abcdef")
    .min_length(8u8)
    .blocklist(["dead", "beef"])
    .build()?

let id: str = s.encode([1u64, 2u64, 3u64])?
assert id.len() >= 8u64
assert !s.is_blocked(id)
assert s.decode(id).len() == 3u64
```

### Zero-Allocation Encoding & Decoding

```blood
let s: sqids.Sqids = sqids.Sqids.default()
let id_buf: [u8; 64] = [0u8; 64]
let dec_buf: [u64; 4] = [0u64; 4]

// Automatically avoids "aho1e" from the 560-word default blocklist -> "JExTR" (0 heap allocs!)
let n: u64 = s.encode_one_into(4_572_721u64, mut id_buf)?
assert std.bytes.eq(id_buf[0u64..n], "JExTR")

let count: u64 = s.decode_into(id_buf[0u64..n], mut dec_buf)
assert count == 1u64 && dec_buf[0u64] == 4_572_721u64
```

## Parity & Coverage vs Upstream `sqids 0.4.2`

| Capability | Upstream `sqids 0.4.2` | `sqids` `v0.1.0` |
|---|---|---|
| `DEFAULT_ALPHABET` (`62` chars) & deterministic `shuffle` | Yes | Yes (bit-for-bit) |
| Complete 560-word `DEFAULT_BLOCKLIST` | Yes (`serde_json` runtime parse) | Yes (static zero-heap digram tables) |
| `Sqids.default()`, `Sqids.builder()` (`alphabet`, `min_length`, `blocklist`) | Yes | Yes (`+ from_parts`, `with_min_length`, `empty_blocklist`) |
| Alphabet validation (`Multibyte`, `Length < 3`, `Unique`) | Yes | Yes (identical error priority) |
| `min_length` padding (`0..=255`) | Yes | Yes (bit-for-bit) |
| Exact blocklist matching rules (len 3 / digits / substring / case-insensitive) | Yes | Yes (bit-for-bit, zero-alloc) |
| `BlocklistMaxAttempts` error on exhaustion | Yes | Yes |
| `encode` / `decode` (`u64.MAX`, empty, invalid chars, overflow) | Yes | Yes (bit-for-bit, overflow skip parity) |
| Zero-allocation `encode_into`, `decode_into`, `is_blocked_bytes` | No | Yes (`@budget(max_heap_allocs: 0)`) |
| Convenience `encode_one`, `decode_one`, `is_canonical` | No | Yes |
| Zero external dependencies & freestanding `wasm32` | Uses `serde_json`, `derive_builder`, `thiserror` | `std` only (`caps: []`, `0 unsafe`) |

## Known Limitations

- Custom blocklist words are filtered strictly on single-byte ASCII (`< 0x80`), which covers
  every valid Sqids alphabet (since Sqids forbids multibyte alphabet characters). Rare non-ASCII
  Unicode code points that case-fold to ASCII (such as Kelvin sign `U+212A` `'K'`) are ignored
  when passed in a custom blocklist.
- `decode_into(id, mut out)` writes at most `out.len()` decoded integers; callers decoding
  unbounded tuples should use `decode` / `decode_bytes`.

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
