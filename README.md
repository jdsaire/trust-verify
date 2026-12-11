# Trust & Verify: Payment-Confirmation Verification Demo

[![Release](https://img.shields.io/badge/release-v1.0.1-742c8a.svg)](CHANGELOG.md)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-333333.svg)](LICENSE)
[![CI](https://github.com/jdsaire/trust-verify/actions/workflows/ci.yml/badge.svg)](https://github.com/jdsaire/trust-verify/actions/workflows/ci.yml)

**Live Demo:** https://jdsaire.github.io/trust-verify/  
**Architecture Brief (Brief 02):** https://jdsaire.com/work/trust-verify-brief/  
**Author:** Juan Diego Saire, AI Product & Experience Engineer ([JD·SAIRE AI LAB](https://jdsaire.com), an independent product lab)

> **SIMULATED DATA:** Front-end demonstration built against fabricated JSON fixtures. No real payment, bank account, certificate authority, or live ledger is involved, and no real payment can be verified here.

| Desktop (`1440px`) | Mobile (`390px`) |
|---|---|
| ![Trust & Verify desktop verification entry view at 1440px](docs/media/preview-desktop.webp) | ![Trust & Verify mobile verification entry view at 390px](docs/media/preview-mobile.webp) |

---

## 1. Problem Statement & Core Technical Challenge

A merchant is shown a mobile payment confirmation at a counter and must decide within seconds whether to hand over goods. Visual inspection fails because every field rendered on a shared screenshot (amount, recipient, timestamp, and security code) can be edited by the sender before sharing.

Only one field is written by the settlement ledger rather than the sending device: `Nro. de operación` (the operation number). Checking that identifier against a ledger record and explaining field-by-field discrepancies gives the merchant a verifiable answer.

**Single biggest technical challenge:** Preventing concurrent or stale verification state across asynchronous network requests, step-up challenges, and browser back-navigation. If a user double-taps the primary action or cancels mid-flight, a naive component-level fetch can either fire duplicate ledger calls or resolve after cancellation and overwrite an idle screen. The application solves this with a singleton session state machine (`VerificationSessionService`), an `AbortController` cancellation path, and an `ObservableSubject` bound to React via `useSyncExternalStore`.

---

## 2. System Architecture (5 Functional Layers)

```text
+-----------------------------------------------------------------------------+
| 1. UI & Localization Layer (src/components/, src/i18n/, src/router/)        |
|    8 screen components · EN/ES dictionary (jds-lang) · 6 hash routes        |
+--------------------------------------+--------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| 2. Session, Concurrency & REST Layer (src/services/, src/patterns/)         |
|    VerificationSessionService (execution lock) · ObservableSubject          |
|    useSyncExternalStore · AbortController · ledgerApi.ts                    |
+--------------------------------------+--------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| 3. Domain & Verdict Logic (src/domain/)                                     |
|    Pure TypeScript · 0 React/DOM deps · Provenance catalog · Verdict engine |
+--------------------------------------+--------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| 4. Static Fixture Layer (api/)                                              |
|    3 operation records (api/operations/*.json) · 2 handshake profiles       |
+-----------------------------------------------------------------------------+
| 5. CI/CD & Governance (.github/workflows/ci.yml, pages.yml)                 |
|    PR gate: typecheck + 52 Vitest tests + Vite build -> GitHub Pages        |
+-----------------------------------------------------------------------------+
```

---

## 3. Architecture Decisions & Trade-Offs

| Decision | Alternative Considered | Rationale | Trade-Off |
|---|---|---|---|
| **Single `VerificationSessionService` + `ObservableSubject`** | React `useState` / Context inside `EntryScreen` | An execution lock only holds if all callers contend for the exact same instance; `useSyncExternalStore` keeps React synchronized without duplicate in-flight states. | Slightly more boilerplate than local hooks, mitigated by direct unit testability outside React. |
| **Pure TypeScript `src/domain/` layer** | Inline verdict checks inside JSX components | Isolates field provenance rules and mismatch reasoning from DOM rendering and network mocks. | Requires mapping domain types to i18n keys in the presentation layer. |
| **Static JSON fixtures in `api/` + Vite dev middleware** | Hardcoded TypeScript mock arrays | Exercises real `fetch()`, HTTP `200`/`404` status handling, and JSON parsing in dev, tests, and GitHub Pages. | Simulated data only; no live write operations or persistent ledger mutations. |
| **Optional fields default to "not shown"** | Requiring recipient and security code upfront | Merchants often cannot read truncated or unfamiliar fields; requiring them would block legitimate checks. | Verdict must explicitly disclose which fields were skipped. |

---

## 4. Quantified Scope, Testing & Verification

All counts below are verified directly against disk and CLI output (`npm test`, `npm run typecheck`):

- **Automated Test Suite:** `52` passing Vitest assertions across `8` test files (`tests/*.test.tsx`), executed on every PR by [`.github/workflows/ci.yml`](.github/workflows/ci.yml). See [`TESTING.md`](TESTING.md) for the full 6-scenario verification protocol.
- **Static API Fixtures (`api/`):** `5` JSON files (`3` operation records in `api/operations/` plus `2` staged session profiles in `api/session/`).
- **Screens, Routes & Locales:** `8` UI screen/control components (`src/components/`), `6` one-way hash routes (`#/`, `#/step/handshake`, `#/step/step-up`, `#/step/requesting`, `#/verdict`, `#/error`), and `2` languages (`EN` and formal `ES`, persisted under `jds-lang`).

```text
GET api/operations/{operationNumber}.json   200 ledger record | 404 no such operation
GET api/session/handshake.json              200 staged transport-security material
GET api/session/handshake-elevated.json     200 staged material, elevated risk
```

---

## 5. Implemented Controls vs. Simulated Security Patterns

The interface separates real client-side controls from staged demonstrations using distinct `IMPLEMENTED` and `SIMULATED` badges:

- **IMPLEMENTED (Client Runtime):** In-app shuffled numeric keypad (digit positions randomize per session), singleton execution lock, modal `inert` + `aria-hidden` blocking scrim, privacy masking (recipient truncation and phone masking to the last three digits), and `AbortController` back-press cancellation.
- **SIMULATED (Staged Fixtures):** Transport-security handshake log (SSL/TLS record layer, ECDHE with RSA-2048, mutual certificate verification) and adaptive risk scoring with step-up PIN challenge.

---

## 6. Run & Verify Locally

Requires **Node.js 24+**. Runs completely offline with zero environment secrets:

```bash
git clone https://github.com/jdsaire/trust-verify.git && cd trust-verify
npm ci
npm run typecheck
npm test
npm run dev        # http://localhost:5173 (or `npm run build` for production bundle)
```

---

## 7. Repository Structure

```text
trust-verify/
├── .github/                  # Governance index, PR/issue templates, ci.yml & pages.yml
├── api/                      # Static REST JSON fixtures (operations/ & session/)
├── docs/media/               # Compressed desktop (1440px) & mobile (390px) previews
├── src/
│   ├── components/           # 8 React UI screens, shuffled keypad, scrim, and panels
│   ├── domain/               # Receipt model, sample presets, and verdict engine
│   ├── i18n/                 # EN/ES translation dictionary, context, and toggle
│   ├── patterns/             # ObservableSubject implementation
│   ├── router/               # One-way hash router
│   ├── services/             # VerificationSessionService singleton & REST client
│   └── styles/               # Application stylesheet and lab-colophon styles
├── tests/                    # 8 Vitest test files (52 assertions)
├── CHANGELOG.md              # SemVer release ledger
├── LICENSE                   # All Rights Reserved (evaluation-only notice)
├── TESTING.md                # Verification protocol and scenario matrix
├── package.json              # Scripts and dependencies (v1.0.0)
├── tsconfig.json             # TypeScript strict configuration
└── vite.config.ts            # Vite + Vitest configuration (root: 'src')
```

---

## 8. Related Case Study & Portfolio Links

- **Architecture Brief (Brief 02):** [jdsaire.com/work/trust-verify-brief/](https://jdsaire.com/work/trust-verify-brief/)
- **Portfolio Hub:** [jdsaire.com](https://jdsaire.com) · [`jdsaire/designops`](https://github.com/jdsaire/designops)

---

## 9. Scope Notice, Known Limits & License

- **Scope & Origin:** Independent case study (`Brief 02`) extracted into a standalone repository with bilingual `EN`/`ES` support and one-way hash routing.
- **Known Limits:** All ledger lookups and transport-security handshakes run against static JSON files; there is no live backend database, real cryptographic key exchange, or persistent audit storage.
- **License:** [All Rights Reserved](LICENSE) (`© 2026 Juan Diego Saire`). Source code, documentation, verification flows, and design assets may be cloned and executed locally solely for portfolio review and technical evaluation; third-party npm dependencies remain under their respective open-source licenses.
