# Tasks: Work, Offline Attendance and Wage Payment

**Format**: `[ID] [P?] [Story] Description`. `[P]` = can run in parallel (different files, no open dependency). Write each test first and see it fail.

## Phase 1: Setup
- [ ] T001 Create backend project and tooling in `backend/pyproject.toml`
- [ ] T002 [P] Create Flutter project in `mobile/`
- [ ] T003 [P] Add PostGIS service in `docker-compose.yml`
- [ ] T004 [P] Add CI running backend and mobile tests in `.github/workflows/ci.yml`

## Phase 2: Foundational (blocks all stories)
- [ ] T005 Config, database session and error format in `backend/app/core/`
- [ ] T006 Initial Alembic migration for all tables, constraints and append-only grants in `backend/alembic/` (FR-018)
- [ ] T007 [P] Canonical JSON and ECDSA verify with fixed test vectors in `backend/app/core/signing.py`, `backend/tests/unit/test_signing.py` (FR-011)
- [ ] T008 [P] Same vectors signed with Keystore in `mobile/lib/core/signing.dart` and a platform channel; test `mobile/integration_test/signing_test.dart` (FR-004, FR-011)
- [ ] T009 [P] Contract test harness from `contracts/openapi.yaml` in `backend/tests/contract/`
- [ ] T010 [P] Icon, audio and language widgets in `mobile/lib/core/ui/` (FR-020)

**Checkpoint**: Python accepts a signature made on a real phone.

## Phase 3: User Story 1, sign up and consent (P1)
- [ ] T011 [P] [US1] Tests for OTP limits, age, consent and key rotation in `backend/tests/integration/test_identity.py`
- [ ] T012 [US1] OTP sign-in and tokens with a dev-only fake sender in `backend/app/identity/auth.py` (FR-001, FR-002)
- [ ] T013 [US1] Consent records and `require_consent` dependency in `backend/app/identity/consent.py` (FR-003)
- [ ] T014 [US1] Key binding and revocation in `backend/app/identity/devices.py` (FR-004)
- [ ] T015 [US1] Sign-up, consent and key screens in `mobile/lib/identity/` (FR-004, FR-020)

## Phase 4: User Story 2, post and accept (P1)
- [ ] T016 [P] [US2] Tests including the two-workers race in `backend/tests/integration/test_jobs.py`
- [ ] T017 [US2] Post and nearby search in `backend/app/jobs/service.py` (FR-005, FR-006, FR-007)
- [ ] T018 [US2] Locked accept and `/me/assignments` with counterpart key in `backend/app/jobs/assignments.py` (FR-008, FR-009, FR-019)
- [ ] T019 [US2] Job screens and assignment cache in `mobile/lib/jobs/` (FR-007)

## Phase 5: User Story 3, offline attendance (P1)
- [ ] T020 [P] [US3] Tests for every sync result and reason in `backend/tests/integration/test_sync.py`
- [ ] T021 [US3] Sync endpoint, flags and rejection log in `backend/app/attendance/sync.py` (FR-011, FR-012)
- [ ] T022 [P] [US3] Local event store in `mobile/lib/attendance/store.dart` (FR-013)
- [ ] T023 [US3] QR offer and reply with PIN or biometric in `mobile/lib/attendance/exchange.dart` (FR-010, FR-011)
- [ ] T024 [US3] Background upload with backoff in `mobile/lib/attendance/uploader.dart` (FR-012, FR-013)
- [ ] T025 [US3] Two-phone offline test in `mobile/integration_test/offline_test.dart` (FR-010)

## Phase 6: User Story 4, approve and pay (P1)
- [ ] T026 [P] [US4] Tests for double approval, webhooks, retry, reversal and ledger balance in `backend/tests/integration/test_settlement.py`
- [ ] T027 [US4] `PaymentPartner` interface and mock in `backend/app/settlement/partner.py`
- [ ] T028 [US4] Approve, reject and state machine in `backend/app/settlement/service.py` (FR-014, FR-015, FR-017)
- [ ] T029 [US4] Outbox dispatcher in `backend/app/settlement/outbox.py` (FR-015)
- [ ] T030 [US4] Webhook verification and ledger postings in `backend/app/settlement/webhooks.py`, `ledger.py` (FR-016, FR-018)
- [ ] T031 [US4] Approval and payment status screens in `mobile/lib/attendance/approval.dart`

**Checkpoint**: MVP. Run `quickstart.md` steps 1 to 9.

## Phase 7: User Story 5, history (P2)
- [ ] T032 [P] [US5] Access-control tests in `backend/tests/integration/test_history.py` (FR-019)
- [ ] T033 [US5] History screen with read-aloud in `mobile/lib/history/` (FR-020)

## Phase 8: Polish
- [ ] T034 [P] Log redaction test in `backend/tests/unit/test_logging.py`
- [ ] T035 [P] Load test for the 800 ms target in `backend/tests/load/`
- [ ] T036 Run the 10-worker usability trial and record SC-001 and SC-005 in `specs/001-work-attendance-pay/trial.md`

## Dependencies
Setup → Foundational → US1 → US2 → US3 → US4. US5 can start after US2. Backend and mobile tasks in one story can run in parallel once the contract is fixed.
