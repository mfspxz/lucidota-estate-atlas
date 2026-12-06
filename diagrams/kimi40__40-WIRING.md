# Lucidota: 40-lane wiring register

Target contracts, not claims that these interfaces already exist. All 40 model requests are independent; the numbers below are integration waves only. Resolve each logical port to a real path/symbol/API at the frozen baseline; retain existing implementation names. Data/evidence/interface are cross-cutting services, not additional governing planes.

| Lane | Owner / placement | Required input | Produced contract | Consumers | Merge wave |
|---|---|---|---|---|---|
| 01 capability-db-ingest | Data/registry | source manifests, protected estate API | versioned capability records + ingest receipt | 13,19,30 | 1 |
| 02 plane-strategy | Strategy | operator signed intent, RFCs | frozen TaskSpec + acceptance digest | 03,10,06 | 1 |
| 03 plane-work-management | Work management | TaskSpec, capacity, ready predicates | durable work orders / pull queue | 10,11,05 | 2 |
| 04 plane-source-control | Source control | Git refs, scope policy | baseline digest + isolated candidate worktree | 09,10,36,38 | 1 |
| 05 plane-execution | Execution | verified DAG, scoped lease | effect request / staged candidate | 33,18,07 | 3 |
| 06 plane-authority | Authority | policy, principal, effect scope | lease + authorization decision | 11,18,33,05 | 1 |
| 07 plane-verification | Verification | candidate hash, frozen criteria | independent evidence + verdict | 38,16 | 3 |
| 08 plane-infrastructure | Infrastructure | resource inventory, service topology | bounded runtime and isolation policy | 33,35,11 | 1 |
| 09 disk-census | Source control | local read-only inventory tool outputs | disk/source census + gaps (no writes) | 01,04,10 | 1 |
| 10 prompt-compiler-skill | Work management | TaskSpec, source digest, model profile | sealed prompt/payload + skill | 11,03,39 | 2 |
| 11 exchange-admission | Work management / Exchange | work order, resource, lease policy | admission / claim + reservation | 05,12 | 2 |
| 12 exchange-completion | Work management / Exchange | claim, raw response hash, actual usage | idempotent completion / accounting | 16,26,03 | 2 |
| 13 capability-index | Data/registry | canonical capability records + contracts | indexed typed candidates | 14,15 | 2 |
| 14 router-compose | Execution | candidate ports, effect contracts | typed DAG + required discharge | 15,05,06 | 2 |
| 15 router-selection | Execution | compatible DAGs, measured costs | deterministic selection + refusal | 05,03 | 2 |
| 16 ledger-chain | Evidence | canonical events, signatures | append receipt + verification proof | 07,12,18,38 | 1 |
| 17 evidence-crypto | Evidence | typed evidence, role-specific keys | canonical signed envelope | 16,18,31,07 | 1 |
| 18 atomic-store | Authority / durable store | lease + mutation + expected revision | atomic commit or typed refusal | 16,01,19,26,27,32 | 1 |
| 19 layer2-binding | Data / Layer 2 | ontology, workflow, provenance events | bound provenance / graph projection | 14,20,21,28 | 2 |
| 20 layer4-docforge | Interface / Layer 4 | authorized queries, provenance | DocForge recalled context + citations | 10,34 | 3 |
| 21 graphapp-integration | Execution / organelle | typed graph request, graph snapshot | GraphApp computed result + fixture | 05,07,24 | 3 |
| 22 graphapp-numerics | Execution / organelle | numerical cases, external oracle | correct graph kernels + regression fixtures | 21,23,24 | 1 |
| 23 graphapp-performance | Execution / organelle | correctness baseline, workload | performance patch + benchmark plan | 21,36 | 2 |
| 24 babel | Verification / organelle | candidate, metamorphic transformations | counterexamples + invariant evidence | 07,36,40 | 2 |
| 25 lowland | Authority / deterministic checks | effect, policy, resource state | mandatory checks + fail-closed decision | 06,18,33,35 | 1 |
| 26 empirical-memory | Evidence / empirical memory | attempt intents, terminal observation | attempt record + denominator projection | 12,15,07 | 2 |
| 27 raw-ingestion | Data ingestion | approved raw source streams | sealed chunks + ingest checkpoints | 01,28,31 | 2 |
| 28 hypertimeline | Data / timeline | raw events, identity evidence | ordered timeline + provenance gaps | 19,20,34 | 3 |
| 29 identity-resolution | Data / identity | source identifiers, provenance | non-destructive resolution edges | 28,19,01 | 2 |
| 30 ontology | Data / ontology | GO-50/D-25/C-25 schema + versions | typed registry + migration contract | 01,13,19 | 1 |
| 31 cas | Infrastructure / storage | approved bytes, encryption policy | content-addressed sealed artifact ref | 16,27,04,07 | 1 |
| 32 multi-device | Infrastructure / sync | replica events, signed actor IDs | reconciled offline events / conflicts | 18,19,28 | 3 |
| 33 containment | Infrastructure / containment | lease, typed effect, runtime | sandboxed execution / deny event | 05,35,07 | 2 |
| 34 interfaces | Interface | operator request, authenticated identity | same typed service request via CLI/MCP/REST | 02,20,05 | 3 |
| 35 watchtower | Independent safety | health, lease, queue, heartbeats | revocation, stop, recovery alerts | 06,08,03,33 | 2 |
| 36 testwire | Verification | frozen candidate and suite IDs | actual test logs / exit / receipt | 07,38,40 | 2 |
| 37 build-repro | Source control / release | pinned source, toolchain and target | reproducible artifacts / SBOM | 38,07 | 3 |
| 38 release | Verification / release | evidence, discharge, scope and baseline | release approval or quarantine | 04,18,34 | 4 |
| 39 operational-dogfood | Work management / integration | real workflow + all integrated boundaries | unattended end-to-end execution receipts | 07,38,40 | 4 |
| 40 polaris-reconciliation | Verification / red team | Polaris findings, frozen gate criteria | independent closure matrix / veto | 07,38 | 4 |

## Integration rules
- The consumer IDs indicate interface/data dependencies, not call scheduling; feedback loops are legitimate at runtime, not circular crate dependencies. For each, identify the canonical owner and use an existing typed contract or propose one shared interface. Never import a consumer implementation into its producer merely to close a loop.
- Wave 1 freezes data, security, evidence and baseline contracts. Wave 2 connects compilation, admission, routing, indexing, deterministic checks and verification infrastructure. Wave 3 connects execution and end-user interfaces. Wave 4 performs independent system-level release tests. A blocked owner blocks its affected dependents; independently test unaffected components.
- Each edge must have an exact source/target symbol, schema version, authority, failure semantics, idempotency key (when applicable), source digest and at least one executable positive/negative test. Record these in the real integration registry; do not invent a competing registry.
- Shared-path overlap is expected (e.g. 01/13/30, 06/18/25, 05/33/34, 07/36/38). Preserve every patch independently, designate the owner above, merge only with actual conflict and invariant checks. No speculative compatibility shims.
- Every production write is mediated by its durable authority. Evidence signer, admission issuer, worker, verifier and release authority have distinct roles; the ledger is not a permission grant.
- If a candidate requires a new API, first determine if the existing capability already implements it. A proposed name below is a logical contract, not a mandate to add a crate.
