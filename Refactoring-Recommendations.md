# Source Code Restructuring Recommendations

> Generated: 2026-03-28
> Last updated: 2026-06-29
> Status: **Partial** — Priority 1 and 4 implemented; Priorities 2, 3, 5 remain open
> Overall architecture rating: **A (Excellent)** — remaining items are improvements, not fixes

---

## Summary

The codebase follows a clean hexagonal architecture (ports & adapters) with proper dependency direction, no circular dependencies, and comprehensive test coverage (176 test files). The recommendations below are targeted improvements, not overhauls.

---

## Priority 1 — Split `platformRunner.ts` ✅ Done

**Status:** Implemented. Handlers live in `src/runtimes/handlers/`; `PlatformRunner` is a thin dispatcher (~80 LOC).

### What stays in `PlatformRunner`

Orchestration only:

```
PlatformRunner
  ├── constructor + burstPolling
  ├── activateHandlerFunctions()
  ├── requestHomeData()
  ├── updateRobotWithPayload()   ← dispatcher switch
  ├── executeWithRobot()         ← template method
  └── getRobotOrLogError()
```

### Extracted to `src/runtimes/handlers/`

| File                     | Owns                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------- |
| `errorStateHandler.ts`   | Vacuum error priority, dock station fallback, `DockStationStatus` parsing             |
| `batteryStateHandler.ts` | `batPercentRemaining`, `batChargeLevel`, `batChargeState`, Charging→Docked transition |
| `deviceStateHandler.ts`  | State resolution matrix; returns `boolean` for burst polling decision                 |
| `cleanModeHandler.ts`    | Clean mode settings, `CleanModeSetting`, resolver                                     |
| `serviceAreaHandler.ts`  | `CLEANING_STATES` const, area resolution, cleaning info mapping                       |

See [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline) for dispatch detail.

---

## Priority 2 — Flatten `roborockCommunication/models/` (35 files) ⏳ Open

**Problem:** 35 flat files in one directory is hard to navigate and doesn't communicate grouping.

**Proposed structure:**

```
roborockCommunication/models/
  cleaning/    → clean mode, zone, segment models
  device/      → device info, capability models
  map/         → map data, room, obstacle models
  status/      → state, error, consumable models
```

**Benefit:** Discoverability — find related models without searching 35 files.

---

## Priority 3 — Consolidate Model Scatter ⏳ Open

**Problem:** Models are spread across 4 locations with overlapping concerns:

- `src/model/`
- `src/roborockCommunication/models/`
- `src/core/application/models/`
- `src/core/domain/entities/`

**Proposed rule:**

- `core/domain/entities/` — true domain entities only (no API shapes)
- `core/application/models/` — application-layer DTOs
- `roborockCommunication/models/` — external API response/request shapes
- `src/model/` — eliminate; move files to appropriate layer above

**Benefit:** Clear boundary — where a model lives signals what layer owns it.

---

## Priority 4 — Split `cleanModeConfig` ✅ Done (different path than originally proposed)

**Status:** Implemented as a directory module at `src/behaviors/roborock.vacuum/core/cleanModeConfig/` (not `src/constants/cleanModeConfig/` as originally sketched).

```
cleanModeConfig/
  index.ts          → re-exports + assembles mode lists
  vacuumAndMop.ts   → V+M mode entries
  mopOnly.ts        → mop-only entries
  vacuumOnly.ts     → vacuum-only entries
  special.ts        → smart plan, vac+mop deep, etc.
  helpers.ts        → display/settings maps
  types.ts          → CleanModeConfig types
```

See [Clean Mode Domain](Clean-Mode-Domain).

---

## Priority 5 — Extract lookup tables from `stateResolver.ts` ⏳ Open

**Problem:** Logic and data mixed in the same file.

**Proposed split:**

```
src/
  stateResolver.ts    → pure resolution logic (~150 LOC)
  stateMap.ts         → static lookup tables / enums
```

**Benefit:** `stateMap.ts` becomes a reference document; `stateResolver.ts` is pure logic, easier to test. Consider merging with `misc/state_resolution_matrix.md`.

---

## What NOT to Change

| File/Module                     | Reason to keep as-is                       |
| ------------------------------- | ------------------------------------------ |
| `serviceContainer.ts` (261 LOC) | Central DI — appropriate size for its role |
| `behaviors/` (23 files)         | Well-bounded, one behavior per file        |
| `services/` (19 files)          | Clean single-responsibility services       |
| `core/` ports & interfaces      | Hexagonal boundary working correctly       |
| `cli/` module                   | Well-isolated from main codebase           |

---

## Implementation Notes

- Each remaining refactor should be done as an **independent PR** — never mix restructuring with feature work.
- Move files → update imports → run `npm run build` and `npm test` before committing.
