# Scene & Routine Domain

This page describes how Roborock scenes (pre-configured automation routines) are discovered, mapped to the Matter `ServiceArea` cluster, and triggered by the plugin.

---

## What Roborock Scenes Are

Source: `src/roborockCommunication/models/scene.ts`

A **scene** in the Roborock ecosystem is a multi-step automation rule configured through the Roborock app. Scenes define cleaning schedules, room sequences, and settings overrides that can be triggered on demand.

```typescript
interface Scene {
  id: number;
  name: string;
  enabled: boolean;
  type: string;
  param: string;   // JSON-encoded SceneParam
  extra: unknown;
}
```

The `param` field deserializes to:

```typescript
interface SceneParam {
  triggers: SceneTrigger[];
  action: {
    items: SceneItem[];   // fan_power, water_box_mode, mop_mode, etc.
  };
  matchType: string;
}
```

### Scenes vs. Rooms

It is important to distinguish the two concepts:

| Concept   | Definition                                                          | Source                            |
| --------- | ------------------------------------------------------------------- | --------------------------------- |
| **Room**  | A physical map segment (a named area on the vacuum's floor map)     | Roborock app map editor           |
| **Scene** | A multi-step automation routine with settings and optional schedule | Roborock app scene/routine editor |

Rooms have physical coordinates on the map. Scenes are abstract workflows with no inherent map coordinates.

---

## Mapping Scenes to Matter ServiceArea

Source: `src/initialData/getSupportedRoutines.ts`

Scenes are exposed to Matter controllers via the `ServiceArea` cluster as selectable areas. The mapping process:

1. Filters scenes for `enabled = true` with a non-empty `name`.
2. Maps each to a `ServiceArea.Area`:

| Scene Field | Area Field                                | Notes                                             |
| ----------- | ----------------------------------------- | ------------------------------------------------- |
| `id`        | `areaId = SCENE_AREA_ID_MIN + routine.id` | Offset of 5000 to avoid collision with room IDs   |
| —           | `mapId = null`                            | Not tied to a physical map                        |
| `name`      | `areaInfo.locationInfo.locationName`      | Displayed as the area label in Matter controllers |

3. A special map entry `{ mapId: 999, name: 'Routine' }` is added to the supported maps list. This groups all routines under a single "Routine" pseudo-map in controllers that group areas by map.

The `SCENE_AREA_ID_MIN` constant (5000) ensures that routine area IDs never overlap with real room IDs, which start from much smaller values.

---

## How Routines Are Triggered

When a Matter controller calls `selectAreas` with an area selection, the plugin checks whether the selected area ID is a routine:

```
areaId >= SCENE_AREA_ID_MIN (5000) → routine
areaId < SCENE_AREA_ID_MIN         → room
```

For a routine selection, the dispatch path is:

```
selectAreas(areas)
  → CleanSelection.type === 'routine'
    → MessageRoutingService.startClean(duid, { type: 'routine', routineId })
      → iotApi.startScene(routineId)
        → HTTP POST user/scene/{id}/execute
```

Routine execution always goes through the cloud IoT API — it cannot be sent over local TCP because scene execution is a cloud-side operation that triggers Roborock's automation engine.

---

## Read-Only Nature

Scenes are fetched from the cloud at discovery time and stored in `device.scenes`. The plugin cannot create, edit, enable, disable, or delete scenes. Any changes to scenes must be made through the Roborock app and will take effect on the next plugin restart (or when `requestHomeData` re-fetches the device list).

---

## Configuration Flag

**`showRoutinesAsRoom`** (`advancedFeature.settings.showRoutinesAsRoom`):

- **Default**: `false`
- When `false`: routines are not included in the `ServiceArea` cluster; only physical rooms are exposed.
- When `true`: routines are included in `supportedAreaAndRoutines` and the `areasListener` callback pushes them to the `ServiceArea` cluster alongside rooms.

This flag is gated behind `enableAdvancedFeature`. Enable it when you want to trigger Roborock routines directly from Apple Home or another Matter controller.
