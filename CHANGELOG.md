# Changelog

All notable changes to `sqids` (`Blood-Libs/sqids`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Builder (`types.blood`):** `DEFAULT_ALPHABET`, `SqidsError`
  (`AlphabetMultibyteCharacters`, `AlphabetLength`, `AlphabetUniqueCharacters`,
  `BlocklistMaxAttempts`, `BufferTooSmall`, `.message()`), `BlocklistMode`,
  `Sqids` (inline `[u8; 128]` alphabet + `[u8; 128]` O(1) inverse LUT),
  `Sqids.default()`, `Sqids.with_min_length()`, `Sqids.from_parts()`, and
  `SqidsBuilder` (`alphabet`, `min_length`, `blocklist`, `blocklist_vec`,
  `empty_blocklist`, `build`).
- **Zero-Heap Complete 560-Word Default Blocklist (`blocklist_tables.blood`, `blocklist.blood`):**
  static compact digram-indexed tables (`BL_B_WORDS`, `BL_B_PRE_OFF`, `BL_B_SUF_OFF`,
  `BL_B_SUF_PTR`, `BL_C_WORDS`, `BL_C_OFF`) covering all 560 official `sqids 0.4.2`
  words with zero runtime JSON parsing, zero heap allocations, automatic subset-alphabet
  filtering, custom blocklist filtering, `is_blocked_bytes`/`is_blocked`, and
  `default_blocklist()`.
- **Zero-Allocation & Owned Codec (`codec.blood`):** deterministic `shuffle`,
  full 64-bit `v % alpha_len` offset calculation, single-number zero-copy fast paths,
  `encode_into`, `encode_one_into`, `encode`, `encode_one`, `decode_into`,
  `decode_bytes`, `decode`, `decode_one_bytes`, `decode_one`, `is_canonical_bytes`,
  and `is_canonical`.
- **Verification Suite (`sqids_tests.blood`, `budget_property_tests.blood`):** 63 tests
  porting 100% of `sqids 0.4.2`'s `encoding`, `alphabet`, `minlength`, and `blocklist`
  test suites, exhaustive 560-word default blocklist verification, 6
  `@budget(max_heap_allocs: 0)` proofs, 6 `std.Tape` property tests, and 3 zero-trap
  fuzz suites.
