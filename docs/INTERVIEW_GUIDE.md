# Claims Platform — Interview Guide

This guide is a project-grounded way to explain the Claims Platform in an interview. Adjust “I” statements to match the work you personally completed.

## 1. A 30-second introduction

> I built a claims-management platform for motor and property insurance. Claimants can register, submit and track claims; officers take claims from a work queue and assess them through a controlled lifecycle; managers view workload, liability exposure and performance reports. The backend uses Spring Boot services, PostgreSQL and Kafka. Claims-service owns the transactional claim data, while reporting-service builds a separate read model from claim events. An API gateway provides one entry point, and a React UI supports the role-based workflows.

## 2. A two-minute walkthrough

> The main design decision was to keep the claim lifecycle in one claims-service because submission, assignment, assessment and settlement share business rules and transactional data. Claim state changes go through a table-driven state machine, and the service records an append-only history entry for each action. The database uses optimistic locking to detect concurrent edits, and the officer queue uses a database lock with `SKIP LOCKED` so two officers picking work receive different claims.
>
> Manager reports have a different access pattern: they aggregate many claims and can tolerate a short delay. After a claim transaction commits, claims-service publishes a snapshot event to Kafka keyed by claim ID. Reporting-service consumes these events and idempotently updates its own projection, using a per-claim version to ignore duplicates or stale events. The gateway routes API calls to the owning service. Authentication uses signed JWTs, with role and ownership checks in the services.

## 3. Architecture and responsibilities

| Component | Responsibility | Data ownership |
|---|---|---|
| React frontend | Claimant, officer and manager screens; sends bearer tokens | Browser stores the access token |
| API gateway | Routes `/api/claims`, `/api/auth`, `/api/accounts` and `/api/reports`; aggregates API docs | None |
| Claims-service | Accounts, claim commands/queries, lifecycle rules, authorization, history and event production | `claims_db` |
| Kafka | Carries claim snapshots from the write side to consumers | `claim-events` topic |
| Reporting-service | Consumes snapshots and serves workload, exposure, performance and summary reports | `reporting_db` projection |
| PostgreSQL | Durable service-owned relational data | Separate logical databases for claims and reporting |

In Docker Compose, the gateway is exposed on host port 8080, claims-service on 8081 and reporting-service on 8082. Inside the Compose network, the applications use ports 8090, 8091 and 8092 and service DNS names such as `kafka:9092`.

## 4. Main user and data flows

### Submit and process a claim

1. A claimant registers or signs in. Claims-service verifies BCrypt password hashes and issues a signed JWT.
2. The authenticated claimant submits a claim through the gateway. Claims-service validates input, including that the incident date is not in the future, allocates a claim number from a database sequence, saves the claim and writes its history record in a transaction.
3. Once the transaction commits, a full claim snapshot is published to Kafka with the claim ID as its key.
4. An officer lists the unassigned queue or atomically picks the next claim. The selected claim is assigned and its status moves to `UNDER_REVIEW`.
5. The assigned officer may request information, assess, approve, reject or settle according to the state machine and business rules. The claimant may provide requested information or withdraw where allowed.
6. Each committed change creates history and another snapshot event. Reporting-service projects the latest version asynchronously; therefore reports may briefly lag behind claim changes.

### Produce management reports

The reporting consumer maps each Kafka snapshot to a row in `reporting_db`. Reports are SQL aggregates over that projection. Exposure is grouped by market, claim type and currency; values in different currencies are never added together. The report endpoints are manager-only.

## 5. Claim lifecycle and domain rules

```text
SUBMITTED --assign--> UNDER_REVIEW --request-info--> INFO_REQUESTED
                           ^                            |
                           +-------- provide-info -------+
                           |
                         assess
                           v
                        ASSESSED --approve--> APPROVED --settle--> SETTLED
                           |
                         reject
                           v
                        REJECTED

WITHDRAW is allowed from SUBMITTED, UNDER_REVIEW and INFO_REQUESTED.
REJECT is also allowed from UNDER_REVIEW.
```

The state machine is a pure, table-driven class, making transition rules independent of Spring and persistence. Additional rules include:

- Only the assigned officer can perform officer actions on a claim.
- Only the claimant can provide information or withdraw their own claim.
- Assessed amount must be positive and cannot exceed the claimed amount.
- Request-info, provide-info and reject actions require a note.
- Claim detail includes allowed actions so the UI can reflect server rules without becoming the security boundary.
- An approved claim remains outstanding exposure until settled.

## 6. Key design choices and trade-offs

### Why split claims and reporting?

Claims writes need transactional correctness and safe concurrent updates. Management reports perform broad aggregate reads. A separate reporting projection isolates those workloads and lets the two sides scale and evolve independently. This is a CQRS-style separation: the claims database is the authoritative write model; the reporting database is an asynchronously updated read model.

### Why Kafka instead of a synchronous reporting call?

Claim processing should not wait for a reporting query store to be available. Kafka decouples the services and allows additional consumers later. The consequence is eventual consistency: reports can lag briefly. REST remains appropriate when the caller needs an immediate answer, such as whether a claim action succeeded.

### Why snapshot events and versions?

Events carry enough state to update the projection without calling claims-service. Kafka keys by claim ID, preserving partition order for that claim. The consumer performs an idempotent upsert and ignores events with a version less than or equal to the stored version, which protects against duplicate or stale delivery.

### What consistency gap remains?

The publisher sends after the database transaction commits. That avoids publishing rolled-back changes, but a process crash between commit and send can lose an event. A transactional outbox (often with CDC such as Debezium) is the planned production improvement: save the event in the same database transaction, then relay it to Kafka with retry.

### How is concurrent work handled?

