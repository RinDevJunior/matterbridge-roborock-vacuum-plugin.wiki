# Error Class Hierarchy

This page documents the plugin's **typed application errors** in `src/errors/`. These are distinct from Matter `RvcOperationalState` hardware error states (see [Error Handling & Reporting](Error-Handling-Reporting)).

Typed errors carry a stable `code`, optional HTTP-like `statusCode`, and a `metadata` bag for structured logging. They are thrown during authentication, device lookup, and connection setup — not during normal vacuum operation status updates.

---

## Hierarchy

```
Error (native)
└── BaseError (abstract)
    ├── AuthenticationError
    │   ├── InvalidCredentialsError
    │   ├── TokenExpiredError
    │   └── VerificationCodeExpiredError
    └── DeviceError
        ├── DeviceNotFoundError
        ├── DeviceConnectionError
        └── DeviceInitializationError
```

Source: `src/errors/index.ts`

---

## BaseError

Source: `src/errors/BaseError.ts`

| Field        | Type                      | Description                                     |
| ------------ | ------------------------- | ----------------------------------------------- |
| `message`    | `string`                  | Human-readable description                      |
| `code`       | `string`                  | Machine-readable error code (e.g. `AUTH_ERROR`) |
| `statusCode` | `number \| undefined`     | HTTP-like status for API-style failures         |
| `metadata`   | `Record<string, unknown>` | Extra context (duid, reason, nested details)    |
| `name`       | `string`                  | Constructor name (set automatically)            |

`toJSON()` serializes all fields plus `stack` for log pipelines.

---

## Authentication Errors

Source: `src/errors/AuthenticationError.ts`

| Class                          | `code`       | `statusCode` | When thrown / used           |
| ------------------------------ | ------------ | ------------ | ---------------------------- |
| `AuthenticationError`          | `AUTH_ERROR` | 401          | Generic auth failure         |
| `InvalidCredentialsError`      | `AUTH_ERROR` | 401          | Wrong username/password      |
| `TokenExpiredError`            | `AUTH_ERROR` | 401          | Stored token no longer valid |
| `VerificationCodeExpiredError` | `AUTH_ERROR` | 401          | 2FA code timed out           |

Metadata keys: `reason` (`INVALID_CREDENTIALS`, `TOKEN_EXPIRED`, `CODE_EXPIRED`), optional `email` / `username`.

**Consumers:** `AuthenticationService`, Roborock auth client flows.

---

## Device Errors

Source: `src/errors/DeviceError.ts`

| Class                       | `code`         | `statusCode` | When thrown / used                           |
| --------------------------- | -------------- | ------------ | -------------------------------------------- |
| `DeviceError`               | `DEVICE_ERROR` | 500          | Base class; generic device operation failure |
| `DeviceNotFoundError`       | `DEVICE_ERROR` | 500          | DUID not in account / registry               |
| `DeviceConnectionError`     | `DEVICE_ERROR` | 500          | MQTT/local connect or handshake failed       |
| `DeviceInitializationError` | `DEVICE_ERROR` | 500          | Endpoint setup failed after connect          |

All device errors accept an optional `duid` stored in both the instance (`duid` property) and `metadata.duid`.

Metadata `reason` values: `NOT_FOUND`, `CONNECTION_FAILED`, `INITIALIZATION_FAILED`.

**Consumers:**

- `DeviceManagementService` — catches `instanceof DeviceError` and re-throws or logs structured JSON.
- `ConnectionService` — catches `instanceof DeviceError` during connect/reconnect.
- `MessageRoutingService` — propagates device-level failures.

---

## Typed Errors vs Matter Operational Errors

| Concern               | Typed errors (`src/errors/`)     | Matter operational errors                              |
| --------------------- | -------------------------------- | ------------------------------------------------------ |
| Source                | Plugin / cloud / transport layer | Vacuum firmware `error_code`, dock bit-fields          |
| Representation        | JavaScript `throw` / `catch`     | `RvcOperationalState.ErrorState` cluster attribute     |
| User visibility       | Matterbridge logs, email alerts  | Apple Home error banner on the accessory               |
| Mapping documented in | This page                        | [Error Handling & Reporting](Error-Handling-Reporting) |

Do not confuse `VacuumErrorCode` (firmware enum in `src/roborockCommunication/enums/`) with `DeviceError` (plugin exception class).

---

## Usage Patterns

### Throwing

```typescript
import { DeviceNotFoundError, InvalidCredentialsError } from '../errors/index.js';

throw new DeviceNotFoundError(duid);
throw new InvalidCredentialsError(email);
```

### Catching

Services that need to distinguish typed failures from unexpected exceptions:

```typescript
try {
  await connect(duid);
} catch (error) {
  if (error instanceof DeviceError) {
    this.logger.error(error.toJSON());
    return;
  }
  throw error;
}
```

### Testing

Dedicated unit tests:

- `src/tests/errors/AuthenticationError.test.ts`
- `src/tests/errors/DeviceError.test.ts`

---

## Cross-Links

- [Error Handling & Reporting](Error-Handling-Reporting) — firmware error → Matter `ErrorState` mapping
- [Authentication Flow](Authentication-Flow) — where auth errors originate
- [MQTT & Local Communication](MQTT-Local-Communication) — connection errors during transport
- [Device Discovery & Filtering](Device-Discovery-Filtering) — devices skipped before connect
