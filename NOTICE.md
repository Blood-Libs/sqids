# NOTICE

`sqids` (`Blood-Libs/sqids`) is an independent, clean-room pure Blood implementation
of the Sqids deterministic short unique ID specification.

## Upstream Reference Studied

- **Project:** `sqids/sqids-rust` (crate `sqids` `0.4.2`, 543K+ downloads on crates.io)
  - **Repository:** <https://github.com/sqids/sqids-rust>
  - **Specification:** <https://sqids.org>
  - **Crates.io `sqids 0.4.2` VCS SHA (`.cargo_vcs_info.json`):** `21db153f4ad01ce12d0b9f23beaee42f0eb69b5c`
  - **Original Authors / Copyright:** Copyright (c) 2023-present Sqids maintainers
  - **Original License:** MIT License (`MIT`)

## Semantics Implemented

- **Deterministic alphabet shuffle & validation (`types.blood`, `codec.blood`):**
  exact `sqids 0.4.2` validation order (reject multibyte UTF-8 -> reject length `< 3`
  -> reject duplicate characters) and deterministic swap formula
  `r = (i * j + a[i] + a[j]) % len`.
- **Full 64-bit encoding & decoding (`codec.blood`):** exact offset calculation
  (using full 64-bit `v % alpha_len` on both native and `wasm32` targets, avoiding the
  32-bit `v as usize` truncation present in `sqids 0.4.2` on 32-bit targets), prefix
  selection, reverse-rotation, separator-delimited base-`(L - 1)` encoding/decoding with
  checked `u64` overflow handling, and deterministic `min_length` (`0..=255`) padding.
- **Complete 560-word official default blocklist (`blocklist_tables.blood`, `blocklist.blood`):**
  all 560 words from `sqids 0.4.2` `src/blocklist.json` indexed into compact static
  zero-heap tables preserving exact Sqids matching rules (length 3 exact-only, length
  >= 4 with digits prefix/suffix-only, length >= 4 without digits substring, ASCII
  case-insensitive, alphabet-filtered).

This repository contains no Rust source code copied verbatim from upstream; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under
the MIT License (see `LICENSE`). The official 560-word Sqids default blocklist dataset
is used under the upstream MIT License.
