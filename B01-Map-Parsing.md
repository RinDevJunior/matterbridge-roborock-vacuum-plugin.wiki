# B01 Map Parsing

Binary map decode for B01 protocol devices (Q7/Q10). Covers the B01 multi-format decoder pipeline (Q7 legacy, Q10 map packets, Q10 trace packets), LZ4-block decompression, and associated CLI diagnostics.

**Status:** Q7 legacy path + Q10 full-map and live-trace paths fully implemented and validated against real hardware. Phase 2 production wiring (live `currentArea` from trace pose) is **deferred** — not implemented.

---

## Module Layout

Source: `src/roborockCommunication/map/b01/`

| File                      | Role                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `roborockProto.ts`        | Inline protobuf schema for `SCMap.RobotMap` and nested messages                                              |
| `types.ts`                | `B01RoomInfo`, `B01Pose`, `B01RoomMatrix`, `B01MapInfo`; `B01TracePoint` (trace packet x, y pairs)           |
| `b01MapParser.ts`         | Router logic: classifies payload shape (Q7/Q10 map/trace) and dispatches to appropriate decoder              |
| `b01Q10MapParser.ts`      | Parse Q10 full-map packets (marker 0x01 0x01): LZ4-decompressed grid + room section                          |
| `b01Q10TraceParser.ts`    | Parse Q10 trace packets (marker 0x02 0x01): session counter + point pairs; filters stray outlier first point |
| `lz4BlockDecompressor.ts` | Self-contained LZ4-block decompressor (no external dependency); used by Q10 map packet parsing               |
| `roomMatrixResolver.ts`   | `resolveRoomFromPose()` — safe no-op (always returns `undefined`)                                            |
| `roomNameNormalizer.ts`   | `normalizeB01RoomName()` — pure normalizer for B01/Q10 firmware room names                                   |

V1 (legacy protocol) map parsing lives separately under `src/roborockCommunication/map/v1/` (renamed from `legacy/`).

---

## Payload Classification (Marker Bytes)

Source: `src/roborockCommunication/map/b01/b01MapParser.ts` — `isQ10ShapedPayload()` / `isTracePacket()`

The B01 protocol carries **three distinct binary payload shapes** on protocol 301. All three must be classified at entry:

| Marker Bytes | Name      | Size     | Purpose                                                                               | Parser                 |
| ------------ | --------- | -------- | ------------------------------------------------------------------------------------- | ---------------------- |
| `0x01 0x01`  | Q10 map   | ~7000 B  | Full map: LZ4-compressed grid + room layout; sent when map updates or on `getMapInfo` | `b01Q10MapParser.ts`   |
| `0x02 0x01`  | Q10 trace | ~600 B   | Live robot position during active cleaning; session counter + (x,y) point pairs       | `b01Q10TraceParser.ts` |
| Other        | Q7 legacy | variable | AES+zlib SCMap protobuf; pre-Q10 B01 devices (e.g. Q7)                                | Q7 path (decrypt/zlib) |

The classifier runs **first** on every incoming map_response payload — if marker bytes match 0x01 0x01 or 0x02 0x01, the payload is treated as Q10; otherwise it falls through to the Q7 AES-decrypt→zlib-decompress path.

---

## RobotMap Protobuf Fields (Q10)

Source: `src/roborockCommunication/map/b01/roborockProto.ts`

Relevant fields on `SCMap.RobotMap` (used by Q10 full-map path only):

| Field          | #   | Type                                      | Status                              |
| -------------- | --- | ----------------------------------------- | ----------------------------------- |
| `mapHead`      | 3   | `MapHeadInfo`                             | Decoded — active map ID             |
| `currentPose`  | 8   | `DeviceCurrentPoseInfo` (`x`, `y`, `phi`) | Decoded; Phase 2 deferred           |
| `roomDataInfo` | 12  | repeated `RoomDataInfo`                   | Decoded — room list for Matter sync |
| `roomMatrix`   | 13  | `DeviceRoomMatrix` (`bytes matrix`)       | Raw bytes captured; not decoded     |

The Q10 trace packet path does **not** use protobuf — it parses the raw point-pair body directly.

---

## Parse Pipeline (`B01MapParser.parseRoomsFromEncryptedBinary`)

Source: `src/roborockCommunication/map/b01/b01MapParser.ts`

