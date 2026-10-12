# Message Dispatchers & Protocol Routing

Message dispatchers translate application-layer commands into protocol-specific wire messages and parse protocol-specific responses back into typed models. The dispatcher factory selects the correct implementation at device connection time based on the device's protocol version and model suffix.

---

## File Inventory

Source: `src/roborockCommunication/protocol/dispatcher/`

| File                           | Description                                                              |
| ------------------------------ | ------------------------------------------------------------------------ |
| `dispatcherFactory.ts`         | `MessageDispatcherFactory` — selects dispatcher from `pv` + model suffix |
| `abstractMessageDispatcher.ts` | `AbstractMessageDispatcher` interface — defines the full command API     |
| `V10MessageDispatcher.ts`      | V1/L01 protocol — named JSON-RPC method calls, inline map responses      |
| `Q7MessageDispatcher.ts`       | B01/Q7 protocol — DPS key 10001 JSON envelope, fire-and-forget           |
| `Q10MessageDispatcher.ts`      | B01/Q10 protocol — individual DPS key updates, fire-and-forget           |

---

## Dispatcher Factory

Source: `src/roborockCommunication/protocol/dispatcher/dispatcherFactory.ts`

`MessageDispatcherFactory.getMessageDispatcher(version, modelCode)` applies the following selection logic:

| Condition                         | Dispatcher             |
| --------------------------------- | ---------------------- |
| `pv = "1.0"`                      | `V10MessageDispatcher` |
| `pv = "L01"`                      | `V10MessageDispatcher` |
| `pv = "B01"` + model suffix `ss*` | `Q10MessageDispatcher` |
| `pv = "B01"` + model suffix `sc*` | `Q7MessageDispatcher`  |

The model suffix is extracted as `model.split('.').at(-1)`. An unsupported B01 model suffix throws an error. See [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format) for the full dispatcher selection table context.

---

## AbstractMessageDispatcher

Source: `src/roborockCommunication/protocol/dispatcher/abstractMessageDispatcher.ts`

The `AbstractMessageDispatcher` interface defines all device operations:

```typescript
interface AbstractMessageDispatcher {
  dispatcherName: string;
  readonly supportsMapQueryResponse: boolean;

  getNetworkInfo(duid): Promise<NetworkInfo | undefined>;
  getDeviceStatus(duid): Promise<void>;
  goHome(duid): Promise<void>;
  startCleaning(duid): Promise<void>;
  startRoomCleaning(duid, roomIds, repeat): Promise<void>;
  pauseCleaning(duid): Promise<void>;
  resumeCleaning(duid): Promise<void>;
  resumeRoomCleaning(duid): Promise<void>;
  stopCleaning(duid): Promise<void>;
  findMyRobot(duid): Promise<void>;
  sendCustomMessage(duid, def): Promise<void>;
  getCustomMessage<T>(duid, def): Promise<T>;
  getCleanModeData(duid): Promise<CleanModeSetting>;
  changeCleanMode(duid, setting): Promise<void>;
  getHomeMap(duid): Promise<MapRoomResponse>;
  getMapInfo(duid): Promise<MapInfo>;
  getMapInfoV2(duid): Promise<void>;
  getRoomMap(duid, activeMap): Promise<RawRoomMappingData>;
  getRoomMapV2(duid, activeMap): Promise<void>;
  getSerialNumber(duid): Promise<string | undefined>;
  switchMap(duid, mapId): Promise<void>;
  getConsumableStatus?(duid): Promise<ConsumableStatus | undefined>;
  resetFilterConsumable?(duid): Promise<void>;
}
```

`supportsMapQueryResponse` determines whether map queries return inline results (`V10MessageDispatcher = true`) or fire callbacks through the listener layer (`Q7`/`Q10 = false`). When `false`, the `V2` variants (`getMapInfoV2`, `getRoomMapV2`) fire a send-only request; the response arrives later via `MapInfoListener`.

---

## V10MessageDispatcher (V1/L01 protocol)

Source: `src/roborockCommunication/protocol/dispatcher/V10MessageDispatcher.ts`

- Protocol versions: `"1.0"` and `"L01"`
- `supportsMapQueryResponse = true` — map queries return inline results via `client.query()`
- Uses named JSON-RPC method calls:

| Method               | Wire command                                                     |
| -------------------- | ---------------------------------------------------------------- |
| `getDeviceStatus`    | `get_prop ['get_status']` (send-only)                            |
| `goHome`             | `app_charge`                                                     |
| `startCleaning`      | `app_start`                                                      |
| `startRoomCleaning`  | `app_segment_clean`                                              |
| `pauseCleaning`      | `app_pause`                                                      |
| `resumeCleaning`     | `app_resume`                                                     |
| `resumeRoomCleaning` | `resume_segment_clean`                                           |
| `stopCleaning`       | `app_stop`                                                       |
| `findMyRobot`        | `find_me`                                                        |
| `getMapInfo`         | `get_multi_maps_list` (query)                                    |
| `getRoomMap`         | `get_room_mapping` (query)                                       |
| `getHomeMap`         | `get_map_v1` (secure query)                                      |
| `switchMap`          | `load_multi_map`                                                 |
| `getCleanModeData`   | `get_custom_mode` + `get_water_box_custom_mode` + `get_mop_mode` |

