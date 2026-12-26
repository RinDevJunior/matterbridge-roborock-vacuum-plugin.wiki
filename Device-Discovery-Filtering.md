# Device Discovery & Filtering

This page describes how the plugin fetches devices from the Roborock cloud, filters them based on configuration, and stores them in the `DeviceRegistry`.

---

## Cloud Device Fetch

Source: `src/platform/deviceDiscovery.ts`

Device discovery starts with `RoborockService.listDevices()`, which delegates to `DeviceManagementService.listDevices()`. This calls `RoborockIoTApi.getHomeWithProducts(homeId)` to retrieve the full `HomeData` payload.

### API Version Fallback Chain

The API uses a three-level fallback to handle devices that require newer API versions:

1. **v1**: `GET user/homes/{homeId}` — the default endpoint.
2. **v2**: tried if v1 is insufficient.
3. **v3**: tried if v2 is still insufficient (required for newer models, e.g. `roborock.vacuum.ss07`). The v3 device list is merged into the result.
4. If `rooms` is empty in the v1 response, the plugin retries with v2/v3 to fetch room data.

This ensures that newer device models that require the v3 API co-exist with older models that only appear in v1.

---

## Home Entity

Source: `src/roborockCommunication/models/home.ts`

```typescript
interface Home {
  id: number;
  name: string;
  products: Product[];         // device schema / model metadata
  devices: Device[];           // devices owned by this account
  receivedDevices: Device[];   // devices shared from another account
  rooms: RoomEntity[];         // named room segments from the Roborock app
}
```

Both `devices` and `receivedDevices` are included in the combined device list before filtering.

---

## Filtering Pipeline

After fetching `HomeData`, three sequential filters are applied:

### 1. Whitelist Filtering

Source: `src/platform/platformConfigManager.ts:239-244`

`isDeviceAllowed({ duid })` implements a simple allowlist:

- If `whiteList.length > 0` → only devices whose `duid` is in the array pass.
- If `whiteList` is empty → all devices pass.
- The `whiteList` picker (+ button) lists the supported vacuums found at discovery. Discovery registers them as selectable (`setSelectDevice`, `deviceDiscovery.ts`), so the list fills after the first successful login and restart.

There is no blacklist. To exclude specific devices, omit them from the `whiteList` (and list only the devices you want).

### 2. Unsupported Model Exclusion

Source: `src/platform/deviceDiscovery.ts:97`

`isSupportedDevice(device.specs.model)` checks the device model string against a known supported-model list. Devices with unrecognized model strings are logged at `warn` level and skipped. This prevents the plugin from attempting to configure a device it does not have protocol support for.

### 3. Server Mode

Source: `src/platform/deviceDiscovery.ts:112-113`

If `enableServerMode = false` in config (the default for single-device setups), the filtered list is truncated to `vacuums[0]` — only the first vacuum is used. Enabling server mode removes this restriction and allows all filtered devices to be registered.

---

## DeviceRegistry

Source: `src/platform/deviceRegistry.ts`

The registry maintains two parallel `Map<string, T>` collections, both keyed by device `duid`:

| Map       | Type                                 | Contents                                                          | Populated During              |
| --------- | ------------------------------------ | ----------------------------------------------------------------- | ----------------------------- |
| `devices` | `Map<string, Device>`                | Raw cloud device data: specs, `localKey`, `pv`, scenes, home info | Discovery (`discoverDevices`) |
| `robots`  | `Map<string, RoborockVacuumCleaner>` | Matterbridge endpoints with Matter clusters                       | Configuration (`addDevice`)   |

### Device vs. Robot

- A **device** is the raw cloud representation: model, serial number, protocol version, encryption key, room/map associations.
- A **robot** is the Matterbridge endpoint object that exposes Matter clusters (`RvcCleanMode`, `RvcRunMode`, `RvcOperationalState`, `ServiceArea`, etc.) to the Matter fabric.

Every `robot` has a corresponding `device` entry (accessed via `robot.device`), but a `device` may temporarily exist without a `robot` during the window between discovery and configuration.
