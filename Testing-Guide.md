# Testing Guide

The plugin uses **Vitest** on Node.js with TypeScript path resolution via Vite's native `resolve.tsconfigPaths`. Tests mirror the `src/` layout under `src/tests/`.

---

## Quick Commands

| Command                       | Purpose                                              |
| ----------------------------- | ---------------------------------------------------- |
| `npm test`                    | Run full suite once                                  |
| `npm run test:ci`             | JUnit report + compact failure summary (CI / agents) |
| `npm run test:coverage`       | V8 coverage with 75% thresholds                      |
| `npm run test:file -- <path>` | Single file                                          |
| `npm run test:affected`       | Tests for files changed vs HEAD (requires CodeGraph) |
| `npm run precommit:ci`        | Lint + type-check + format + tests (summary output)  |

Prefer `*:ci` scripts in automation — they write logs and print summaries instead of flooding context.

`*:ci` scripts must be a single `node scripts/<name>.mjs` call (no `>`/`2>&1`/`;`/`&&`/`sh -c`) so they run under Windows cmd.exe — see `scripts/run-test-summary.mjs` and `scripts/run-type-check-summary.mjs` as the pattern.

---

## Configuration

Source: `vite.config.ts`

| Setting             | Value                                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| Include             | `src/**/*.test.ts`, `src/**/*.spec.ts`                                      |
| Exclude             | `dist`, `node_modules`, `src/pluginTemplate/**`, `src/cli/**`, `src/cli.ts` |
| Environment         | `node`                                                                      |
| Globals             | `true` (`describe`, `it`, `expect`, `vi` without imports in some files)     |
| Mock hygiene        | `clearMocks: true`, `restoreMocks: true`                                    |
| Max workers         | 100                                                                         |
| Coverage provider   | `v8`                                                                        |
| Coverage thresholds | 75% statements / branches / functions / lines                               |
| Coverage excludes   | `src/tests/**`, `**/*.test.ts`, `**/*.d.ts`                                 |

Path aliases follow `tsconfig.json` via Vite's native `resolve.tsconfigPaths`.

---

## Directory Layout

```
src/tests/
├── helpers/
│   ├── testUtils.ts          # Shared mocks (logger, ClientRouter, IoT API, config)
│   └── legacyMapFixture.ts   # Map binary fixtures
├── errors/                   # Typed error classes
├── services/                 # Service layer (+ roborockService/ subfolder)
├── platform/                 # Discovery, config, deviceConfigurator
├── runtimes/handlers/        # PlatformRunner handler units
├── roborockCommunication/    # Protocol, routing, map parsers
├── behaviors/                # Clean modes, handlers, Matter behaviors
├── initialData/              # getSupportedAreas, clean modes bootstrap
├── share/                    # Helpers, decoders, estimatedEndTime
├── cli/                      # CLI command tests (excluded from default vitest include for src/cli)
└── module*.test.ts           # Matterbridge lifecycle integration tests
```

**~188** test files as of v1.1.7-rc07. Count grows with features — run `find src/tests -name '*.test.ts' | wc -l` for current total.

---

## Shared Test Utilities

Source: `src/tests/helpers/testUtils.ts`

| Helper                                  | Returns                   | Use for                                 |
| --------------------------------------- | ------------------------- | --------------------------------------- |
| `createMockLogger()`                    | `AnsiLogger` stub         | Any class needing `matterbridge/logger` |
| `makeMockClientRouter(overrides?)`      | `ClientRouter` partial    | Connection / dispatcher tests           |
| `makeLocalClientStub(overrides?)`       | Local client mock         | UDP/TCP client tests                    |
| `createMockLocalStorage(overrides?)`    | `node-persist` mock       | Auth session persistence                |
| `createMockConfigManager(overrides?)`   | `PlatformConfigManager`   | Config-gated behavior                   |
| `createMockIotApi(overrides?)`          | `RoborockIoTApi`          | Cloud API tests                         |
| `createMockAuthApi(overrides?)`         | `RoborockAuthenticateApi` | Login / token refresh                   |
| `createMockRoborockService(overrides?)` | Partial service           | Module / platform tests                 |
| `mkUser()`                              | `UserData` fixture        | Auth flows                              |
| `asPartial<T>(obj)`                     | Cast helper               | Satisfy full interface in tests         |
| `asType<T>(v)`                          | Cast helper               | Intentionally invalid inputs            |

