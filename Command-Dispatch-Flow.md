# Command Dispatch Flow

Describes how Apple Home (HomeKit, via Matter) commands are routed through the plugin, across command handlers, and dispatched to the physical vacuum device. This is the **inverse** direction of [Status Update Flow](Status-Update-Flow.md).

---

## Overview

A single-direction flow from Matter cluster command invocation to device RPC/MQTT/local request:

```
Apple Home (HomeKit)
        │
        └─→ Matter Cluster Command
            (RvcRunMode.ChangeToMode, RvcOperationalState.Pause/Resume/GoHome,
             RvcCleanMode.ChangeToMode, ServiceArea.SelectAreas, etc.)
            │
        ┌───┴───────────────────────────────────────────────────┐
        │                                                       │
    ConfigureHandler                          RoborockServiceAreaServer
    (addCommandHandlerWithErrorHandling)      (MatterbridgeServiceAreaServer override)
        │                                                       │
        ├─→ IDENTIFY                                ┌─→ selectAreas(newAreas)
        ├─→ CHANGE_TO_MODE (RvcRunMode)            └─→ skipArea(skippedArea)
        ├─→ CHANGE_TO_MODE (RvcCleanMode)
        ├─→ PAUSE (RvcOperationalState)
        ├─→ RESUME (RvcOperationalState)
        ├─→ GO_HOME (RvcOperationalState)
        └─→ STOP (RvcOperationalState)
            │
    executeCommand(CommandName, args)
            │
    BehaviorDeviceGeneric handlers
    (setCommandHandler registration)
            │
        ┌───┴────────────────────────────────────────┐
        │                                            │
    registerCommonCommands                  ModeHandlerRegistry
    (commonCommands.ts)                      (selectAreas, changeToMode)
        │                                            │
        ├─→ SELECT_AREAS                ┌───────────┴───────────┐
        ├─→ SKIP_AREA                   │                       │
        ├─→ PAUSE                   IdleModeHandler        CleanModeHandlers
        ├─→ RESUME              (Idle → pauseClean)      (Cleaning → startClean)
        ├─→ GO_HOME                    ...
        ├─→ IDENTIFY
        └─→ STOP
            │
        RoborockService facade
        ├─→ setSelectedAreas(duid, areas)
        ├─→ pauseClean(duid)
        ├─→ resumeClean(duid)
        ├─→ stopAndGoHome(duid)
        ├─→ skipRoomCleaning(duid)
        ├─→ changeCleanMode(duid, setting)
        ├─→ startClean(duid)
        ├─→ playSoundToLocate(duid)
        └─→ stopClean(duid)
            │
        MessageRoutingService
        (delegates to protocol-specific dispatcher)
            │
        AbstractMessageDispatcher (protocol-specific)
        ├─→ V10MessageDispatcher (V1 protocol)
        ├─→ Q7MessageDispatcher (B01 Q7 protocol)
        ├─→ Q10MessageDispatcher (B01 Q10 protocol)
            │
        ┌───┴───────────────────────────────────────┐
        │                                           │
    Client.send(duid, RequestMessage)
    ↓
    RPC/MQTT/Local Network Request
        │
        └─→ Physical Vacuum Device
```

---

## 1. Matter Entry Points

All commands originate from Matter cluster handlers wired up during device initialization. Source: `src/types/roborockVacuumCleaner.ts` (lines 168–215).

### 1a. Core Entry Point: `configureHandler(behaviorHandler)`

Called at device startup to register Matter command handlers:

