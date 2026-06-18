# Matterbridge Roborock Vacuum Plugin — Wiki

Plugin integrating Roborock vacuum cleaners into the Matter ecosystem via Matterbridge. Enables control through Apple Home and other Matter-compatible apps.

---

## Architecture & Reference

- [Code Structure](Code-Structure) — Full architecture overview, directory layout, module responsibilities, data flow, and design patterns
- [Authentication Flow](Authentication-Flow) — Roborock auth flow with diagram (login, token refresh, 2FA)
- [Service Area Update](Service-Area-Update) — Logic for `handleServiceAreaUpdate`, Matter attribute mapping, Apple Home display behavior

---

## Refactoring & Design Notes

- [Refactoring Recommendations](Refactoring-Recommendations) — Identified improvement areas and architectural notes

---

## Completed Implementation Plans

| Plan | Status | Description |
|------|--------|-------------|
| [Fire-and-Forget Architecture](Plan-Fire-and-Forget) | ✅ Done | Replace `PendingResponseTracker` with push-pipeline pattern — overview |
| [Fire-and-Forget V2 (Detailed)](Plan-Fire-and-Forget-V2) | ✅ Done | Phase-by-phase implementation guide with exact code changes |
| [Fire-and-Forget Tasks](Tasks-Fire-and-Forget) | ✅ Done | Task checklist tracking all 3 phases (Phases 1–3) |
| [PlatformRunner Split](Plan-PlatformRunner-Split) | ✅ Done | Extract private handler methods to `src/runtimes/handlers/` |
| [CleanModeConfig Split](Plan-CleanModeConfig-Split) | ✅ Done | Split `cleanModeConfig.ts` into focused submodules |

---

## Feature Plans

- [Email Notification Plan](Email-Notification-Plan) — Planned email notification support via SMTP/SendGrid