When adding service methods used by `module.ts` or `deviceConfigurator.ts`, update `createMockRoborockService` — missing mocks cause lifecycle test failures (e.g. `resolveInitialAreas`, `ensureAreasForMap`).

---

## Conventions

### Imports

Explicit Vitest imports are used in newer tests:

```typescript
import { beforeEach, describe, expect, it, vi } from 'vitest';
```

Globals remain enabled for legacy files.

### Mocking

- Use `vi.fn()` for async methods; return `mockResolvedValue` / `mockReturnValue` as needed.
- Prefer `createMock*` helpers over inline 50-line mocks.
- `restoreMocks: true` clears spies between tests — do not rely on mock call counts across `it` blocks unless re-setup in `beforeEach`.

### Naming

- File: `<moduleUnderTest>.test.ts` or `<module>.<aspect>.test.ts`
- Describe blocks: class or function name
- Integration tests: `module.lifecycle.test.ts`, `module.startup.test.ts`, `module.orchestration.test.ts`

### What to test

- Handler routing and state transitions with realistic payloads (`MessagePayload` discriminated unions).
- Mapper / parser pure functions with fixtures.
- Error paths (`DeviceError`, auth errors) not only happy paths.
- Config gates (`enableMultipleMap`, `enableEstimatedEndTime`, `liveMapUpdates`).

Avoid tests that only assert mocks were called with no behavior verification.

### What not to test in unit suite

- `src/cli/**` production CLI entry — excluded from vitest `include` (CLI logic still tested under `src/tests/cli/`).
- End-to-end Matterbridge + real hardware — use CLI probe commands and manual verification per [`docs/onboarding.md`](../docs/onboarding.md).

---

## Coverage Highlights by Area

| Area                           | Example test files                                                                |
| ------------------------------ | --------------------------------------------------------------------------------- |
| Protocol serialize/deserialize | `roborockCommunication/helper/messageSerializer*.test.ts`                         |
| Dispatchers                    | `protocol/dispatcher/V01MessageDispatcher.test.ts`, `Q7*`, `Q10*`                 |
| Map parsing                    | `map/b01/b01MapParser.test.ts`, `map/v1/legacyMapParser.test.ts`                  |
| Area / room bootstrap          | `initialData/getSupportedAreas.test.ts`, `services/areaManagementService.test.ts` |
| Handlers                       | `runtimes/handlers/serviceAreaHandler.test.ts`, `deviceStateHandler.test.ts`      |
| Module lifecycle               | `module.lifecycle.test.ts`, `module.complete.coverage.test.ts`                    |

---

## CI / Pre-commit Pipeline

`precommit` runs sequentially: `lint` → `type-check` → `dup-check` (jscpd) → `format:check` → `test`.

Agent-friendly summaries:

- `lint:fix:ci`, `format:ci`, `type-check:ci`, `test:ci`, `diff:ci`, `precommit:ci`

JUnit output: `test-report.junit.xml` (parsed by `scripts/parse-junit-failures.mjs`).

---

## Debugging Failed Tests

1. Run single file: `npm run test:file -- src/tests/path/to/file.test.ts`
2. For compact CI view: `npm run test:ci` then read terminal summary.
3. Clear stale build: `npm run deepClean && npm run build` if imports resolve incorrectly.
4. After `npm install`, run `npm run build:local` per project troubleshooting note.

---

## Adding Tests for a New Feature

1. Place test beside related area under `src/tests/…`.
2. Import production code with `.js` extension (ESM).
3. Mock external I/O (MQTT, HTTP, Matterbridge) — never hit real cloud in unit tests.
4. If touching `RoborockService` public API, extend `createMockRoborockService`.
5. Run `npm run test:ci` before PR.

Test-writer agent runs after reviewer pass 1 in the full pipeline.

---

## Cross-Links

- [`docs/README_DEV.md`](../docs/README_DEV.md) — build, add device, add clean mode
- [`docs/onboarding.md`](../docs/onboarding.md) — CLI-first hardware verification
- [Code Structure](Code-Structure) — module map
- [Types & Message Contracts](Types-Message-Contracts) — payload shapes for handler tests
