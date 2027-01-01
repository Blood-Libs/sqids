# `sqids` — Pure Blood Zero-Alloc Sqids ID Encoder & Decoder

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/sqids/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/sqids/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/sqids@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/sqids/](https://blood-libs.github.io/sqids/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 10.293 ms | 36.674 ms | **Blood 3.56× faster** |
| WASM32 `Oz` gz | 9.0 KiB | 49.6 KiB | -82% |
| Native ELF / RSS | 168.6 KiB / 1892 KiB | 396.4 KiB / 2152 KiB | -57% ELF |
| LLVM Tests | 63/63 passed (0.73s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `sqids` 0.4.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`3852831111394397275`), ABBA interleaving, and `5×` liveness gates. Full harness and all 290 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 285-sqids Benchmark Workload (Deterministic Multi-Profile Sqids Encode + Blocklist + Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 10.293 ms/call | 36.674 ms/call | **Blood 3.56× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1892 KiB | 2152 KiB | -12% |
| **Native ELF binary** (stripped release) | 168.6 KiB | 396.4 KiB | -57% |
| **Release build time** (cold) | 1.3s | 5.3s | 4.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 10.078 ms/call | 81.544 ms/call | **Blood 8.09× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 25.5 KiB / **10.6 KiB** | 145.3 KiB / 63.5 KiB | -83% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 20.0 KiB / **9.0 KiB** | 109.3 KiB / 49.6 KiB | -82% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=63 executed=63 passed=63 failed=0 skipped=0 refused=0` (0.73s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.56× faster natively** (`10.293 ms` vs `36.674 ms`) and **Blood is 8.09× faster in WASM32** (-82% `Oz` gz), with `0 unsafe`, `caps: []`, -57% native ELF, and -12% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
