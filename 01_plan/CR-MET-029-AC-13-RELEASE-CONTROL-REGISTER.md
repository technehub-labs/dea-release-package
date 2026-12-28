# CR-MET-029 AC-13 — Party Identity Release Control Register

**Status:** Release-control framework approved with conditions; production go/no-go deferred  
**Decision authority:** Emmanuel A. Otchere (`emmanuel-a-otchere`)  
**Authority appointment:** [dea-release-package#2, comment #8146337529](https://github.com/technehub-labs/dea-release-package/issues/2#issuecomment-8146337529)  
**Framework approval:** [dea-release-package#2, comment #8146361932](https://github.com/technehub-labs/dea-release-package/issues/2#issuecomment-8146361932)  
**As-of:** 2026-12-28

## 1. Authority and scope

Emmanuel A. Otchere is the designated AC-13 decision authority for cross-catalogue dependency coordination, scoped owner dispositions, acceptance of the CR-MET-031 dependency evidence, compatibility-window and version-pin decisions, qualification/rollback controls, and the eventual AC-13 production go/no-go.

This is an explicit AC-13 appointment, not an inference from repository ownership or issue assignment. It does not mean that technical evidence is complete, nor does it authorize migration, backfill, Party conversion, canonical write-path switch or consumer cutover.

## 2. Seven decisions and accountable controls

| ID | Decision / accountable authority | Required evidence and acceptance |
|---|---|---|
| D1 | Authority and affected-owner set — Emmanuel A. Otchere | Named AC-13 authority; scoped owner decisions linked below; every unresolved subject explicitly deferred; no approval inferred from repository ownership. |
| D2 | Compatibility window — Emmanuel A. Otchere | Start only after approved baseline, adapter readiness and affected-owner decisions. Proposed minimum: 30 calendar days and two successful consumer release cycles, whichever is later. Extension for any unqualified consumer, unresolved discrepancy or missing approval. Closure requires 100% consumer qualification, zero unexplained dual-read disagreement and a separate closure decision. The duration is proposed and is not binding until expressly confirmed in the window decision. |
| D3 | Ordered release — Emmanuel A. Otchere | Baseline freeze → metamodel contract → runtime persistence/legacy adapter → Actors/Stakeholders → EcosystemActor allocation/bootstrap → Value Streams → Digital Identities → nine Information Models → coordinated qualification → separate go/no-go. Parallel owner review is permitted only where no unqualified upstream dependency is crossed. |
| D4 | Dual-read/write and projection — Emmanuel A. Otchere | Canonical semantic model is authoritative; one governed write service; legacy `external_references` remain readable during compatibility; any legacy projection is idempotent, replayable and observable. Ambiguous/conflicting targets remain unresolved; no heuristic selection. |
| D5 | Qualification — Emmanuel A. Otchere | Versioned snapshots; exact-set and referential-integrity reports; canonical ID/lifecycle/history preservation; temporal/provenance checks; restart/recovery; atomicity; concurrent uniqueness; collision/ambiguity reports; dual-read agreement; 100% affected-consumer regression pass; owner decisions linked. |
| D6 | Rollback — Emmanuel A. Otchere | Named operator before release; tested trigger and restoration sequence; restore last approved legacy read path; verify all consumers; preserve canonical IDs, source evidence, conflicts, provenance and temporal history. |
| D7 | Version pins — Emmanuel A. Otchere | One approved immutable manifest with full commit SHAs, semantic versions, metamodel pins, consumer pins, qualification evidence and approval links. Floating branch references are not deployment pins. |

## 3. Owner disposition decisions

The following decisions were recorded by Emmanuel A. Otchere under the AC-13 authority appointment.

| Scope | Decision | Record |
|---|---|---|
| Actors — 6 records | Approved with conditions. Preserve all six IDs and records. Customer/Supplier are served-subject archetypes, not performer assignments. Employee's performer aspect remains a separate Role/participation assertion. No Party inference. | [dea-catalog-actors#30](https://github.com/technehub-labs/dea-catalog-actors/issues/30#issuecomment-8146356896) — owner review closed. |
| Value Streams — 10 CR-VS-09 mappings | Approved with conditions. Preserve all ten references; do not infer Party identity or stage-level `actor_refs`. Typed served-subject adoption remains gated on qualified metamodel contract. | [dea-catalog-value-streams#28](https://github.com/technehub-labs/dea-catalog-value-streams/issues/28#issuecomment-8146357559) — owner review closed. |
| Stakeholders — 23 records | Approved with conditions. Twelve active role-class records: no change/no Party association on role class. Eleven retired records remain retired. Five candidate LegalOrganization associations await canonical Party inventory and authoritative subject/duplicate verification; six composite or boundary-ambiguous cases remain deferred. | [dea-catalog-stakeholders#29](https://github.com/technehub-labs/dea-catalog-stakeholders/issues/29#issuecomment-8146358193) — owner review closed with unresolved associations explicitly deferred. |
| Digital Identities | Subject contract approved with conditions: exactly one subject per valid assertion; eligible subject Party or explicitly eligible non-Party Actor; no direct Stakeholder/EcosystemActor subject; preserve history on reassignment. Zero-record catalogue; no migration. | [dea-catalog-digital-identities#4](https://github.com/technehub-labs/dea-catalog-digital-identities/issues/4#issuecomment-8146358840) — contract review closed; implementation gated. |
| Information Models — 9 | Approved current attribute-set baseline and no generic Party/person/organization fields or schema change. Each model retains its domain subject; any future Party grounding requires a separate typed, evidence-backed model decision. | [dea-catalog-information-models#15](https://github.com/technehub-labs/dea-catalog-information-models/issues/15#issuecomment-8146359700) — nine-model review closed. |
| EcosystemActors | Dedicated catalogue allocation approved in principle; Emmanuel A. Otchere appointed AC-13 accountable owner/approver. Repository/bootstrap, namespace, receiver and conformance work remain open; no record-level approval yet. | [dea-governance#76](https://github.com/technehub-labs/dea-governance/issues/76#issuecomment-8146360474) — implementation dependency remains open. |

Closing an owner-review issue records completion of the scoped decision, not completion of implementation, migration or unresolved Party association work.

## 4. CR-MET-031 runtime/interoperability dependency

The backend-neutral logical persistence and legacy compatibility contract is approved with conditions under [dea-metamodel#247](https://github.com/technehub-labs/dea-metamodel/issues/247#issuecomment-8146361257).

Required implementation and qualification:
- persistence port/repository and unit-of-work beneath `InteropRegistry`;
- durable storage of `ExternalSystem`, `ExternalIdentifier`, `EntityResolution`, `KnowledgeConflict` and `AuthorityPolicy`;
- atomic compound writes, source-scoped uniqueness across overlapping valid-time intervals, stable IDs, stale-write protection and temporal/provenance history;
- deterministic dual-read compatibility for legacy `external_references` on Actor, Stakeholder and EcosystemActor;
- one governed write path; idempotent/replayable legacy projection only if required;
- read-only collision inventory before backfill; no automatic resolution of ambiguous, malformed or conflicting references;
- restart/recovery, concurrent uniqueness, overlapping/adjacent validity intervals, failure injection, stale update, idempotent replay, dual-read, divergent-target, projection outage/recovery, rollback and history-preservation tests.

No persistence backend is selected by the logical-contract approval. Backend selection requires a separate evidence-backed assessment. The issue remains open until implementation and qualification pass.

## 5. Provisional immutable source baselines

These are observed `main` commit SHAs on 2026-12-28. They are **provisional source baselines**, not approved deployment pins, release tags or evidence of qualification.

| Repository | Observed commit SHA | Treatment |
|---|---|---|
| `dea-metamodel` | `49133f43a74d6069f1e8964bf3ba64b44177fb73` | Contract baseline; metamodel version reference 1.0.0; CR-MET-031 qualification open. |
| `dea-catalog-actors` | `357bfb5a7b0fedfb909834e8df8f4cf9dd530964` | Six-record source baseline. |
| `dea-catalog-value-streams` | `717ac964f9c4f5a195138ab738ff99e7f5bf92c2` | Ten-mapping source baseline; current records pin metamodel 1.0.0. |
| `dea-catalog-stakeholders` | `52ea27bb9bdf654411b612bb4c7b26a307232273` | 23-record source baseline; current pointer records metamodel 1.0.0. |
| `dea-catalog-digital-identities` | `18de63339f1fe3ce433c70d7ce147bb5ef1845d7` | Empty-catalogue baseline. |
| `dea-catalog-information-models` | `aed8a1280c7fc56963b6eb182cd2f78c54a0464e` | Nine-model source baseline. |
| `dea-release-package` | `59143afab06ed72444a7e96c5a76e3668e10f5aa` | Planning baseline before this register PR. |
| EcosystemActor catalogue | Not allocated/created | No pin can be assigned until repository/bootstrap decision is implemented. |
| Runtime implementation | Not yet qualified | Record exact implementation SHA and adapter version after #247 work. |

Before any release, refresh all SHAs, record semantic versions and dependent catalogue pins, and obtain explicit approval of the complete release manifest. Any baseline drift requires impact assessment and requalification of affected evidence.

## 6. Qualification thresholds

A release candidate must satisfy all of the following:
- 100% of scoped source/target records accounted for; zero unexplained exact-set differences.
- Zero dangling, invalid or out-of-scope references.
- 100% preservation of existing canonical IDs, lifecycle states and temporal/provenance history, except explicitly approved changes.
- All five interoperability entity classes survive restart and recovery.
- Zero partial compound registrations under injected failures.
- Zero duplicate canonical identifiers under concurrent registration.
- Zero ambiguous legacy references silently assigned to a target.
- Zero unexplained dual-read disagreements.
- 100% of affected consumer regression suites pass against pinned versions.
- All required owner dispositions and authority references are linked.

Green CI is necessary but does not replace semantic disposition or the release decision.

## 7. Non-destructive rollback

**Triggers:** unapproved identity/ID change; lost or corrupted evidence/history; introduced invalid reference; ambiguous target auto-selection; restart/recovery or atomicity failure; concurrent uniqueness failure; consumer regression or dual-read discrepancy; unauthorized write-path/cutover; premature loss of legacy reads; missing/invalid approval.

**Sequence:**
1. Stop rollout, canonical write-path changes and migration/projection jobs.
2. Capture deployed SHAs, configuration, snapshots, logs, transactions and unresolved conflicts.
3. Restore the last approved legacy read path and consumer configuration.
4. Disable the affected canonical consumer/projection path without deleting canonical assertions.
5. Run exact-set, referential-integrity, legacy-read and consumer regression verification.
6. Record trigger, authority, operator, timestamps, affected consumers and evidence; obtain a new release decision before retry.

**Invariants:** never delete canonical IDs, source evidence, reconciliation conflicts, provenance or temporal history; never rewrite IDs or reactivate retired records to simulate rollback; never convert unresolved subjects into inferred identities.

The release operator must be named before production release. Emmanuel A. Otchere retains the AC-13 rollback decision authority.

## 8. Current gate status and next actions

| Gate | Status |
|---|---|
| AC-13 authority appointment | **Complete — Emmanuel A. Otchere** |
| Actors six-record owner disposition | **Complete — review issue closed** |
| Value Streams ten-row owner disposition | **Complete — review issue closed** |
| Stakeholders 23-record disposition | **Complete — unresolved associations explicitly deferred; review issue closed** |
| DigitalIdentity subject contract | **Complete — implementation gated; review issue closed** |
| Nine Information Model dispositions | **Complete — no-change baseline; review issue closed** |
| EcosystemActor allocation | **Decision made — repository/bootstrap implementation open** |
| CR-MET-031 logical persistence contract | **Approved — implementation and qualification open** |
| Compatibility window | **Framework defined — final dates/start event/closure decision pending** |
| Immutable coordinated release manifest | **Provisional baselines only — approval pending** |
| Rollback rehearsal | **Not yet evidenced** |
| AC-11/AC-12 dependencies | **Must be linked and verified before go/no-go** |
| Production go/no-go | **DEFERRED — not authorized** |

**Decision rule:** any missing, failed, ambiguous or unapproved gate means DEFER. The AC-13 framework approval is not production release authorization.