---

### Consumable (Filter) Methods (optional)

`AbstractMessageDispatcher` declares two optional methods. Callers check for them and skip dispatchers that do not implement them. Only `V10MessageDispatcher` implements them.

| Method                         | V10 wire command                      | Notes                                                                                                                                 |
| ------------------------------ | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `getConsumableStatus?(duid)`   | `get_consumable` / `filter_work_time` | Returns `ConsumableStatus` (`src/model/ConsumableStatus.ts`). Polled by `PollingService` for V1 devices when filter monitoring is on. |
| `resetFilterConsumable?(duid)` | `reset_consumable`                    | Called from `commonCommands.ts`. `MessageRoutingService` resolves without error when the dispatcher lacks the method.                 |

See [Polling & Real-Time Connection](Polling-Real-Time-Connection) for the polling side.

---

## Q7MessageDispatcher (Q7/B01 protocol)

Source: `src/roborockCommunication/protocol/dispatcher/Q7MessageDispatcher.ts`

- `supportsMapQueryResponse = false` — responses arrive via `MapInfoListener` callback
- Message shape: JSON envelope at DPS key `Q7RequestCode.query_response` (10001):
  ```json
  { "method": "prop.get" | "service.*", "data": { ... } }
  ```
- Suction power conversion: Q7 `wind` (1–5) → V1 range (101–105, 108)
- Water flow conversion: Q7 `water` (1–3) → V1 range (201–203)
- `getSerialNumber` returns `duid` (Q7 does not support network info query)

Selected wire commands:

| Method         | Wire method / params                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `getRoomMap`   | `service.get_map_list` (map list query; fire-and-forget)                                                                     |
| `getRoomMapV2` | `get_room_mapping` with `{ force: 1, map_type: 0 }` — triggers device to push updated map binary via `Protocol.map_response` |

> **R1 alignment (2026-07-03):** `getRoomMap`/`getRoomMapV2` were previously issued with `get_room_mapping_backup_1`. Switched to `get_room_mapping` with `{ force: 1, map_type: 0 }` to align with the reference codebase (`service.upload_by_maptype` family). Q7 hardware validation still recommended.

---

## Q10MessageDispatcher (Q10/B01 protocol)

Source: `src/roborockCommunication/protocol/dispatcher/Q10MessageDispatcher.ts`

- `supportsMapQueryResponse = false` — fire-and-forget; responses arrive via `MapInfoListener` callback
- Message shape: individual DPS key-value updates (no JSON envelope)
- Key DPS codes used for commands (`Q10RequestCode` enum values):

| `Q10RequestCode` | Value | Field                       |
| ---------------- | ----- | --------------------------- |
| `state`          | 121   | Operation status            |
| `battery`        | 122   | Battery percentage          |
| `fan_power`      | 123   | Suction power               |
| `water_box_mode` | 124   | Water flow mode             |
| `charge_status`  | 133   | Charge status               |
| `error_code`     | 120   | Vacuum error code           |
| `app_start`      | 201   | Start cleaning              |
| `app_charge`     | 203   | Go home                     |
| `app_pause`      | 204   | Pause cleaning              |
| `app_resume`     | 205   | Resume cleaning             |
| `app_stop`       | 206   | Stop cleaning               |
| `common_request` | 101   | Map info / multimap request |

- State accumulation pattern: incremental updates; `B01StatusListener` accumulates `lastState`, `lastBattery`, `lastSuctionPower`, `lastWaterFlow` across separate DPS messages.

---

## Protocol Version Enum

Source: `src/roborockCommunication/enums/protocolVersion.ts`

| `ProtocolVersion` | String value | Devices                                            |
| ----------------- | ------------ | -------------------------------------------------- |
| `V1`              | `"1.0"`      | A01 and most standard Roborock models              |
| `A01`             | `"A01"`      | A01 variant                                        |
| `L01`             | `"L01"`      | L01 (uses V10 dispatcher + AES-256-GCM encryption) |
| `B01`             | `"B01"`      | Q7 (sc*), Q10 (ss*), and other B01 derivatives     |

`NewProtocolVersion` enum (`V1`, `B01_Q7`, `B01_Q10`) is used as the internal key for the dispatcher map in `MessageDispatcherFactory`.

---

## Cross-Links

- [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format) — wire-level encoding this dispatcher produces
- [Message Listeners Architecture](Message-Listeners-Architecture) — broadcaster/listener receives dispatcher output
- [Room / Map Sync Flow](../docs/room-map-sync-flow.md) §2 — query-response vs fire-and-forget dispatch choice
