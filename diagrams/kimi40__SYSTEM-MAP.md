# Lucidota — engineering wiring specification

Status: proposed target derived from estate reports, not an inspected live topology. `SYSTEM.svg` is the authority/data-flow map; `40-PLACEMENT.svg` locates every lane; `40-WIRING.md` and `wiring.json` specify each lane's producer, consumer and integration wave. Editable DOT sources are included. All 40 calls start independently against one frozen revision. Do not mistake integration dependencies for inference dependencies.

## System anatomy

| Plane | Owns | May not own | Production boundary |
|---|---|---|---|
| P1 Strategy | operator intent, requirements, policy objectives, acceptance baselines | execution, evidence certification, policy bypass | authorized versioned intent |
| P2 Work management | ready queue, demand, WIP, prompt compilation, scheduling, Exchange coordination | raw secrets, mutation grants, product release | durable work order and resource claim |
| P3 Source control | source snapshot, candidate custody, scoped worktrees, build provenance | arbitrary merge or release | immutable baseline and authorized candidate ref |
| P4 Execution | deterministic router, typed DAG, isolated workers, independent organelles | self-authorization, direct canonical writes, self-certification | leased effect through protected interface |
| P5 Authority | default-deny, capability leases, scope, expiry, revocation, mutation gate | generating work for itself, marking claims verified | complete mediation at the actual durable resource |
| P6 Verification | independent tests, reproducibility, counterexamples, release recommendation and independently authorized acceptance | expanding worker permissions, rewriting acceptance criteria | candidate-bound discharge; separate release principal |
| P7 Infrastructure | runtime, sandbox, CAS, replicas, deployment, independent safety | business or application authority by host privilege | least-privilege process/resource boundary |

Cross-cutting services are not extra governing planes. Data services hold canonical capability, ontology, provenance, raw records and timeline projections. Evidence services record signed events, actual attempts and test observations. Interfaces (CLI/MCP/REST/DocForge) expose equivalent typed operations and read projections. Proof Ledger is append-oriented evidence, not a general-purpose permission system. Watchtower must be separately supervised and able to veto without relying on the worker or governor it is stopping; it may revoke, not grant new business permissions.

### Four logical layers

- Layer 1: existing core/runtime and evidence primitives; canonical encoding, identities, typed execution and sealed artifacts.
- Layer 2: provenance graph, ontology, workflow specification, capability binding and projections.
- Layer 3: default-deny policy, CapabilityLeaseBroker, MutationGate and deterministic enforcement at each protected resource. A lower-numbered layer is not exempt from authorization.
- Layer 4: DocForge, recall, interfaces and operator-facing composition. Read-only retrieval does not imply write permission; retrieval must respect scope.

These layers are module/dependency abstractions. Planes are authority boundaries. They are orthogonal: Layer 3 is not the only place enforcement code may run. Storage must verify authority itself; simply calling a trusted engine before an unguarded store is a bypass.

## Logical contracts (bind to existing source, do not invent parallel crates)

| Contract | Producer → consumer | Minimum content / enforcement |
|---|---|---|
| Intent | operator/strategy → work | principal, intent ID, requirements revision, scope, acceptance digest; signed or otherwise authenticated by existing authority |
| SourceSnapshot | source custody → compiler/verifier | revision, dirty-state disposition, manifest digest, paths and hashes, approval to transmit |
| CapabilityContract | estate registry → capindex/router | canonical ID/version, typed ports, effects, failure states, required discharge, provenance; UNKNOWN never compatible |
| WorkOrder | work → authority/Exchange/runtime | stable ID, intent, scope, baseline, exact input hash, resource limits, requirements and acceptance |
| Lease | authority → protected effect | principal, audience, operation, resource, input/contract binding, expiry, revocation identity and replay controls |
| InferenceRequest | compiler → Exchange | exact model, payload bytes/hash, context hashes, approved data scope, max effort and budget, attempt ID |
| Claim/Complete | Exchange ↔ claimant | existing durable IDs, lease, provider request correlation, response hash, observed model, usage/UNKNOWN and terminal status |
| Candidate | worker → quarantine | baseline, complete patch, artifact hash, test plan, limitations; no release authority |
| Observation | actual runner → evidence | command/tool version, candidate hash, fixture, exit, output hash, time, signer; model predictions are separate |
| Discharge | authorized verifier → release gate | specific invariant, scope, candidate/input digest, test evidence, authority identity, freshness/replay controls |
| Commit | release/authority → durable store | target, expected revision, idempotency key, validated lease and discharge where required, canonical payload |
| CommitReceipt | durable store → ledger/projections | outcome, committed revision, mutation ID, transaction linkage; transactional outbox/reconciliation if ledger is separate |
| Veto | Watchtower → admission/runtime/store | independently authenticated revocation/stop signal; recovery uses existing authority |