- JPA `@Version` provides optimistic locking. If two actors update the same claim concurrently, one update loses and receives a conflict rather than silently overwriting newer data.
- Queue pickup uses a database row lock with `FOR UPDATE SKIP LOCKED`, so concurrent officers skip rows already selected by another transaction.
- A PostgreSQL sequence generates claim numbers without relying on a racy `MAX(number) + 1` query. Sequences can have gaps, which is acceptable for identifiers.

### Why database per service?

Each service owns its schema and can change its persistence model without another service writing its tables. The reporting store is a projection, not a second authoritative claim database. PostgreSQL supports the transactional aggregate and row locking needed here; reporting could move to a specialized analytical store later if scale justified it.

## 7. Security explanation

- Claims-service owns accounts. Claimant self-registration is supported; an initial manager can be bootstrapped from environment variables, and managers provision officer accounts.
- Passwords are stored as BCrypt hashes. Login returns an HS256-signed JWT containing account identity and role.
- Claims-service and reporting-service validate JWTs locally using the same configured secret. Service-level checks enforce roles and record the authenticated actor ID, rather than trusting a client-supplied actor ID.
- Claimant lists are scoped to the authenticated claimant; officers see assigned work plus the unassigned queue; managers have broader claim access. Reports require the manager role.
- UI role-based navigation improves usability, but authorization remains enforced by backend services.

Current limitations to state clearly: shared HMAC key management, token revocation/rotation, password recovery and MFA are not implemented; the React app stores the token in local storage; the gateway CORS configuration is permissive. A production version should use an OIDC provider, managed secrets and key rotation, tighter CORS, rate limiting and appropriate browser session protections.

## 8. Liability and reporting semantics

Outstanding exposure is the assessed amount when present, otherwise the claimed amount, for non-terminal claims. Settled, rejected and withdrawn claims contribute zero. Reports group by currency so, for example, SGD and AUD amounts are not presented as one misleading total. Currency conversion would require an explicit FX source, rate timestamp and reporting policy.

Performance figures use settled/rejected claims and measure average resolution time from submission to closure. Explain the exact definition if asked; changing the business definition would require a deliberate product decision.

## 9. Likely interview questions

### “Why not split assessment and settlement into separate services?”

They mutate one claim aggregate and share its lifecycle invariants. Keeping them together avoids distributed transactions and a saga for a workflow that does not need independent deployment or scaling. I split the read/reporting workload because it has a genuinely different consistency and query profile.

### “What happens if Kafka is down?”

The reporting projection stops advancing, so reports become stale. Claim writes still commit because publishing happens after commit and is asynchronous. In the current implementation, a send failure is logged, but there is no durable retry/outbox, so events can be lost. An outbox plus monitored retry/DLT and consumer-lag alerts would make this robust.

### “Can a duplicate event corrupt the report?”

The consumer stores a version per claim. It ignores events whose version is not newer and upserts full snapshots, making replay and duplicate delivery safe for the projection.

### “How would you rebuild reporting data?”

Replay the retained claim event stream into an empty reporting database, or publish a fresh snapshot stream from claims data. This needs an explicit retention/replay strategy and operational tooling; it is a valuable next step, not something to overclaim as implemented.

### “How do you avoid two officers taking the same claim?”

The queue query locks the selected row with `SKIP LOCKED` inside a transaction. A concurrent picker skips that row and selects another. The claim is then assigned before the transaction completes.

### “Why eventual consistency for reports?”

Managers benefit from decoupled aggregate reads, while claim actions need immediate transactional answers. A short reporting delay is acceptable and explicitly surfaced as an architectural trade-off.

### “What would you improve first for production?”

I would close the database/Kafka dual-write gap with a transactional outbox, add integration and authorization tests using real PostgreSQL/Kafka containers, and improve delivery operations with retries, a dead-letter path, replay support, metrics and alerts. I would also replace shared-key JWT handling with managed OIDC and tighten edge security.

### “How would you test it?”

The repository has unit tests for the state machine and reporting logic. I would add tests for each allowed and forbidden transition, role/ownership checks, concurrent queue pickup and optimistic-lock conflicts, plus integration tests for migrations, event publishing/consumption and projection idempotency using Testcontainers. Contract tests should protect the event schema across services.

## 10. Honest scope and implementation status

Implemented in this repository: three Spring Boot deployables, React frontend, PostgreSQL migrations managed by Flyway, Kafka snapshot publishing/consumption, role-based JWT checks, claim lifecycle and history, reporting aggregates, Docker Compose setup, and an AWS deployment runbook.

Known gaps: the AWS runbook is documented but was not executed; the event publisher has a commit-then-publish dual-write gap; there is no consumer dead-letter/retry-topic strategy or schema registry; integration tests with PostgreSQL and Kafka are absent; document uploads, FX conversion, OIDC, and production observability/hardening remain future work. Be precise about these in an interview.

## 11. A concise closing summary

> The core of the project is a transactional claim workflow with explicit domain rules, plus an independently owned reporting projection fed asynchronously through Kafka. I focused on correctness under concurrent work, clear data ownership, role-based access and currency-safe reporting. The main production follow-up is making event delivery durable with an outbox, then strengthening integration testing and operational visibility.

## 12. Quick revision checklist

- Can I draw the gateway → claims-service → Kafka → reporting-service flow?
- Can I explain each claim status transition and who is allowed to make it?
- Can I describe optimistic locking versus `SKIP LOCKED`?
- Can I explain why reports are eventually consistent and where events can be lost today?
- Can I state how authorization differs for claimant, officer and manager?
- Can I explain why exposure is grouped by currency?
- Can I name implemented behavior separately from planned improvements?