### Dispatch logic:

1. **Q10 full-map check** (`isQ10ShapedPayload`): if marker is 0x01 0x01 → dispatch to `parseQ10Binary` → `parseQ10MapPacket`.
2. **Q10 trace check** (`isTracePacket`): if marker is 0x02 0x01 → dispatch to `parseTraceBinary` → `parseQ10TracePacket`.
3. **Q7 legacy path** (fallthrough): base64 decode → AES-decrypt (key derived from model short-code + serial, if length % 16 == 0) → ASCII-hex→binary → `zlib.inflateSync` → protobuf decode.

All paths return `B01MapInfo` (rooms, mapId, currentPose, roomMatrix), though trace packets always return empty rooms/mapId and only currentPose is populated.

`parseRoomsFromEncryptedBinary()` is the single public entry used by both `MapInfoListener` (production room sync) and the CLI diagnostics.

---

## Q10 Full-Map Parser (`b01Q10MapParser.parseQ10MapPacket`)

Source: `src/roborockCommunication/map/b01/b01Q10MapParser.ts`

Parses the LZ4-block-compressed Q10 map payload:

1. **Validate header** — marker 0x01 0x01 present; extract `mapId` (BE u32 @ offset 2), `width`/`height` (BE u16 @ offset 7/9), compressed length (BE u16 @ offset 27).
2. **Decompress** — LZ4-block decompress the compressed section via `decompressLz4Block()`.
3. **Split** — decompressed data is `[grid (width × height bytes)] + [room section]`.
4. **Parse room section** — scan 47-byte room records, extract room ID (u16 BE) and name (UTF-8 string, variable length capped at 20 chars).
5. **Return** — `B01MapInfo` with rooms list and mapId; currentPose and roomMatrix always `undefined`.

---

## LZ4 Block Decompressor (`lz4BlockDecompressor.decompressLz4Block`)

Source: `src/roborockCommunication/map/b01/lz4BlockDecompressor.ts`

Self-contained LZ4-block format decoder (no npm dependency). Implements the LZ4 block frame structure:

- **Token byte** (nibbles: high = literal length, low = match length)
- **Literal section** — copied verbatim to output
- **Match offset** (LE u16) — back-reference offset in output buffer
- **Match copy** — repeat bytes from output at offset (minimum match = 4 bytes)

Validates bounds on every read; throws `Error` if input is truncated or malformed. Truncation is checked at every length-extension byte too: a truncated input throws `LZ4 block decompress failed: unexpected end of input` instead of returning a wrong buffer (the caller catches it). No header/footer parsing — consumes the raw block payload, matching both python-roborock and ioBroker.roborock implementations.

---

## Q10 Trace Packet Parser (`b01Q10TraceParser.parseQ10TracePacket`)

Source: `src/roborockCommunication/map/b01/b01Q10TraceParser.ts`

Parses the live position trace packet (marker 0x02 0x01, ~600 bytes):

1. **Validate header** — marker 0x02 0x01 present; extract session counter (u8 @ offset 3).
2. **Parse body** — remaining bytes are point pairs; each pair is (x, y) as (BE i16, BE i16) = 4 bytes.
3. **Filter stray outlier** — if first point's step distance to second point exceeds 20× the median step distance of the rest of the path, drop it (firmware timing artifact; only when ≥3 points total and non-zero median).
4. **Extract current pose** — take the last point as the robot's current (x, y); no heading (phi).
5. **Return** — `B01MapInfo` with currentPose set; rooms, mapId, roomMatrix always empty/undefined.

See `dropStrayLeadingPoint()` for the exact outlier detection logic (computes median step distance of points 1 to N-1, drops point[0] only if its step is > 20× that median).

---

## Room Resolution Stub (`resolveRoomFromPose`)

Source: `src/roborockCommunication/map/b01/roomMatrixResolver.ts`

Maps a live `(x, y)` pose plus raw `roomMatrix` bytes to a room ID. **Intentionally unimplemented:** the Q10 `roomMatrix` wire format is unconfirmed (no reference project decodes it). The function:

- Never throws.
- Returns `undefined` when pose or matrix is missing, malformed, or when decoding is not yet implemented.

This preserves today's fallback behavior ("Preparing" for multi-room cleans) rather than guessing a wrong room.

---