```typescript
public configureHandler(behaviorHandler: BehaviorFactoryResult): void {
  this.addCommandHandlerWithErrorHandling(
    CommandNames.IDENTIFY,
    async ({ request, cluster, attributes, endpoint }) => {
      behaviorHandler.executeCommand(CommandNames.IDENTIFY, ...);
    },
  );

  this.addCommandHandlerWithErrorHandling(CommandNames.SELECT_AREAS, async ({ request }) => {
    const { newAreas } = request as ServiceArea.SelectAreasRequest;
    behaviorHandler.executeCommand(CommandNames.SELECT_AREAS, newAreas ?? []);
  });

  this.addCommandHandlerWithErrorHandling(CommandNames.CHANGE_TO_MODE, async ({ request }) => {
    const { newMode } = request as ModeBase.ChangeToModeRequest;
    // Do NOT await: see "Fire-and-forget command handlers" below.
    behaviorHandler.executeCommand(CommandNames.CHANGE_TO_MODE, newMode).catch((error: unknown) => {
      this.log.error(`Change to mode command failed: ${error instanceof Error ? error.message : String(error)}`);
    });
  });

  // ... PAUSE, RESUME, GO_HOME, STOP
}
```

**Line references:**

- Entry point: `src/types/roborockVacuumCleaner.ts:169`
- Error handler wrapper: `src/types/roborockVacuumCleaner.ts:317–330` (private method)

### 1b. Service Area Override: `RoborockServiceAreaServer.selectAreas()`

Custom override for `ServiceArea.SelectAreas` command (inherits from `MatterbridgeServiceAreaServer`):

- **For empty area list:** populates with `resolveAllRoomsForActiveMap()`, then calls parent `selectAreas`.
- **For non-empty area list:** calls `trySwitchMap()` first (if needed), then calls parent `selectAreas`.
- Also handles `skipArea()` request validation and invokes `device.skipAreaHandler`.
- Sets `this.state.progress` (and `currentArea` on skip) directly inside the handler. It never awaits `updateAttribute` on the ServiceArea endpoint here (see the rule below).

**Fire-and-forget command handlers:** `pause`, `resume`, `goHome`, `stop`, `identify`, `selectAreas` and `changeToMode` in `src/types/roborockVacuumCleaner.ts` call `behaviorHandler.executeCommand(...)` without awaiting it. Each attaches `.catch(...)` that logs the error. `CHANGE_TO_MODE` must not be awaited: `resetProgressForNewRun` writes ServiceArea while the command transaction is open, so awaiting it deadlocks.

**Source:** `src/behaviors/roborockServiceAreaServer.ts` (lines 12–84).

### 1c. Command Names Enumeration

All command identifiers are centralized constants:

```typescript
export const CommandNames = {
  IDENTIFY: 'identify',
  SELECT_AREAS: 'selectAreas',
  SKIP_AREA: 'skipArea',
  CHANGE_TO_MODE: 'changeToMode',
  PAUSE: 'pause',
  RESUME: 'resume',
  GO_HOME: 'goHome',
  STOP: 'stop',
};
```

**Source:** `src/behaviors/BehaviorDeviceGeneric.ts:6–15`.

---

## 2. Behavior Dispatch Layer

After Matter handlers invoke `behaviorHandler.executeCommand()`, the behavior system routes to registered command handlers.

### 2a. Command Execution

`BehaviorDeviceGeneric` stores handler callbacks and executes them by name:

```typescript
async executeCommand<Command extends keyof Commands>(
  command: Command,
  ...args: Parameters<Commands[Command]>
): Promise<void> {
  const handler = this.commands[command];
  if (!handler) throw new Error(`${String(command)} not implemented`);
  await handler(...args);
}
```

**Source:** `src/behaviors/BehaviorDeviceGeneric.ts:41–48`.

### 2a-bis. Command Sender Logging

Every command registered through `addCommandHandlerWithErrorHandling` (`src/types/roborockVacuumCleaner.ts`) logs one info line before its handler runs:

```
<CommandName> command from <sender>
```

`<sender>` comes from `describeCommandSender(context.context)` in `src/share/matterCommandSender.ts`, built from the matter.js `ActionContext`:

- Remote controller session: `fabric <index> "<label>", peer node 0x<id>, session 0x<id>` (label is sanitized and capped at 32 characters).
- Commissioning (PASE) session, or fabric index 0: `commissioning (PASE) session` (no node or session id).
- No remote session: `local (no remote session)`. Unreadable context: `unknown sender`.

