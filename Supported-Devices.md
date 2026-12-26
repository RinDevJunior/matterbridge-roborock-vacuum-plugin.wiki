# Supported Devices

This page lists known Roborock models, how support is determined at runtime, and how to add a new device.

User-facing tested-device list: [`docs/README_SUPPORTED.md`](../docs/README_SUPPORTED.md).

---

## How Support Is Decided

Three independent checks run during discovery and connection:

| Stage | Check                | Source                                       | Effect                                    |
| ----- | -------------------- | -------------------------------------------- | ----------------------------------------- |
| 1     | Model prefix         | `isSupportedDevice(model)`                   | Must start with `roborock.vacuum.`        |
| 2     | Wire protocol        | `MessageDispatcherFactory.calculateProtocol` | Maps `pv` + model suffix → V10 / Q7 / Q10 |
| 3     | Whitelist (optional) | `PlatformConfigManager.isDeviceAllowed`      | Restrict to configured DUIDs              |

`isSupportedDevice` is intentionally broad — any `roborock.vacuum.*` model passes. Fine-grained protocol support is enforced when the dispatcher is selected.

```typescript
// src/share/helper.ts
export function isSupportedDevice(model: string): boolean {
  return model.startsWith('roborock.vacuum.');
}
```

B01 devices with an unrecognized suffix (not `ss*` or `sc*`) throw at dispatcher selection time.

---

## Protocol Routing by Model Suffix

Source: `src/roborockCommunication/protocol/dispatcher/dispatcherFactory.ts`

| `pv` (protocol version) | Model suffix (last segment) | Dispatcher                        |
| ----------------------- | --------------------------- | --------------------------------- |
| `1.0` or `L01`          | (any)                       | `V10MessageDispatcher`            |
| `B01`                   | `ss*` (e.g. `ss07`)         | `Q10MessageDispatcher`            |
| `B01`                   | `sc*`                       | `Q7MessageDispatcher`             |
| `B01`                   | other                       | **Error** — unsupported B01 model |

See [Message Dispatchers & Protocol Routing](Message-Dispatchers-Protocol-Routing).

---

## DeviceModel Enum

Source: `src/roborockCommunication/models/deviceModel.ts`

Canonical model strings registered in code:

| Enum key                | Model string           |
| ----------------------- | ---------------------- |
| `Q5`                    | `roborock.vacuum.a34`  |
| `Q5_PRO`                | `roborock.vacuum.a72`  |
| `S5`                    | `roborock.vacuum.s5`   |
| `S5_MAX`                | `roborock.vacuum.s5e`  |
| `S6`                    | `roborock.vacuum.s6`   |
| `S6_MAXV`               | `roborock.vacuum.a10`  |
| `S6_PURE`               | `roborock.vacuum.a08`  |
| `Q7`                    | `roborock.vacuum.a40`  |
| `Q7_PLUS`               | `roborock.vacuum.axx`  |
| `Q7_MAX`                | `roborock.vacuum.a38`  |
| `S7`                    | `roborock.vacuum.a15`  |
| `S7_MAXV`               | `roborock.vacuum.a27`  |
| `S7_MAXV_ULTRA`         | `roborock.vacuum.a65`  |
| `S7_PRO_ULTRA`          | `roborock.vacuum.a62`  |
| `Q8_MAX`                | `roborock.vacuum.a73`  |
| `Q_REVO`                | `roborock.vacuum.a75`  |
| `S8`                    | `roborock.vacuum.a51`  |
| `S8_PRO_ULTRA`          | `roborock.vacuum.a70`  |
| `S8_MAXV_ULTRA`         | `roborock.vacuum.a97`  |
| `QREVO_MASTER`          | `roborock.vacuum.a117` |
| `QREVO_CURV`            | `roborock.vacuum.a135` |
| `QREVO_S`               | `roborock.vacuum.a104` |
| `QREVO_PRO`             | `roborock.vacuum.a101` |
| `QREVO_MAXV`            | `roborock.vacuum.a87`  |
| `QREVO_EDGE_5V1`        | `roborock.vacuum.a187` |
| `QREVO_EDGE_5AE`        | `roborock.vacuum.xxxx` |
| `QREVO_PLUS`            | `roborock.vacuum.a123` |
| `Q10_S5_PLUS`           | `roborock.vacuum.ss07` |
| `Q8_MAX_PRO_PLUS_GEN_2` | `roborock.vacuum.ss09` |

