# B01 Map Parsing

Protobuf map decode for B01 protocol devices (Q7/Q10). Covers the shared `B01MapParser` pipeline and the Phase 1 CLI probe for live robot pose data on Q10.

**Status:** Phase 1 complete (CLI decode + safe resolver stub). Phase 2 production wiring (live `currentArea` from pose) is **deferred** — not implemented.

---

## Module Layout

Source: `src/roborockCommunication/map/b01/`

| File                    | Role                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| `roborockProto.ts`      | Inline protobuf schema for `SCMap.RobotMap` and nested messages                          |
| `types.ts`              | `B01RoomInfo`, `B01Pose`, `B01RoomMatrix`, `B01MapInfo`                                  |
| `b01MapParser.ts`       | Decrypt → inflate → protobuf decode; extracts rooms, map ID, `currentPose`, `roomMatrix` |
| `roomMatrixResolver.ts` | `resolveRoomFromPose()` — safe no-op (always returns `undefined`)                        |
| `roomNameNormalizer.ts` | `normalizeB01RoomName()` — pure normalizer for B01/Q10 firmware room names               |

V1 (legacy protocol) map parsing lives separately under `src/roborockCommunication/map/v1/` (renamed from `legacy/`).

---

## RobotMap Protobuf Fields (Q10)

Source: `src/roborockCommunication/map/b01/roborockProto.ts`

Relevant fields on `SCMap.RobotMap`:

| Field          | #   | Type                                      | Phase 1 status                      |
| -------------- | --- | ----------------------------------------- | ----------------------------------- |
| `mapHead`      | 3   | `MapHeadInfo`                             | Used — active map ID                |
| `currentPose`  | 8   | `DeviceCurrentPoseInfo` (`x`, `y`, `phi`) | Decoded; CLI only                   |
| `roomDataInfo` | 12  | repeated `RoomDataInfo`                   | Used — room list for Matter sync    |
| `roomMatrix`   | 13  | `DeviceRoomMatrix` (`bytes matrix`)       | Raw bytes captured; **not decoded** |

---

## Parse Pipeline (`B01MapParser`)

Source: `src/roborockCommunication/map/b01/b01MapParser.ts`

1. Optional base64 decode of incoming buffer.
2. AES-128-ECB decrypt when buffer length is a multiple of 16 (key derived from model short-code + serial).
3. Optional ASCII-hex → binary conversion.
4. `zlib.inflateSync` decompression.
5. Protobuf decode via `SCMap.RobotMap`.

`parseRoomsFromEncryptedBinary()` is the public entry used by both `MapInfoListener` (production room sync) and the `b01-pose-info` CLI.

`currentPose` and `roomMatrix` are extracted defensively — invalid or missing fields yield `undefined` without throwing. Production `MapInfoListener` continues to consume only `rooms` and `mapId`; pose/matrix fields are ignored there until Phase 2.

---

## Room Resolution Stub (`resolveRoomFromPose`)

Source: `src/roborockCommunication/map/b01/roomMatrixResolver.ts`

Maps a live `(x, y)` pose plus raw `roomMatrix` bytes to a room ID. **Intentionally unimplemented:** the Q10 `roomMatrix` wire format is unconfirmed (no reference project decodes it). The function:

- Never throws.
- Returns `undefined` when pose or matrix is missing, malformed, or when decoding is not yet implemented.

This preserves today's fallback behavior ("Preparing" for multi-room cleans) rather than guessing a wrong room.

---

## CLI: `b01-pose-info` (Phase 1)

Source: `src/cli/commands/b01PoseInfo.ts`

Q10-only debugging command. Fetches the B01 map binary push (`Protocol.map_response`), runs `B01MapParser`, and prints:

- Robot pose (`currentPose` or `not found`)
- Resolved room (`could not determine …` until `resolveRoomFromPose` is implemented)
- Raw room list from `roomDataInfo`
- Raw `roomMatrix` byte length (diagnostic only)

Does **not** change live Matterbridge behavior. Use on a real Q10 to confirm firmware sends pose/matrix data before Phase 2.

See [CLI Tool](CLI-Tool-Domain) for invocation alongside other CLI commands.

---

## Room Name Normalizer (`normalizeB01RoomName`)

Source: `src/roborockCommunication/map/b01/roomNameNormalizer.ts`

Pure function applied by `MapInfoListener.tryParseB01MapBinary()` to every `iot_name` value before it is stored in a `MapRoomDto`.

Normalization rules (applied in order):

1. **`rr_*` token** — strips `rr_` prefix, replaces underscores with spaces, applies title case → `"rr_bedroom"` → `"Bedroom"`.
2. **`roomTypeId` lookup** — if the raw name matches a known firmware type key, substitutes the human-readable label.
3. **`roomN` pattern** — if the raw name is a bare numeric ID like `"room5"`, converts to `"Room 5"`.
4. **Pass-through** — names that match none of the above are returned unchanged (already user-friendly Q7 protobuf names typically fall here).

The function never throws and never returns an empty string; the original value is the final fallback.

Applied at: `mapInfoListener.ts` `tryParseB01MapBinary()` — `iot_name` field of each `MapRoomDto` built from `roomDataInfo`.

---

## Production Path (unchanged in Phase 1)

Source: `src/roborockCommunication/routing/listeners/implementation/mapInfoListener.ts`

`MapInfoListener.tryParseB01MapBinary` still uses `B01MapParser` for room IDs, names, and map ID only. `currentArea` during multi-room cleaning is **not** derived from `currentPose` yet — see [Room / Map Sync Flow](Room-Map-Sync-Flow) §6.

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
