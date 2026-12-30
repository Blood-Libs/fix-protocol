# Changelog

All notable changes to `fix_protocol` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Zero-Allocation Framing, CheckSum & Stream Framer (`frame.blood`, `error.blood`):**
  - `SOH` (`0x01u8`), `PIPE` (`'|'`), `Span`, `FrameMeta`, `FrameScan`, and `FixError` (`@derive(Copy, Eq, Show)` with `.format()`).
  - `compute_checksum`, `compute_checksum_range`, `validate_fix_frame`, `validate_fix_frame_prefix`, and incremental TCP stream framer `next_frame_len` — all proven zero-allocation under `@budget(max_heap_allocs: 0)`.
  - `split_frames`, `wire_to_pretty`, and `pretty_to_wire` utilities.
- **Raw-Data-Aware Parser & Zero-Copy View (`parser.blood`, `message.blood`):**
  - Full support for all 18 standard FIX `(LengthTag, DataTag)` raw binary pairs (`90/91`, `93/89`, `95/96`, `212/213`, `348/349`..`364/365`, `445/446`, `618/619`, `621/622`, `1401/1402`, `1403/1404`), preserving embedded `0x01` SOH bytes verbatim.
  - 56-byte `Copy` zero-copy cursor `FixView` (`parse`, `parse_body`, `next_field`, `find_tag`, `value_bytes`, `as_bytes`, `reset`, `reset_to_body`), plus zero-allocation `find_field_span` and `validate_fix_message` verified under `@budget(max_heap_allocs: 0)`.
  - Owned `FixField` and `FixMessage` with ergonomic typed accessors: `has_tag`, `get_bytes`, `get_bytes_cloned`, `get_str`, `get_i64`, `get_u64`, `get_bool`, `get_char`, `get_decimal_scaled` / `get_decimal`, `get_utc_timestamp`, `get_all`, `get_all_str`, and `field_count`.
  - Owned multi-frame TCP stream parser `parse_fix_stream`.
- **Repeating Groups Parser, Validator & Industry Presets (`groups.blood`):**
  - `GroupSpec`, `GroupEntry`, `ParsedGroup`, `parse_group`, and `parse_group_at` enforcing exact `NumInGroup` counts, mandatory entry delimiter tags, duplicate-tag rejection, and recursive nested repeating groups.
  - Ready-to-use presets: `group_no_md_entries` (`268 -> 269`), `group_no_party_ids` (`453 -> 448` with nested `802 -> 523`), `group_no_legs` (`555 -> 600`), `group_no_allocs` (`78 -> 79` with nested `539 -> 524`), `group_no_md_entry_types` (`267 -> 269`), and `group_no_related_sym` (`146 -> 55`).
- **Standard FIX Dictionary, Exact Financial Decimal & UTCTimestamp (`dict.blood`):**
  - 140+ typed `TAG_*` constants, `tag_name`, `msg_type_name` (50 session and application message types across FIX 4.2 / 4.4 / 5.0 SP2 / FIXT.1.1), and trading code helpers (`side_name`, `ord_type_name`, `ord_status_name`, `time_in_force_name`, `md_entry_type_name`).
  - `FixDecimal { mantissa: i64, scale: u8 }` with zero-allocation `parse_bytes`, lossless `format`/`write_bytes`, exact overflow-checked `add`, `sub`, `mul_qty`, 128-bit exact `mul`, `rescale`, `round_to`, `normalize`, and scale-invariant `Eq`/`Ord`/`Hash`.
  - Strict `UtcTimestamp` supporting second/ms/us/ns precisions, Gregorian leap-year calendar validation, and UTC leap seconds (`60`), with zero-allocation `parse_bytes` and lossless `format`.
- **Canonical Builder, Pretty Display & RFC 8259 JSON Bridge (`builder.blood`):**
  - Fluent and in-place `FixBuilder` (`set_*`, `push_*`, `set_raw_data`, `add_group`, `build`, `build_bytes`, `build_message`) automatically framing `8`, `9`, `35`, and `10`.
  - `to_pretty_str` (pipe-delimited with `\xHH` escaping for binary/control payloads) and RFC 8259 JSON serializers (`to_json`, `to_json_raw`, `to_json_with_names`) over `std.json.Writer`.
- **Verification Suite:** 25 Blood tests including canonical FIX 4.2/4.4/FIXT.1.1 vectors, raw binary SOH payloads, nested repeating groups, exhaustive negative/rejection tests, `@budget(max_heap_allocs: 0)` proofs, and 5 `std.Tape` property/fuzz test suites (verified across 32 seeds with 0 failures and 0 lint findings).
