# Tasks

Small change (score 7). Slices in order; okayat-platform's `real-email` holds the callers' slices.

## 1. okayat-kustomize: choose the logging channel
- [x] 1.1 A `logged-notifications` component sets the email and phone channels to `log`; the local and acceptance overlays use it, the base does not
- [x] Done when: both overlays render with the settings and the base without; pushed before 2 is released

## 2. tn-notification-service
- [x] 2.1 Contracts: a subject, a refusal (422); the existing two unchanged
- [x] 2.2 Channel choice at start-up, SES channel, subject, refusal and failure, one ERROR line
- [x] 2.3 README and component docs
- [x] Done when: unit, integration (SES stood in for by WireMock) and contract tests are green from a clean build; released (1.4.0); web smoke green (13 of 13, 30 Dec 2026)

## 3. Finish
- [x] 3.1 catalog.yaml's summary and this spec synced; archived with `real-email`