Never treat a receipt signature as evidence that its signer has discharge authority. Never make a read-only projection or UI an alternative canonical write path. Validate expected revision and authorization in the same effect boundary as the write, including all public endpoints. If two stores cannot participate in one atomic transaction, use an existing durable outbox/idempotent reconciliation protocol and explicitly expose pending/UNKNOWN states. Do not claim distributed exactly-once semantics.

## Runtime lifecycle

1. Authenticate intent. Freeze requirements and baseline. Derive ready work against downstream demand.
2. Retrieve versioned capability records; index filters by typed input/output, effect and scope. Compose a DAG, reject invalid types and unmet discharge, select deterministic Pareto/tie-break policy. A proposal is not verified data.
3. Acquire a scoped lease for each effect. Lowland checks always run where applicable. Independent safety can revoke or stop admissions.
4. Deterministic work stays local. Only a genuinely generative task goes through prompt compiler → Exchange → vault-bound claimant → approved provider. Raw output is sealed, usage accounted from API, no model grants authority.
5. Stage outputs, independent verification executes actual tests and records counterexamples. BABEL transforms representations; GraphApp provides graph computation; Testwire runs actual suites. Quarantine any failed/unknown critical gate.
6. Release principal accepts only bound evidence from authorized verifier(s). Protected store checks lease/policy/discharge/revision at commit. Ledger and read models reconcile. Nothing from an LLM bypasses the gate.
7. Recover after crashes using persisted state and authoritative readback, not conversational memory. Reconciliation and telemetry are read-only unless an authorized correction is issued.

## Worked workflow A — the 40-way campaign itself

```mermaid
flowchart TD
 A[Operator intent 02] --> B[Freeze baseline 04 and census 09]
 B --> C[Compile 40 independent payloads 10]
 C --> D[Durable batch 03 / Exchange admission 11]
 D --> E[Existing claimant pool: up to 40 concurrent calls]
 E --> F[Kimi K3.1 Pro: 40 independent candidate responses]
 F --> G[Seal raw output and actual usage 12 / 16 / 31]
 G --> H[Isolated candidate staging 04 / 33]
 H --> I[Independent Testwire 36 / BABEL 24 / prosecution 40]
 I --> J{Release authority 38}
 J -->|pass + authorization| K[Protected merge / commit 06 / 18]
 J -->|failure or unknown| L[Quarantine, retain evidence]
 K --> M[Ledger / operational dogfood 39]
```

Example: lane 14 proposes router composition changes. Muse checks candidate scope, runs public-interface counterexamples, then checks integration with 13/15/05/06. Kimi cannot create a proof by saying it passed. A 429 or ambiguous completion is recorded and reconciled through Exchange; no blind retry. Lane 10 is not a prerequisite for the initial campaign; its accepted compiler becomes the issuance path for future campaigns only.

## Worked workflow B — capability database ingestion (no LLM by default)

```mermaid
flowchart LR
 A[Approved source manifests 09] --> B[RawStore 27 / CAS 31]
 B --> C[Parse + normalize 30 / identity 29]
 C --> D[Canonical protected ingest 01 / 18]
 D --> E[Readback reconciliation 07 / 16]
 E --> F[Capindex 13 / Layer 2 19]
 F --> G[Router 14 / DocForge 20]
```

An existing repository manifest yields 103 observed capabilities, or whatever the actual census proves. Preserve source records and duplicate identity relationships. Exact IDs and deterministic schema validation suffice for ordinary entries. Ambiguous prose-to-contract extraction can request a Kimi proposal via 10/11/12; it enters quarantine until source-linked structural validation. Re-ingesting the same source produces no duplicate canonical entities. Receipt contains actual expected/committed/missing/extra counts, schema version, readback and integrity result. Do not elevate historical 103 or 275 counts to present truth.

