# ShramSamriddhi software design document

Dec 12, 2026 · @thiru

## Summary

ShramSamriddhi should be built as a work-record and benefits-enrolment platform that never holds workers' money. Licensed partners move and keep every rupee. This design is based on the [project repository](https://github.com/arumthi/ShramSamriddhi), which holds proposal documents and a sample script but no application code.

Several points in the current proposal cannot be built as written:

| Proposal says | Constraint | Design decision |
| --- | --- | --- |
| 5% of each wage goes to NPS-Lite or PM-SYM | NPS-Lite [stopped new enrolment in 2015](https://www.outlookmoney.com/retirement/invest/nps/nps-lite-swavalamban-scheme-stopped-enrolments-in-2015-what-options-subscribers-have). PM-SYM takes [fixed age-based amounts](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/mar/doc202534512301.pdf), not a percentage | Two separate pension tracks; the worker picks one |
| Workers can be auto-enrolled | PM-SYM and PMSBY both need the worker's own enrolment and debit consent | Assisted, consented enrolment |
| A wallet holds cash and pension balances | Holding others' funds is regulated activity | No wallet; show balances reported by banks and pension partners |
| Payments complete offline | A phone with no network cannot move money | Record work offline; pay after sync |
| A 1.5–3% contractor fee funds the pension match | On a ₹500 wage the fee is ₹7.50–15; a 5% match is ₹25 | Charge the match as a separate, visible line |

Legal points marked **to confirm** need advice from counsel or a partner before launch.

## Scope and requirements

The first release proves one loop: a contractor posts work, a worker does it, both confirm it, the wage is paid, and the worker enrols in one scheme.

**Users**

- **Worker:** low-literacy, budget Android phone, patchy network. May share a phone or have none.
- **Contractor:** posts jobs, records attendance, approves and pays.
- **Field agent:** helps with onboarding at a Farmer Producer Organization, Self-Help Group or Common Service Centre.
- **Operator:** reviews disputes, scheme rules and fraud flags.

**Functional requirements**

| ID | Requirement | Release |
| --- | --- | --- |
| F1 | Phone-number sign-up, language choice, voice prompts, consent capture | MVP |
| F2 | Job posting, nearby-job list, accept and cancel | MVP |
| F3 | Check-in and check-out that work offline, confirmed by both sides | MVP |
| F4 | Contractor approval and wage payment through a payment partner (sandbox) | MVP |
| F5 | Scheme eligibility check with reasons, and assisted enrolment hand-off | MVP |
| F6 | Work history the worker can view and share | MVP |
| F7 | Voluntary pension saving and contractor match | Pilot |
| F8 | Disputes, ratings, field-agent console | Pilot |
| F9 | Lender referral using consented work history | Later |

**Out of scope for now:** a stored-value wallet, cash-out, an in-house credit score, lending, AePS, feature-phone transactions, and a blockchain ledger.

## Regulatory constraints

These rules decide the architecture, so they come before it.

| Area | What applies | Design rule |
| --- | --- | --- |
| Payments | Non-bank payment aggregators need RBI authorisation and [₹15 crore net worth at application, ₹25 crore later](https://www.medianama.com/2025/09/223-explained-rbi-master-direction-payment-aggregators/) | Use an authorised partner and its escrow |
| Recurring debits | E-mandates need strong authentication to set up, a [24-hour pre-debit notice and easy withdrawal](https://amlegals.com/upi-autopay-and-recurring-payments-compliance-checklist-under-rbis-e-mandate-framework-2026/) | Worker sets a cap; batch savings weekly |
| PM-SYM | Age 18–40, income up to ₹15,000; [excludes EPF, ESIC and NPS members and income taxpayers](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/mar/doc202534512301.pdf) | Never enrol one worker in both PM-SYM and NPS |
| Flexible pension | [NPS e-Shramik](https://www.businesstoday.in/personal-finance/story/nps-without-a-fixed-minimum-how-zomato-swiggy-ola-uber-workers-can-build-retirement-savings-at-their-own-pace-549417-2026-08-17) lets platform workers and aggregators contribute irregular amounts | Preferred track for percentage saving. **To confirm:** do contractor-hired workers qualify? |
| Social security code | In force [since 21 November 2025](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2192463&reg=48&lang=2); aggregators owe 1–2% of turnover, capped at 5% of worker payouts, [once the rate and date are notified](https://www.taxmann.com/post/blog/analysis-aggregator-obligations-code-on-social-security) | **To confirm:** are we an aggregator? Budget for the levy |
| Wage deductions | Only [listed deductions, at most 50% of wages](https://www.advocatekhoj.com/library/bareacts/codeonwages/18.php) | Pay the full wage; save from the worker's own mandate |
| Aadhaar | Private firms need [government approval to run Aadhaar authentication](https://www.khaitanco.com/thought-leadership/Aadhaar-authentication-for-private-entities) | MVP uses DigiLocker or offline verification through a registered partner |
| Personal data | DPDP Rules notified November 2025; [main duties apply from May 2027](https://www.legal500.com/firms/237811-saga-legal/c-india/news-and-developments/the-privacy-timer-starts-now-analysing-the-dpdp-rules-and-its-18-month-countdown) | Build consent, erasure and breach reporting from day one |

**To confirm with counsel:** whether the contractor remains the employer for EPF, ESIC, minimum wage and injury liability, and what labour-supply licensing applies to the platform.

## Architecture

&#91;embedded content: system architecture · clients, backend modules, partners\]

A single modular service is enough for a pilot; split a module out only when its load or release cycle demands it. PostgreSQL covers job profiles, location search and idempotency, so the MVP drops the proposed MongoDB and Redis. Outbound calls to partners go through an outbox table, so a crash cannot lose or repeat them.

## Money flow and ledger

&#91;embedded content: money flow · wage path and saving path\]

**Settlement states:** `recorded → approved → payment_requested → paid`, with `rejected`, `disputed`, `failed` and `reversed` as exits. Only a signed partner webhook or a reconciliation file can mark a payment `paid`.

**Worked example, ₹500 day with 5% saving:** the worker receives ₹500. ₹25 joins the week's mandate debit, shown in advance. A contractor match, if agreed, is ₹25 billed separately; the sourcing fee is ₹7.50–15.

**Ledger rules**

- Double-entry and append-only; every entry set sums to zero.
- Amounts are integer paise.
- Corrections are new reversing entries, never updates.
- The ledger mirrors partner accounts; it is not a balance the worker can spend.
- A daily job reconciles it with aggregator and pension files and raises any mismatch.

**To confirm with partners:** how a match paid by a contractor reaches the worker's pension account, and whether irregular weekly debits are accepted.

## Attendance and offline sync

Offline mode records signed proof of work; it never promises payment. The proposal has the worker sign their own payout claim, so this design requires both sides.

1. When a job is accepted online, both phones cache the assignment and each other's public keys.
2. At check-in the contractor's app shows a QR code holding the assignment ID, a random nonce, the time, the wage and its signature.
3. The worker's app scans it, verifies it, and countersigns after device biometric or PIN. It shows a reply QR, which the contractor scans.
4. Check-out repeats the exchange. Both phones store the event as `PENDING_SYNC`.
5. Either phone uploads when it has network. Android WorkManager retries with backoff.
6. The server verifies both signatures and the assignment, then writes once.
7. The contractor approves the day, and settlement starts.

| Failure | Handling |
| --- | --- |
| Same event uploaded twice or by both phones | Unique `event_id` and unique (`assignment_id`, `event_type`); return the first result |
| Same key, different content | Reject with `409` and flag for review |
| Wrong device clock | Keep device time and server time; flag large gaps |
| Forged or replayed QR | Signature, nonce and assignment checks |
| Worker has no smartphone | Contractor records attendance; worker confirms by IVR or SMS code when in coverage |
| Lost or new phone | Revoke the old key; a field agent or OTP re-binds the new one |
| Contractor refuses to sign or approve | Worker files a dispute with their own record; operator reviews |

Private keys are generated on the phone in Android Keystore and never leave it. Synced events stay on the device as receipts for 90 days. The screen says **Work recorded** until the server confirms **Paid**.

## Data model and APIs

The core tables tie every payment back to signed proof of work.

| Table | Key fields | Constraint |
| --- | --- | --- |
| `user` | id, role, phone, language, status | unique phone and role |
| `worker_profile` | user\_id, birth\_year, occupation, income\_band, state, scheme flags | no Aadhaar number stored |
| `consent` | user\_id, purpose, notice\_version, granted\_at, withdrawn\_at | append-only |
| `device_key` | user\_id, public\_key, bound\_at, revoked\_at | one active per device |
| `job` | contractor\_id, location, skill, wage\_paise, date, headcount | wage at or above state minimum |
| `assignment` | job\_id, worker\_id, state | unique (job\_id, worker\_id) |
| `attendance_event` | event\_id, assignment\_id, type, device\_time, received\_at, payload, signatures | unique event\_id; unique (assignment\_id, type) |
| `settlement` | assignment\_id, gross\_paise, state, partner\_ref | unique assignment\_id |
| `ledger_entry` | txn\_id, account, amount\_paise, created\_at | append-only; txn sums to zero |
| `savings_mandate` | worker\_id, partner\_ref, cap\_paise, state | one active per worker |
| `scheme_rule` | scheme, version, effective\_from, rule, source\_url, reviewed\_by | versions never edited |
| `outbox` | id, topic, payload, attempts, sent\_at | drained by one worker process |

**API v1** uses JSON over TLS, short-lived access tokens and role checks on every object.

| Endpoint | Caller | Purpose |
| --- | --- | --- |
| `POST /v1/auth/otp`, `/v1/auth/verify` | all | sign in |
| `POST /v1/devices` | all | bind a signing key |
| `POST /v1/consents`, `DELETE /v1/consents/{id}` | worker | give or withdraw consent |
| `POST /v1/jobs`, `GET /v1/jobs?near=` | contractor, worker | post and find work |
| `POST /v1/jobs/{id}/assignments` | worker | accept |
| `POST /v1/sync/events` | worker, contractor | batch upload, result per event |
| `POST /v1/assignments/{id}/approve` | contractor | start settlement |
| `GET /v1/me/history`, `/v1/me/schemes` | worker | records and eligibility |
| `POST /v1/webhooks/payments` | partner | signed status updates |

Sample sync request:

```json
{
  "events": [{
    "event_id": "0192f3c1-7a2e-7c41-9d0a-5b1e2f6a9c10",
    "assignment_id": "asg_7841",
    "type": "check_out",
    "device_time": "2026-12-12T18:05:00+05:30",
    "wage_paise": 50000,
    "nonce": "b64...",
    "contractor_sig": "b64...",
    "worker_sig": "b64..."
  }]
}
```

Each event returns `accepted`, `duplicate` or `rejected` with a reason code, so one bad record never blocks the queue.

## Scheme matching engine

Eligibility is decided by versioned, human-reviewed rules, not by a model. AI is used only to translate, read aloud and understand spoken questions.

Each rule returns `eligible`, `not_eligible` or `need_info`, with reasons and the rule version. A worker is never auto-enrolled.

| Scheme | Core rule | Hand-off |
| --- | --- | --- |
| [PM-SYM](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/mar/doc202534512301.pdf) | Age 18–40, income up to ₹15,000, unorganised work; not EPF, ESIC, NPS or taxpayer. Worker pays ₹55–200 a month by entry age, matched by government | Common Service Centre |
| NPS e-Shramik | Platform worker (to confirm); not on the PM-SYM track | Pension partner |
| [Atal Pension Yojana](https://financialservices.gov.in/atal-pension-yojana) | Age 18–40 with savings account; [not an income taxpayer](https://www.business-standard.com/article/pf/income-tax-payers-can-no-longer-be-a-part-of-the-atal-pension-yojana-mof-122081100492_1.html) | Bank |
| [PMSBY](https://financialservices.gov.in/pmsby) | Age 18–70 with bank account; ₹20 a year; ₹2 lakh for death or total disability, ₹1 lakh for specified partial loss | Bank consent form |
| PM-KISAN | Landholding farmer family, subject to exclusions; landless labourers do not qualify | State verification |
| Construction welfare board | Registered construction worker; rules differ by state (to confirm) | State board |

The repository's sample `discover_eligible_schemes` script needs fixes before reuse. It omits PM-SYM's exclusions, marks schemes as auto-enrollable, and has no `need_info` result.

```python
def pm_sym(p):
    needed = ["age", "monthly_income", "unorganised", "epf", "esic", "nps", "taxpayer"]
    missing = [k for k in needed if p.get(k) is None]
    if missing:
        return ("need_info", missing)
    failed = []
    if not 18 <= p["age"] <= 40: failed.append("age")
    if p["monthly_income"] > 15000: failed.append("income")
    if not p["unorganised"]: failed.append("occupation")
    failed += [k for k in ("epf", "esic", "nps", "taxpayer") if p[k]]
    return ("not_eligible", failed) if failed else ("eligible", [])
```

A useful addition: verified attendance can produce a days-worked statement for construction board registration, if the state board accepts it.

## Security, privacy and quality targets

The main risks are fake work, fake workers and exposed personal data.

| Threat | Control |
| --- | --- |
| Ghost jobs to farm matches or work history | Verified contractors, paid-wage requirement, location and volume anomaly checks |
| Field agent or contractor controls a worker's account | Worker-owned phone number, payout only to an account in the worker's name, SMS or voice receipt |
| Account takeover | Rate-limited OTP, device binding, re-verification on payout change |
| Fake payment webhook | Signature check, replay window, reconciliation |
| Data leak | Field-level encryption for sensitive data, managed keys, no personal data in logs, audited operator access |

**Privacy:** ask for each purpose separately, in the worker's language with audio. Collect location only at job search and check-in. Offer export, correction and deletion; keep financial records as long as law requires. Workers under 18 cannot register.

**Proposed targets for the pilot**

| Quality | Target |
| --- | --- |
| Availability | 99.5% monthly |
| API response time | 95% under 800 ms |
| Offline operation | 7 days of attendance with no network |
| Duplicate payments | zero |
| Sync after reconnect | 95% within 5 minutes |
| Recovery | at most 15 minutes of data lost, restored in 4 hours |
| App | Android 8 or later, 2 GB RAM, download under 30 MB |
| Accessibility | every core task completable with audio and icons |

Monitor sync backlog, rejected signatures, stuck settlements, reconciliation mismatches and disputes older than 3 days.

## Build plan and acceptance tests

Eight weeks, matching the existing deck, is enough for a sandbox demo but not for a live money pilot.

| Weeks | Deliverable |
| --- | --- |
| 1–2 | Schema, sign-up, consent, job posting and acceptance |
| 3–4 | Signed QR attendance, offline queue, sync API |
| 5 | Settlement states, ledger, mock payment partner |
| 6 | Scheme rules with reasons, one regional language with audio |
| 7 | Contractor approval, work history, failure handling |
| 8 | Tests, demo video, usability trial with 10 workers |

**The demo is accepted when:**

- [ ] Two phones in flight mode complete check-in and check-out
- [ ] Uploading the same events five times creates one record and one payment
- [ ] A tampered wage or signature is rejected
- [ ] A failed payment shows as failed, never as paid
- [ ] The ledger balances after a reversal
- [ ] A worker who is an NPS member is shown as not eligible for PM-SYM, with the reason
- [ ] 8 of 10 trial workers check in without help

**Before a live pilot:** a signed payment partner, a pension partner, legal opinions on the open points, a security test, and one field partner with named sites.

## Submission corrections and open decisions

Fix these in the application form before anyone relies on it.

| Item | Problem | Suggested change |
| --- | --- | --- |
| Q4 development stage | Claims a tested functional prototype with sandbox integrations; no branch of the repository holds application code | Link the code and test evidence, or select Idea Stage and describe the planned prototype |
| Q7 partnerships | Answers yes but describes intended partner types | Name signed partners, or say they are planned |
| Q2, Q5 | NPS-Lite, percentage saving into PM-SYM, automatic enrolment | Use the tracks and consent flow above |
| Q6 metrics | 12,000 jobs against 5,000 beneficiaries is undefined; 35% to 60% is labelled a 25% increase in wage security | Define each measure; say 25 percentage points |
| Q1 worker count | Calls 400 million people daily wage earners | Say unorganised workers and cite a source; [31.78 crore were on e-Shram](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2286757&reg=3&lang=1) by July 2026 |
| Budget and name | Drafts show ₹27 lakh and ₹35 lakh, and both ShramSetu and ShramSamriddhi | Use one figure and one name |
| Wireframe | Shows a guaranteed 8.1% yield and a cash wallet | Remove both; NPS returns are market-linked |

**Open decisions**

- [ ] Which pension track comes first: PM-SYM assisted enrolment (suggested, no percentage saving) or NPS e-Shramik?
- [ ] Who funds the contractor match, and is it mandatory? A mandatory charge may deter contractors.
- [ ] Which state, sector and language for the pilot?
- [ ] Are we an aggregator, employer or labour intermediary in law?
- [ ] Which payment and pension partners will onboard a pre-revenue startup?