## CLI Diagnostics: `b01-map-info` and `b01-pose-info`

### `b01-map-info` (current production diagnostic)

Source: `src/cli/commands/b01MapInfo.ts`

Multi-device B01 map parser tester. Connects to a device, waits for a live `map_response` push (90 s timeout), classifies the payload shape (Q10 map / trace / Q7 legacy), and reports success or parse error with the exact failure message for bug reports.

On success, prints:

- Inferred payload shape (Q10-shaped, Trace-shaped, Q7-shaped)
- MapId (for map payloads)
- Room count and normalized room names
- Diagnostic raw buffer length and hex prefix

Intended use: validate that B01 map/trace parsing works against real hardware after a firmware update or on a new device model.

### `b01-pose-info` (legacy; deprecated)

Source: `src/cli/commands/b01PoseInfo.ts` (deprecated — superseded by `b01-map-info`)

Q10-only debugging stub that was used during Phase 1 development to probe pose data. Now a simple wrapper around the protobuf path (no longer actively maintained). Use `b01-map-info` instead.

---

### Running the CLI commands

See [CLI Tool](CLI-Tool-Domain) for full invocation syntax. Both commands connect via MQTT (or optional `--local` for TCP) and wait for a device push before parsing.

Example:

```
npm run cli -- --command b01-map-info --duid <device-duid>
```

See `src/cli/help.ts` for complete help output.

---

## Room Name Normalizer (`normalizeB01RoomName`)

Source: `src/roborockCommunication/map/b01/roomNameNormalizer.ts`

Pure function applied by `MapInfoListener.tryParseB01MapBinary()` to every `iot_name` value before it is stored in a `MapRoomDto`.

Normalization rules (applied in order):

1. **`rr_*` token** — strips `rr_` prefix, replaces underscores with spaces, applies title case → `"rr_bedroom"` → `"Bedroom"`.
2. **`roomTypeId` lookup** — if the raw name matches a known firmware type key, substitutes the human-readable label.
3. **`room<N>` pattern** — if the raw name is a bare numeric ID like `"room5"`, converts to `"Room5"`.
4. **Pass-through** — names that match none of the above are returned unchanged (already user-friendly Q7 protobuf names typically fall here).

The function never throws and never returns an empty string; the original value is the final fallback.

Applied at: `mapInfoListener.ts` `tryParseB01MapBinary()` — `iot_name` field of each `MapRoomDto` built from `roomDataInfo`.

---

## Production Path (unchanged in Phase 1)

Source: `src/roborockCommunication/routing/listeners/implementation/mapInfoListener.ts`

`MapInfoListener.tryParseB01MapBinary` still uses `B01MapParser` for room IDs, names, and map ID only. `currentArea` during multi-room cleaning is **not** derived from `currentPose` yet — see [Room / Map Sync Flow](Room-Map-Sync-Flow) §6.

---

## Q10 Status Fields in B01StatusListener

Source: `src/roborockCommunication/routing/listeners/implementation/b01StatusListener.ts`

The same B01 push path also carries room and progress fields, parsed by `B01StatusListener` (not the map parser):

- `room_id_list`: first entry is used as `segment_id`. The last value is kept as a sticky `lastRoomId` across messages.
- `clean_progress` (DPS 87): mapped to `cleaningProcess.clean_percent`.
- Q10 non-canonical operation status codes live in `B01Q10OperationStatusCode` (`src/roborockCommunication/enums/b01Q10OperationStatusCode.ts`), not in `OperationStatusCode`.

See [Polling & Real-Time Connection](Polling-Real-Time-Connection) for how these pushes feed updates.

---

## Phase 2 (deferred)

Not documented as complete. When implemented, expected scope:

- Implement `resolveRoomFromPose()` once real Q10 captures confirm the `roomMatrix` byte layout.
- Wire resolved room ID into live cleaning status / `currentArea` for Q10 multi-room cleans.

Until then, Q10 multi-room cleaning continues to show "Preparing" when segment-based `cleaningInfo` is absent.

---

## Cross-Links

- [CLI Tool](CLI-Tool-Domain) — `b01-pose-info` command
- [Room / Map Sync Flow](Room-Map-Sync-Flow) — B01 binary push handling in production
- [Message Listeners Architecture](Message-Listeners-Architecture) — `MapInfoListener` detail