## Worked workflow C — graph calculation with metamorphic test

```mermaid
flowchart LR
 A[Typed graph request 34] --> B[Capindex 13 / router 14 15]
 B --> C[Lease 06 / Lowland 25]
 C --> D[GraphApp 21 22 23 in runtime 05]
 D --> E[BABEL 24 / numeric oracle 36]
 E --> F[Evidence 07 16]
 F --> G[Result to caller or authorized commit 18]
```

Example: personalized PageRank on a weighted graph with isolated seeds. Route to the verified algorithm supported by the graph assumptions, check numerical residual and mass, permute IDs and edge order, compare with an independent oracle. Return the computed result and provenance. No LLM is needed. If no compatible capability exists, return typed refusal; an optional model-generated algorithm proposal cannot become executable until reviewed and verified. GraphApp remains independently callable when Lucidota is offline.

## Worked workflow D — historical reconstruction / DocForge

```mermaid
flowchart LR
 A[Approved original events 27] --> B[Seal source bytes 31]
 B --> C[Identity edges 29 / ontology 30]
 C --> D[Hypertimeline 28 / provenance 19]
 D --> E[Authorized query 20 34]
 E --> F[Deterministic chronological output]
 F --> G[Optional LLM summary via Exchange]
 G --> H[Source-linked proposal, not original evidence]
```

Example: query June 24 for a specified year. Return original messages and timestamps with gaps/duplicates/timezone ambiguity disclosed. Use deterministic ordering and source hashes; no synthetic event reconstruction. Optional Kimi summarizes only the approved retrieved records and cites source IDs. Missing events remain UNKNOWN, not invented. Offline multi-device ingest 32 preserves divergent observations until authorized reconciliation; no destructive conflict resolution.

## Worked workflow E — user request to modify a product

An operator issues a feature requirement through 34→02. Work management resolves repository and dependency scope using 04/09/13. If the change requires generation, 10 compiles a Kimi work order and Exchange dispatches it. Candidate arrives in quarantine, 05/33 execute authorized isolated checks, 36 records actual results, 07/24/40 independently challenge, 38 accepts or rejects, 37 produces reproducible binaries, 06/18 mediate promotion. A product may be deployed only by its existing authorized release path; a signed model output is never a deployment token. No single product owns shared organelles.

## Worked workflow F — service crash during remote inference

Watchtower (35) observes claimant disappearance, revokes/halts only according to policy, and records the actual outstanding claim. Durable Exchange state (11/12) identifies whether admission, claim, provider submission, response sealing or completion occurred. Read back provider status where the existing contract allows; record UNKNOWN when remote outcome cannot be established. Do not issue the same logical job blindly. Reconcile an already sealed response without new inference, then independently verify candidate. Test by killing the process and rebooting; confirm resume without chat, no duplicate settlement, and no lost partials. Monitor itself has no power to declare the candidate safe.

## Mandatory negative acceptance cases

- Direct store write without lease, stale revision, wrong audience, forged or replayed discharge: reject before state changes.
- Worker attempts to promote its own candidate or alter a baseline: reject.
- Valid signature from unauthorized verifier: reject; incompatible typed ports or UNKNOWN contract: reject.
- Crash between durable intent and external call; crash between completion and ledger publication: reconcile from authority, preserve ambiguity.
- Worker/monitor/governor loss and expired lease: independent stop survives, recovery remains bounded.
- Missing provider usage: UNKNOWN; wrong model or canary: quarantine; context/prompt hash mismatch: no admission.
- Disable LLMs: deterministic ingestion, graph compute, recall, maintenance, and existing authorized workflows still run.
- Shut down Lucidota: independently usable organelles continue, subject to their own authority and resource rules.

## Actual integration receipt required per edge

`producer_symbol`, `consumer_symbol`, `canonical_owner`, `source_commit`, `schema_digest`, `lease_scope`, `effect_boundary`, `positive_test_receipt`, `negative_test_receipt`, `failure_semantics`, `observed_result`, `evidence_ref`, `status`. These are logical fields for the existing registry/ledger, not permission to create a new one. Missing binding is UNKNOWN. Do not freeze on architecture drawings or package tests alone.