Only fabric index, label, peer node id and session id are read. Keys, challenges, payloads and transport addresses are never logged, and the helper never throws.

### 2b. Common Commands Registration

`registerCommonCommands()` wires the standard command handlers into the behavior:

```typescript
handler.setCommandHandler(CommandNames.SELECT_AREAS, async (newAreas: number[] | undefined) => {
  logger.notice(`${behaviorName}-selectAreas: ${newAreas}`);
  roborockService.setSelectedAreas(duid, newAreas ?? []);
});

handler.setCommandHandler(CommandNames.PAUSE, async () => {
  logger.notice(`${behaviorName}-Pause`);
  await roborockService.pauseClean(duid);
});

handler.setCommandHandler(CommandNames.RESUME, async () => {
  logger.notice(`${behaviorName}-Resume`);
  await roborockService.resumeClean(duid);
  onActionTriggered();
});

handler.setCommandHandler(CommandNames.GO_HOME, async () => {
  logger.notice(`${behaviorName}-GoHome`);
  await roborockService.stopAndGoHome(duid);
  onActionTriggered();
});

handler.setCommandHandler(CommandNames.STOP, async () => {
  logger.notice(`${behaviorName}-Stop`);
  await roborockService.stopClean(duid);
});

// ... IDENTIFY, SKIP_AREA, etc.
```

**Source:** `src/behaviors/roborock.vacuum/core/commonCommands.ts:14–49`.

---

## 3. Mode Handler Registry (For RunMode Changes)

When `CHANGE_TO_MODE` is invoked on `RvcRunMode`, a registry of specialized handlers determines which action to take based on the target mode and activity.

### 3a. Handler Registration

`ModeHandlerRegistry` collects mode handlers, prioritized by insertion order. Built during behavior config initialization:

```typescript
const registry = new ModeHandlerRegistry()
  .register(new CleaningModeHandler())
  .register(new IdleModeHandler())
  .register(new GoVacationHandler());

if (withSmartPlan) {
  registry.register(new SmartPlanHandler());
}

registry
  .register(new DefaultCleanModeHandler())
  .register(new PresetCleanModeHandler())
  .register(new CustomCleanModeHandler());
```

**Source:** `src/behaviors/roborock.vacuum/core/behaviorConfig.ts:49–61`.

### 3b. IdleModeHandler (Idle Mode Target)

When `CHANGE_TO_MODE(Idle)` is called:

```typescript
export class IdleModeHandler implements ModeHandler {
  public canHandle(_mode: number, activity: string): boolean {
    return activity === RunModeDisplayLabel.Idle;
  }

  public async handle(duid: string, _mode: number, activity: string, context: HandlerContext): Promise<void> {
    context.logger.notice(`${context.behaviorName}-ChangeRunMode to:`, activity);
    await context.roborockService.pauseClean(duid);
  }
}
```

**Dispatch outcome:** `roborockService.pauseClean()`.

**Source:** `src/behaviors/roborock.vacuum/handlers/idleModeHandler.ts`.

### 3c. Handler Dispatch Logic

`ModeHandlerRegistry.handle()` finds the first handler that returns `true` for `canHandle(mode, activity)`:

```typescript
public async handle(duid: string, mode: number, activity: string, context: HandlerContext): Promise<void> {
  const handler = this.handlers.find((h) => h.canHandle(mode, activity));
  if (handler) {
    await handler.handle(duid, mode, activity, context);
  } else {
    context.logger.notice(`${context.behaviorName}-changeToMode-Unknown: `, mode);
  }
}
```

**Source:** `src/behaviors/roborock.vacuum/core/modeHandlerRegistry.ts:11–18`.

---

## 4. RoborockService Facade

`RoborockService` is the main abstraction layer exposing high-level operations. It delegates command execution to `MessageRoutingService`.

### 4a. Command Methods

