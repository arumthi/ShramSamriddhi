# Feature Specification: Work, Offline Attendance and Wage Payment

**Feature directory**: `specs/001-work-attendance-pay`  
**Created**: 2026-12-12  
**Status**: Draft  
**Input**: A contractor posts a day's work, a worker does it, both confirm it (even with no network), and the wage is paid through a partner.

## User Scenarios & Testing

### User Story 1: Sign up and give consent (Priority: P1)
A worker or contractor signs up with a phone number, picks a language, consents, and binds their phone.

**Why this priority**: Nothing else can be trusted without identity, consent and a signing key.
**Independent Test**: A new phone completes sign-up and can call an authenticated endpoint.

**Acceptance Scenarios**:
1. **Given** a new number, **When** the correct OTP is entered and the person is 18 or older, **Then** an account is created.
2. **Given** a date of birth showing under 18, **When** sign-up is submitted, **Then** it is rejected and no profile is kept.
3. **Given** a signed-in user without the `work_records` consent, **When** they try to accept or post a job, **Then** it is refused with `consent_required`.
4. **Given** a user with a bound phone, **When** they bind a new one, **Then** the old key is revoked.

### User Story 2: Post and accept a job (Priority: P1)
A contractor posts work for a date; a nearby worker accepts.

**Why this priority**: It creates the assignment that attendance and pay refer to.
**Independent Test**: A posted job appears to a nearby worker and can be accepted once.

**Acceptance Scenarios**:
1. **Given** a wage at or above the configured minimum, **When** a contractor posts a job, **Then** workers within 10 km see it.
2. **Given** a wage below the minimum, **When** it is posted, **Then** it is rejected with `below_minimum_wage`.
3. **Given** one open place and two workers accepting at once, **When** both requests arrive, **Then** exactly one succeeds.
4. **Given** an accepted assignment, **When** either app next syncs, **Then** it holds the other party's public key and the wage.

### User Story 3: Record attendance offline (Priority: P1)
At the site, both phones record check-in and check-out by exchanging QR codes, and upload later.

**Why this priority**: Rural network gaps are the core problem this product solves.
**Independent Test**: Two phones in flight mode check in and out; after reconnecting, the server holds one of each.

**Acceptance Scenarios**:
1. **Given** both phones offline with a synced assignment, **When** the worker scans the contractor's code and confirms with PIN or biometric, and the contractor scans the reply, **Then** both phones show "Work recorded" and queue the event.
2. **Given** a queued event, **When** either phone regains network, **Then** it uploads without user action.
3. **Given** an event already accepted, **When** it is uploaded again by either phone, **Then** the result is `duplicate` and nothing changes.
4. **Given** a changed wage or signature, **When** it is uploaded, **Then** it is rejected and flagged.
5. **Given** a batch with one bad event, **When** it is uploaded, **Then** the good events are still accepted.

### User Story 4: Approve and pay (Priority: P1)
The contractor approves the day and pays; the worker sees the true payment state.

**Why this priority**: Without pay there is no reason to use the app.
**Independent Test**: With the mock partner, an approved day reaches `paid` once, and a failed one shows `failed`.

**Acceptance Scenarios**:
1. **Given** a checked-out assignment, **When** the contractor approves it twice, **Then** one settlement exists.
2. **Given** a requested payment, **When** a valid success webhook arrives, **Then** it becomes `paid` and the ledger balances.
3. **Given** a requested payment, **When** a failure webhook arrives, **Then** it shows `failed` and can be retried.
4. **Given** a webhook with a bad signature or a stale timestamp, **When** it arrives, **Then** it is rejected and nothing changes.
5. **Given** a `paid` settlement, **When** a reversal arrives, **Then** reversing entries are added and the state is `reversed`.

### User Story 5: View work history (Priority: P2)
A worker sees days worked and payment states, and hears them read aloud.

**Why this priority**: It builds trust and is the base for later scheme and credit features.
**Independent Test**: After a paid day, history shows date, employer, wage and state.

**Acceptance Scenarios**:
1. **Given** past assignments, **When** the worker opens history, **Then** each shows date, contractor, wage and state.
2. **Given** another worker's account, **When** they request these records, **Then** access is refused.

## Edge Cases
- Check-out uploaded before its check-in: rejected as `missing_check_in`, marked retryable.
- Phone clock wrong: both times are kept; an event dated outside the job date, or more than 10 minutes ahead of receipt, is flagged.
- Key revoked (lost phone): events received afterwards and signed by that key are rejected and queued for review.
- One phone never reconnects: the other phone's upload is enough.
- Contractor never approves: the assignment stays `checked_out`; the worker sees "Waiting for approval".
- Phone never synced the assignment before going offline: QR exchange is blocked with a clear audio message.

## Requirements

### Functional Requirements
- **FR-001**: System MUST authenticate by phone OTP with rate limits (5 attempts per code, 3 codes per 15 minutes).
- **FR-002**: System MUST reject registration of anyone under 18.
- **FR-003**: System MUST record consent per purpose with notice version and time, and allow withdrawal.
- **FR-004**: System MUST allow one active signing key per user; the private key MUST NOT leave the phone.
- **FR-005**: Contractors MUST be able to post a job with location, skill, date, headcount and daily wage.
- **FR-006**: System MUST refuse wages below the configured minimum.
- **FR-007**: System MUST list open jobs within a radius (default 10 km).
- **FR-008**: System MUST NOT accept more workers than the headcount.
- **FR-009**: An assignment MUST cover one worker, one job and one calendar day.
- **FR-010**: Apps MUST record check-in and check-out with no network.
- **FR-011**: Every event MUST carry both signatures over the same canonical bytes.
- **FR-012**: Sync MUST be idempotent and report a result per event.
- **FR-013**: Unsynced events MUST survive app restart and be retried with backoff for at least 7 days.
- **FR-014**: Only the job's contractor may approve or reject, and only after check-out. A rejection needs a reason.
- **FR-015**: System MUST create at most one settlement per assignment.
- **FR-016**: Payment state MUST change only through a verified webhook or reconciliation.
- **FR-017**: The worker MUST receive 100% of the wage; the platform fee is charged to the contractor on top.
- **FR-018**: System MUST keep an append-only double-entry ledger.
- **FR-019**: Workers MUST see only their own history and contractors only their own jobs.
- **FR-020**: Worker screens MUST offer icons and audio in the chosen language.

### Key Entities
User, Consent, DeviceKey, Job, Assignment, AttendanceEvent, Settlement, LedgerEntry. See `data-model.md`.

## Success Criteria
- **SC-001**: 8 of 10 trial workers check in without help.
- **SC-002**: Zero duplicate settlements when every request is sent five times.
- **SC-003**: 95% of queued events sync within 5 minutes of reconnecting.
- **SC-004**: Attendance works for 7 days without network.
- **SC-005**: A check-in exchange takes under 30 seconds.

## Assumptions
- Both parties have an Android 8+ smartphone. A no-smartphone path is deferred.
- The MVP uses a mock payment partner and fake data only.
- One pilot state, one regional language plus English.

## Out of scope
Wallet or cash-out, pension saving, contractor match, lending, credit score, ratings, dispute console, Aadhaar, feature phones.

## Open questions (none block the sandbox MVP)
- [NEEDS CLARIFICATION: pilot state, language and its minimum-wage table]
- [NEEDS CLARIFICATION: who is the legal employer, and what EPF, ESIC, injury and labour-supply duties follow]
- [NEEDS CLARIFICATION: which authorised payment aggregator, and its webhook format]
