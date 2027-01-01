# `fix_protocol`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/fix-protocol/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/fix-protocol/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/fix-protocol@v0.1.0 --name fix_protocol`
> **Docs & Benchmarks:** [blood-libs.github.io/fix-protocol/](https://blood-libs.github.io/fix-protocol/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.082 ms | 0.149 ms | **Blood 1.82× faster** |
| WASM32 `Oz` gz | 3.0 KiB | 12.2 KiB | -75% |
| Native ELF / RSS | 148.2 KiB / 1596 KiB | 312.1 KiB / 1952 KiB | -53% ELF |
| LLVM Tests | 25/25 passed (0.89s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` **FIX TagValue Wire Protocol** library implementing **FIX 4.2**, **FIX 4.4**, **FIX 5.0 SP2**, and **FIXT.1.1** framing, parsing, repeating groups, exact financial decimals, UTC timestamps, standard FIX dictionary, canonical builder, and RFC 8259 JSON export.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 external dependencies** (Blood `std` only).
- **Freestanding `wasm32-unknown-unknown`, BIR VM, and native LLVM compatible** — 100% pure memory transformations over `[u8]` / `str` with zero OS, clock, or network I/O.
- **Zero-allocation hot paths** — verified under **`@budget(max_heap_allocs: 0)`** for `compute_checksum`, `validate_fix_frame`, `validate_fix_frame_prefix`, `next_frame_len`, `find_field_span`, `validate_fix_message`, `FixView` iteration, `FixDecimal.parse_bytes`, and `UtcTimestamp.parse_bytes`.
- **Binary-safe Raw Data handling** — length-prefixed binary fields (`90/91`, `93/89`, `95/96`, `212/213`, `354/355`, etc.) containing embedded `0x01` SOH bytes are consumed by exact declared byte length and never break framing or field lookups.
- **Exact Financial Arithmetic (`FixDecimal`)** — 64-bit scaled decimal (`mantissa: i64, scale: u8`) with exact overflow-checked `add`, `sub`, `mul_qty`, and 128-bit intermediate `mul`, eliminating IEEE-754 floating-point drift.

## Installation

```sh
blood pkg add github:Blood-Libs/fix-protocol@v0.1.0
```

## Quick Examples

### 1. Build, Validate (0-Alloc), and Parse a FIX 4.4 `NewOrderSingle` (`35=D`)

```blood
let wire: Vec<u8> = fix_protocol.FixBuilder.new("FIX.4.4", "D")
    .set_str(fix_protocol.TAG_SENDER_COMP_ID, "ALGO1")
    .set_str(fix_protocol.TAG_TARGET_COMP_ID, "NASDAQ")
    .set_u64(fix_protocol.TAG_MSG_SEQ_NUM, 101u64)
    .set_str(fix_protocol.TAG_SENDING_TIME, "20261230-14:30:05.123456")
    .set_str(fix_protocol.TAG_CL_ORD_ID, "CL-0001")
    .set_str(fix_protocol.TAG_SYMBOL, "AAPL")
    .set_char(fix_protocol.TAG_SIDE, 49u8) // '1' = Buy
    .set_decimal(fix_protocol.TAG_ORDER_QTY, fix_protocol.FixDecimal.parse("250")?)
    .set_char(fix_protocol.TAG_ORD_TYPE, 50u8) // '2' = Limit
    .set_decimal(fix_protocol.TAG_PRICE, fix_protocol.FixDecimal.parse("189.4550")?)
    .build()?

// Zero-allocation frame validation (enforces 8 -> 9 -> 35 order, BodyLength, and 10=CheckSum)
let meta: fix_protocol.FrameMeta = fix_protocol.validate_fix_frame(wire.view_of())?
assert meta.total_len == wire.len()

// Zero-copy field lookup without allocating a FixMessage
let sym_span: fix_protocol.FieldSpan = fix_protocol.find_field_span(wire.view_of(), fix_protocol.TAG_SYMBOL)? ?? fix_protocol.FieldSpan { tag: 0u32, value_start: 0u64, value_end: 0u64 }
assert std.bytes.eq(sym_span.value_slice(wire.view_of()), "AAPL")

// Full owned parse with exact financial decimal math
let msg: fix_protocol.FixMessage = fix_protocol.parse_fix(wire.view_of())?
let price: fix_protocol.FixDecimal = msg.get_decimal_scaled(fix_protocol.TAG_PRICE)? ?? fix_protocol.FixDecimal.zero()
let qty: fix_protocol.FixDecimal = msg.get_decimal_scaled(fix_protocol.TAG_ORDER_QTY)? ?? fix_protocol.FixDecimal.zero()
assert price.mul(qty)? == fix_protocol.FixDecimal.parse("47363.75")?
```

### 2. Repeating Groups (`NoMDEntries 268`, Nested `NoPartyIDs 453 -> 802`)

```blood
let bid: fix_protocol.GroupEntry = fix_protocol.GroupEntry.new()
    .set_char(fix_protocol.TAG_MD_ENTRY_TYPE, 48u8) // '0' = Bid
    .set_decimal(fix_protocol.TAG_MD_ENTRY_PX, fix_protocol.FixDecimal.parse("189.4000")?)
    .set_decimal(fix_protocol.TAG_MD_ENTRY_SIZE, fix_protocol.FixDecimal.parse("500")?)
let offer: fix_protocol.GroupEntry = fix_protocol.GroupEntry.new()
    .set_char(fix_protocol.TAG_MD_ENTRY_TYPE, 49u8) // '1' = Offer
    .set_decimal(fix_protocol.TAG_MD_ENTRY_PX, fix_protocol.FixDecimal.parse("189.4200")?)
    .set_decimal(fix_protocol.TAG_MD_ENTRY_SIZE, fix_protocol.FixDecimal.parse("300")?)

let wire: Vec<u8> = fix_protocol.FixBuilder.new("FIX.4.4", "W")
    .set_str(fix_protocol.TAG_SYMBOL, "AAPL")
    .add_group(fix_protocol.group_no_md_entries(), [bid, offer])
    .build()?

let msg: fix_protocol.FixMessage = fix_protocol.parse_fix(wire.view_of())?
let book: Vec<fix_protocol.GroupEntry> = fix_protocol.parse_group(msg, fix_protocol.group_no_md_entries())?
assert book.len() == 2u64
assert book[0u64].get_decimal_scaled(fix_protocol.TAG_MD_ENTRY_PX)? == .Some(fix_protocol.FixDecimal.parse("189.40")?)
```

### 3. Binary `RawData` (`95/96`) with Embedded SOH (`0x01`) + Stream Framing + JSON Export

```blood
let raw_with_soh: [u8; 7] = [0u8, 1u8, 57u8, 57u8, 61u8, 1u8, 255u8]
let msg: fix_protocol.FixMessage = fix_protocol.FixBuilder.new("FIX.4.4", "A")
    .set_str(fix_protocol.TAG_SENDER_COMP_ID, "CLI")
    .set_raw_data(fix_protocol.TAG_RAW_DATA_LENGTH, fix_protocol.TAG_RAW_DATA, raw_with_soh)
    .set_str(fix_protocol.TAG_TEXT, "OK")
    .build_message()?

assert msg.get_str(fix_protocol.TAG_TEXT)? == .Some("OK")
let pretty: str = fix_protocol.to_pretty_str(msg)
let json_enriched: str = fix_protocol.to_json(msg) // RFC 8259 JSON with FIX dictionary names + hex binary fallback
```

## API Surface

| Module | Key Types & Functions |
|---|---|
| `error.blood` | `SOH` (`0x01`), `PIPE` (`'|'`), `FixError` (`@derive(Copy, Eq, Show)` + `.format()`) |
| `frame.blood` | `TRAILER_LEN`, `Span`, `FrameMeta`, `FrameScan`, `compute_checksum` *(0-alloc)*, `compute_checksum_range` *(0-alloc)*, `validate_fix_frame` *(0-alloc)*, `validate_fix_frame_prefix` *(0-alloc)*, `next_frame_len` *(0-alloc)*, `split_frames`, `wire_to_pretty`, `pretty_to_wire` |
| `parser.blood` | `FieldSpan`, `FixView` (56B `Copy` zero-copy cursor: `.parse`, `.parse_body`, `.next_field`, `.find_tag`, `.value_bytes`, `.as_bytes`, `.reset`, `.reset_to_body`), `find_field_span` *(0-alloc)*, `validate_fix_message` *(0-alloc)*, `parse_fix`, `parse_fix_str`, `parse_fix_stream` |
| `message.blood` | `FixField`, `FixMessage` (`.has_tag`, `.get_bytes`, `.get_bytes_cloned`, `.get_str`, `.get_i64`, `.get_u64`, `.get_bool`, `.get_char`, `.get_decimal_scaled`, `.get_decimal`, `.get_utc_timestamp`, `.get_all`, `.get_all_str`, `.field_count`) |
| `groups.blood` | `GroupSpec`, `GroupEntry`, `ParsedGroup`, `parse_group`, `parse_group_at`, presets: `group_no_md_entries` (`268->269`), `group_no_party_ids` (`453->448` + nested `802->523`), `group_no_legs` (`555->600`), `group_no_allocs` (`78->79` + nested `539->524`), `group_no_party_sub_ids`, `group_no_nested_party_ids`, `group_no_md_entry_types`, `group_no_related_sym` |
| `dict.blood` | 140+ `TAG_*` constants, `tag_name`, `msg_type_name`, `side_name`, `ord_type_name`, `ord_status_name`, `time_in_force_name`, `md_entry_type_name`, `raw_data_tag_for_length`, `is_raw_data_length_tag`, `is_raw_data_tag`, `FixDecimal` (`.parse_bytes` *(0-alloc)*, `.parse`, `.format`, `.add`, `.sub`, `.mul_qty`, `.mul`, `.rescale`, `.round_to`, `.normalize`, `Eq`/`Ord`/`Hash`), `UtcTimestamp` (`.parse_bytes` *(0-alloc)*, `.parse`, `.new`, `.format`, `is_valid_utc_timestamp`, `is_leap_year`, `days_in_month`) |
| `builder.blood` | `FixBuilder` (`.new`, fluent `.set_*`, in-place `.push_*`, `.set_raw_data`, `.add_group`, `.build`, `.build_bytes`, `.build_message`), `to_pretty_str`, `to_json`, `to_json_raw`, `to_json_with_names` |

## Specification Coverage

| Area | Coverage | Verification |
|---|---|---|
| **FIX TagValue Framing (4.2 / 4.4 / 5.0 SP2 / FIXT.1.1)** | **100%** — strict `8 -> 9 -> 35` ordering, exact `BodyLength`, 3-digit zero-padded `10=NNN\x01` modulo-256 `CheckSum`, multi-frame TCP streaming (`next_frame_len`, `split_frames`, `parse_fix_stream`) | Hand-verified FIX 4.2 checksum vectors (`10=161`, canonical PHLX `10=128`), negative rejection tests, `@budget(max_heap_allocs: 0)` proofs, arbitrary-cut streaming property test |
| **Raw Data Binary Length Pairs** | **100%** — all 18 standard FIX `(LengthTag, DataTag)` pairs (`90/91`, `93/89`, `95/96`, `212/213`, `354/355`, `Encoded*`, `Encrypted*`), embedded `0x01` SOH & zero-length payloads | Embedded spoof-tag & non-UTF-8 raw payload tests, `@budget(max_heap_allocs: 0)` `find_field_span`, `std.Tape` arbitrary raw-byte roundtrip |
| **Repeating Groups (Flat & Nested)** | **100%** — exact `NumInGroup` validation, mandatory entry delimiter tag, duplicate-tag rejection, arbitrary recursive nesting, 8 industry presets | MarketData Snapshot/Incremental (`W`/`X`), MarketDataRequest (`V`), nested `NoPartyIDs -> NoPartySubIDs`, `NoLegs`, nested `NoAllocs -> NoNestedPartyIDs`, rejection suite, `std.Tape` nested roundtrip |
| **Exact Financial Decimal (`FixDecimal`)** | **100%** — exact `i64` mantissa × `10^(-scale)` (`0..=18`), lossless format/parse, overflow-safe `add`/`sub`/`mul_qty`/128-bit `mul`, scale-invariant `Eq`/`Ord`/`Hash`, `i64::MIN` boundary, scientific notation rejection | Exact `0.1 + 0.2 == 0.3`, 128-bit product reduction, `i64::MIN` boundary, `@budget(max_heap_allocs: 0)` parse, `std.Tape` algebraic property tests |
| **FIX `UTCTimestamp`** | **100%** — `YYYYMMDD-HH:MM:SS` plus `.sss`, `.ssssss`, `.sssssssss`, Gregorian leap years, leap second `60` | All 4 precisions, 1900/2000/2023/2024 leap boundaries, `@budget(max_heap_allocs: 0)` parse, `std.Tape` roundtrip |
| **JSON Bridge & Pretty Display** | **100%** — compact RFC 8259 JSON via `std.json.Writer` with optional FIX dictionary enrichment & lossless hex fallback for non-UTF-8 binary fields | Parsed back via `std.json.Value.parse` in unit and `std.Tape` property tests |

## Scope & Known Limitations

- **TagValue wire encoding focus:** Covers FIX TagValue encoding (`FIX.4.2`, `FIX.4.4`, `FIX.5.0SP2`, `FIXT.1.1`). Binary encodings such as FIX SBE (Simple Binary Encoding) and FAST compression are separate standards outside the scope of `v0.1.0`.
- **Stateless protocol core:** Deliberately excludes TCP sockets, session state machines (heartbeat timers, sequence-number persistence, resend queues), and TLS transport so the package remains 100% pure (`caps: []`) and `wasm32-unknown-unknown` compatible.
- **Custom vendor raw-data pairs:** Built-in length/data pairing recognizes all 18 standard FIX pairs; custom vendor length tags (5000+) would require a custom registry parameter in a future release.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ironfix-tagvalue` 0.6.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`15833184430564066695`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 89-fix-protocol Benchmark Workload (FIX 4.4 TagValue Stream Framing, CheckSum Validation & Zero-Copy Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.082 ms/call | 0.149 ms/call | **Blood 1.82× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1596 KiB | 1952 KiB | -18% |
| **Native ELF binary** (stripped release) | 148.2 KiB | 312.1 KiB | -53% |
| **Release build time** (cold) | 1.2s | 11.0s | 9.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.132 ms/call | 0.228 ms/call | **Blood 1.74× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 8.3 KiB / **3.8 KiB** | 29.5 KiB / 12.2 KiB | -69% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 5.6 KiB / **3.0 KiB** | 27.0 KiB / 12.2 KiB | -75% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=25 executed=25 passed=25 failed=0 skipped=0 refused=0` (0.89s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.82× faster natively** (`0.082 ms` vs `0.149 ms`) and **Blood is 1.74× faster in WASM32** (-75% `Oz` gz), with `0 unsafe`, `caps: []`, -53% native ELF, and -18% Peak RSS.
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

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for open specification references.