| Method                           | Maps to                                                     | Complexity                   |
| -------------------------------- | ----------------------------------------------------------- | ---------------------------- |
| `pauseClean(duid)`               | `messageRoutingService.pauseClean()`                        | Direct passthrough           |
| `resumeClean(duid)`              | `messageRoutingService.resumeClean()`                       | Direct passthrough           |
| `stopAndGoHome(duid)`            | `messageRoutingService.stopAndGoHome()`                     | Direct passthrough           |
| `stopClean(duid)`                | `messageRoutingService.stopClean()`                         | Direct passthrough           |
| `skipRoomCleaning(duid)`         | `messageRoutingService.skipRoomCleaning()`                  | Direct passthrough           |
| `playSoundToLocate(duid)`        | `messageRoutingService.playSoundToLocate()`                 | Direct passthrough           |
| `changeCleanMode(duid, setting)` | `messageRoutingService.changeCleanMode()`                   | Direct passthrough           |
| `startClean(duid)`               | `messageRoutingService.startClean(buildCleanCommand(duid))` | Builds command first         |
| `setSelectedAreas(duid, areas)`  | `areaService.setSelectedAreas()`                            | Only updates in-memory state |
| `switchMap(duid, mapId)`         | `messageRoutingService.switchMap()`                         | Direct passthrough           |

**Source:** `src/services/roborockService.ts:174–341`.

### 4b. `buildCleanCommand()` Helper

Constructs a `CleanCommand` from selected areas before calling `startClean()`:

```typescript
private buildCleanCommand(duid: string): CleanCommand {
  const selectedAreaIds = this.areaService.getSelectedAreas(duid);
  const supportedRooms = this.areaService.getSupportedAreas(duid) ?? [];
  const supportedRoutines = this.areaService.getSupportedRoutines(duid) ?? [];
  const indexMap = this.areaService.getSupportedAreasIndexMap(duid);

  const selectedRoutines = selectedAreaIds
    .filter(id => supportsRoutines && supportedRoutines.some(r => r.areaId === id))
    .map(id => supportedRoutines.find(r => r.areaId === id)!.areaInfo.areaName);
  // ... resolve routine/room types and return CleanCommand
}
```

**Source:** `src/services/roborockService.ts:343–…` (continues beyond shown offset).

---

## 5. Message Routing Service

`MessageRoutingService` maintains a registry of protocol-specific dispatchers (one per device DUID) and routes all commands to the appropriate dispatcher.

### 5a. Dispatcher Registration

```typescript
public registerMessageDispatcher(duid: string, messageDispatcher: AbstractMessageDispatcher): void {
  this.messageDispatcherMap.set(duid, messageDispatcher);
}

public getMessageDispatcher(duid: string): AbstractMessageDispatcher {
  const messageDispatcher = this.messageDispatcherMap.get(duid);
  if (!messageDispatcher) {
    throw new DeviceError(`MessageDispatcher not initialized for device ${duid}`, duid);
  }
  return messageDispatcher;
}
```

**Source:** `src/services/messageRoutingService.ts:24–34`.

### 5b. Command Routing

All command methods delegate to the dispatcher:

```typescript
public async pauseClean(duid: string): Promise<void> {
  this.logger.debug('MessageRoutingService - pauseClean');
  await this.getMessageDispatcher(duid).pauseCleaning(duid);
}

public async stopAndGoHome(duid: string): Promise<void> {
  this.logger.debug('MessageRoutingService - stopAndGoHome');
  await this.getMessageDispatcher(duid).goHome(duid);
}

public async resumeClean(duid: string): Promise<void> {
  this.logger.debug('MessageRoutingService - resumeClean');
  await this.getMessageDispatcher(duid).resumeCleaning(duid);
}

public async changeCleanMode(duid: string, setting: CleanModeSetting): Promise<void> {
  this.logger.notice('MessageRoutingService - changeCleanMode');
  return this.getMessageDispatcher(duid).changeCleanMode(duid, setting);
}

public async startClean(duid: string, command: CleanCommand): Promise<void> {
  switch (command.type) {
    case 'routine':
      await this.iotApi.startScene(command.routineId);
      return;
    case 'room':
      return this.getMessageDispatcher(duid).startRoomCleaning(duid, command.roomIds, 1);
    case 'global':
      return this.getMessageDispatcher(duid).startCleaning(duid);
  }
}
```

