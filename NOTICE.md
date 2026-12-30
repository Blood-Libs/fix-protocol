# Third-Party Notices and Specification References

`fix_protocol` (`github:Blood-Libs/fix-protocol`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. FIX Trading Community — FIX TagValue Encoding Specification
- **Reference:** FIX Trading Community, *FIX TagValue Encoding Technical Standard* (covering **FIX 4.2**, **FIX 4.4**, **FIX 5.0 SP2**, and **FIXT.1.1** transport framing) (<https://www.fixtrading.org/standards/tagvalue/>)
- **Scope:**
  - Mandatory leading field ordering (`8=BeginString`, `9=BodyLength`, `35=MsgType`) and 7-byte modulo-256 trailer (`10=NNN\x01`).
  - Exact `BodyLength` byte counting between the SOH after tag `9` and the start of tag `10`.
  - Incremental TCP stream framing (`next_frame_len`, `split_frames`, `parse_fix_stream`) for concatenated and partially buffered frames.
  - Length-prefixed binary `data` fields (`90/91` `SecureDataLen`/`SecureData`, `93/89` `SignatureLength`/`Signature`, `95/96` `RawDataLength`/`RawData`, `212/213` `XmlDataLen`/`XmlData`, `354/355` `EncodedTextLen`/`EncodedText`, and standard `Encoded*Len` / `Encrypted*Len` pairs) preserving embedded SOH (`0x01`) bytes verbatim.
  - Repeating groups (`NumInGroup` count validation, mandatory first delimiter tag per entry, duplicate tag rejection, and arbitrary nesting such as `NoPartyIDs 453 -> NoPartySubIDs 802` and `NoAllocs 78 -> NoNestedPartyIDs 539`).
  - Standard FIX 4.2 / 4.4 / 5.0 SP2 / FIXT.1.1 dictionary constants (`TAG_*`, `tag_name`, `msg_type_name`, and domain value names).
  - Exact base-10 fixed-scale financial decimal (`FixDecimal`, rejecting scientific notation and avoiding IEEE-754 floating-point drift).
  - Strict `UTCTimestamp` (`YYYYMMDD-HH:MM:SS[.sss[uuu[nnn]]]`) covering second, millisecond, microsecond, and nanosecond precisions, Gregorian calendar leap years, and UTC leap seconds (`60`).

## Trademarks

FIX and FIX Trading Community are trademarks or registered trademarks of FIX Protocol Limited. All other trademarks belong to their respective owners. This project is an independent open-source implementation and is not affiliated with or endorsed by FIX Protocol Limited.