Models not in the enum may still work if they use a supported `pv` + suffix combination.

---

## Fully Tested Devices

Per [`docs/README_SUPPORTED.md`](../docs/README_SUPPORTED.md):

| Device                  | Model string           |
| ----------------------- | ---------------------- |
| Roborock Qrevo Edge 5V1 | `roborock.vacuum.a187` |
| Roborock S8 Pro Ultra   | `roborock.vacuum.a70`  |
| Roborock S7 MaxV        | `roborock.vacuum.a27`  |
| Roborock Qrevo Plus     | `roborock.vacuum.a123` |
| Roborock Qrevo MaxV     | `roborock.vacuum.a87`  |
| Roborock Q5 Pro         | `roborock.vacuum.a72`  |

---

## Known Limitations

### Q10 series (`ss*` suffix, B01 protocol)

| Model example         | String                 | Status                                                                           |
| --------------------- | ---------------------- | -------------------------------------------------------------------------------- |
| Q10 S5 Plus           | `roborock.vacuum.ss07` | Partial — `Q10MessageDispatcher` has TODOs for map fetch and clean-mode readback |
| Q8 Max Pro Plus Gen 2 | `roborock.vacuum.ss09` | Untested — routed to Q10 by the `ss*` suffix; not validated on real hardware     |

Q10 uses a different DPS command layout than Q7. Q10 non-canonical status codes are defined in `B01Q10OperationStatusCode`, separate from the canonical `OperationStatusCode` (see [B01 Map Parsing](B01-Map-Parsing)). Map binary parsing exists ([B01 Map Parsing](B01-Map-Parsing)) but several Q10 dispatcher methods are stubs.

Requires **home API v3** for device list merge — see [Device Discovery & Filtering](Device-Discovery-Filtering).

### Other `roborock.vacuum.*` models

Listed in README as "other supported" — protocol may work but not owner-tested. Report results via GitHub issues.

### Non-vacuum Roborock products

Models not matching `roborock.vacuum.*` are skipped at discovery with a warning.

---

## Clean Mode Capabilities

Extra modes (Smart Plan, Vac-then-Mop) are **not** per-model hardcoded anymore. They are decoded from device feature flags:

- `getExtraModes(model, featureSet, newFeatureSet)` in `deviceCapabilityRegistry.ts`
- `is_smart_clean_mode_set_supported` → Smart Plan
- `is_clean_then_mop_mode_supported` → Vac Followed by Mop

All devices receive base clean modes automatically. See [Clean Mode Domain](Clean-Mode-Domain) and [Feature Flags & Device Capabilities](Feature-Flags-Device-Capabilities).

---

## Adding Support for a New Device

### Step 1 — Register model string

Add to `DeviceModel` enum in `src/roborockCommunication/models/deviceModel.ts`:

```typescript
MY_NEW_DEVICE = 'roborock.vacuum.xxxx',
```

### Step 2 — Confirm protocol

Use the CLI or Matterbridge logs to read the device's `pv` field:

- `1.0` / `L01` → no dispatcher work needed (V10 path).
- `B01` → confirm suffix is `sc*` (Q7) or `ss*` (Q10). New suffix families need a new dispatcher branch.

### Step 3 — Extra clean modes (optional)

Only if the device needs modes beyond feature-flag detection, extend `deviceCapabilityRegistry.ts`. Most devices need no entry.

### Step 4 — Test

1. `npm run build:local` after `npm install`.
2. Enable plugin in Matterbridge childbridge mode.
3. Verify: connect, status updates, room list, clean start/stop, dock return.
4. Update `docs/README_SUPPORTED.md` when confirmed.

Full developer steps: [`docs/README_DEV.md`](../docs/README_DEV.md).

---

## Multi-Device Setups

| Config                              | Behavior                              |
| ----------------------------------- | ------------------------------------- |
| `enableServerMode: false` (default) | Only first filtered vacuum registered |
| `enableServerMode: true`            | All whitelisted + supported devices   |
| `whiteList: [...]`                  | Restrict to listed DUIDs              |

---

## Cross-Links

- [Device Discovery & Filtering](Device-Discovery-Filtering) — cloud fetch and filtering pipeline
- [Feature Flags & Device Capabilities](Feature-Flags-Device-Capabilities) — runtime capability decoding
- [B01 Map Parsing](B01-Map-Parsing) — Q7/Q10 map binary format
- [Configuration Domain](Configuration-Domain) — whitelist and server mode settings