**Source:** `src/services/messageRoutingService.ts:83–108` and continued.

---

## 6. AbstractMessageDispatcher (Protocol-Specific Implementations)

The `AbstractMessageDispatcher` interface defines all device command methods. Three concrete implementations exist:

- **V10MessageDispatcher** — for V1-protocol devices (V10, V9)
- **Q7MessageDispatcher** — for B01 Q7 devices
- **Q10MessageDispatcher** — for B01 Q10/S5 devices

### 6a. Interface Definition

```typescript
export interface AbstractMessageDispatcher {
  dispatcherName: string;
  readonly supportsMapQueryResponse: boolean;

  // Cluster command methods
  goHome(duid: string): Promise<void>;
  startCleaning(duid: string): Promise<void>;
  startRoomCleaning(duid: string, roomIds: number[], repeat: number): Promise<void>;
  pauseCleaning(duid: string): Promise<void>;
  resumeCleaning(duid: string): Promise<void>;
  resumeRoomCleaning(duid: string): Promise<void>;
  skipRoomCleaning(duid: string): Promise<void>;
  stopCleaning(duid: string): Promise<void>;
  findMyRobot(duid: string): Promise<void>;
  changeCleanMode(duid: string, setting: CleanModeSetting): Promise<void>;
  switchMap(duid: string, mapId: number): Promise<void>;

  // Custom message methods
  sendCustomMessage(duid: string, def: RequestMessage): Promise<void>;
  getCustomMessage<T = unknown>(duid: string, def: RequestMessage): Promise<T>;
}
```

**Source:** `src/roborockCommunication/protocol/dispatcher/abstractMessageDispatcher.ts:6–37`.

### 6b. V1 Protocol Example (V10MessageDispatcher)

Shows how V1 protocol commands map to device RPC methods:

```typescript
public async goHome(duid: string): Promise<void> {
  const request = new RequestMessage({ method: 'app_charge' });
  return this.client.send(duid, request);
}

public async startCleaning(duid: string): Promise<void> {
  const request = new RequestMessage({ method: 'app_start' });
  return this.client.send(duid, request);
}

public async startRoomCleaning(duid: string, roomIds: number[], repeat: number): Promise<void> {
  const request = new RequestMessage({
    method: 'app_segment_clean',
    params: [{ segments: roomIds, repeat: repeat }],
  });
  return this.client.send(duid, request);
}

public async pauseCleaning(duid: string): Promise<void> {
  const request = new RequestMessage({ method: 'app_pause' });
  return this.client.send(duid, request);
}

public async resumeCleaning(duid: string): Promise<void> {
  const request = new RequestMessage({ method: 'app_resume' });
  return this.client.send(duid, request);
}

public async stopCleaning(duid: string): Promise<void> {
  const request = new RequestMessage({ method: 'app_stop' });
  return this.client.send(duid, request);
}

public async changeCleanMode(duid: string, setting: CleanModeSetting): Promise<void> {
  // Maps CleanModeSetting (suction power, water flow, mop route) to device RPC parameters
  // Sends multiple custom RPC calls (set_custom_mode, set_water_box_custom_mode, etc.)
}

public async switchMap(duid: string, mapId: number): Promise<void> {
  return this.client.send(duid, new RequestMessage({ method: 'load_multi_map', params: [mapId] }));
}
```

**Source:** `src/roborockCommunication/protocol/dispatcher/V10MessageDispatcher.ts:56–151`.

### 6c. Q7 / Q10 Protocol Variants

Q7 and Q10 dispatchers implement the same interface with protocol-specific wire formats:

- **Q7MessageDispatcher** — maps to Tuya DP (Data Point) protocol used by B01 Q7
- **Q10MessageDispatcher** — maps to Tuya DP protocol used by B01 Q10/S5

Both inherit similar method signatures but encode parameters differently for their respective wire formats.

**Source:** `src/roborockCommunication/protocol/dispatcher/Q7MessageDispatcher.ts` and `src/roborockCommunication/protocol/dispatcher/Q10MessageDispatcher.ts`.

---

## 7. Client: Message Transport Layer

`Client` is an interface for the actual low-level transport layer. It abstracts MQTT, local network, and cloud routing.

### 7a. Client Interface

```typescript
export interface Client {
  registerConnectionListener(listener: AbstractConnectionListener): void;
  registerMessageListener(listener: AbstractMessageListener): void;
  isConnected(): boolean;
  isReady(): boolean;
  connect(): void;
  disconnect(): Promise<void>;

  // Send a fire-and-forget command
  send(duid: string, request: RequestMessage): Promise<void>;

  // Send a command and wait for response
  query<T>(
    duid: string,
    request: RequestMessage,
    parseFn: (msg: ResponseMessage) => T | undefined,
    timeoutMs?: number,
  ): Promise<T | undefined>;
}
```

**Source:** `src/roborockCommunication/routing/client.ts:5–26`.

### 7b. Send vs. Query

- **`send()`** — fire-and-forget; used for one-way commands like `app_start`, `app_pause`, `goHome`
- **`query()`** — await response; used for get operations like `get_status`, `get_custom_mode`

Both eventually route through connection listeners (local, MQTT, or cloud) to reach the physical device.

---

## 8. Complete Example: Pause Command Flow

Trace of a single `PAUSE` command from HomeKit to device:

1. **Matter Cluster:** Apple Home invokes `RvcOperationalState.pause()` command on the vacuum device.

2. **Entry Point (Line 196):** `configureHandler` registered `CommandNames.PAUSE`:

   ```typescript
   this.addCommandHandlerWithErrorHandling(CommandNames.PAUSE, async () => {
     this.log.info('Pause command received');
     behaviorHandler.executeCommand(CommandNames.PAUSE);
   });
   ```

3. **Behavior Execution:** `BehaviorDeviceGeneric.executeCommand('pause')` looks up the handler.

4. **Common Command Handler (Line 24–27):** Handler registered in `registerCommonCommands()`:

   ```typescript
   handler.setCommandHandler(CommandNames.PAUSE, async () => {
     logger.notice(`${behaviorName}-Pause`);
     await roborockService.pauseClean(duid);
   });
   ```

5. **RoborockService (Line 315–317):** Facade method:

   ```typescript
   public async pauseClean(duid: string): Promise<void> {
     return this.messageRoutingService.pauseClean(duid);
   }
   ```

6. **MessageRoutingService (Line 110–113):** Delegation to dispatcher:

   ```typescript
   public async pauseClean(duid: string): Promise<void> {
     this.logger.debug('MessageRoutingService - pauseClean');
     await this.getMessageDispatcher(duid).pauseCleaning(duid);
   }
   ```

7. **V10MessageDispatcher (Line 123–126):** Protocol-specific RPC:

   ```typescript
   public pauseCleaning(duid: string): Promise<void> {
     const request = new RequestMessage({ method: 'app_pause' });
     return this.client.send(duid, request);
   }
   ```

8. **Client.send():** Sends `{ method: 'app_pause' }` via MQTT/local/cloud to device.

9. **Physical Vacuum:** Receives RPC, pauses current cleaning operation.

---

## 9. Cross-Links

- **[Status Update Flow](Status-Update-Flow.md)** — inverse direction; how device updates flow back to Apple Home
- **[Runtime Handlers Pipeline](Runtime-Handlers-Pipeline.md)** — how incoming status messages are dispatched within the plugin runtime
- **[Message Listeners Architecture](Message-Listeners-Architecture.md)** — real-time listeners that receive status notifications
- **[Polling & Real-Time Connection](Polling-Real-Time-Connection.md)** — background polling that drives burst updates
- **[Service Area Update](Service-Area-Update.md)** — detailed room/area selection and progress tracking
- **[Device Command Execution](Device-Command-Execution.md)** — integration with Matterbridge device command framework
