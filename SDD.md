# Power BI Spec-Driven Development — Specification v2.1

Reusable enterprise specification template aligned with Microsoft Power BI/Fabric guidance. SDD means Spec-Driven Development; this file is its project-specific specification template, not a Microsoft-issued framework. Apply it with `INSTRUCTIONS.md` and `SKILL.md`, regardless of the AI assistant used. Replace placeholders with verified decisions. `[TBD]` means unresolved; `N/A` requires rationale. Examples are illustrative only and must not become requirements by default. Keep large dictionaries/test fixtures in version-controlled referenced files if necessary.

## 0. Document control

| Field | Value |
|---|---|
| Solution / domain / project ID | [TBD] |
| SDD version / status | [0.1 / Draft] |
| Business owner / product owner | [TBD] |
| Solution architect / technical owner | [TBD] |
| Data owner / security owner / QA owner | [TBD] |
| Repository / baseline commit / work item | [TBD] |
| Last updated / approved date | [TBD] |
| Classification / applicable regulations | [TBD] |
| Target release / supported Desktop version | [TBD] |

Status: Draft → In Review → Approved → Superseded. Approval applies to a named version/commit and scope; amend through change control.

| Version | Date | Change / CR ID | Author | Approver |
|---|---|---|---|---|
| 0.1 | [TBD] | Initial draft | [TBD] | Pending |

## 1. Business context and scope
- Business problem, current process and decision gaps: [TBD]
- Outcomes and business value: [TBD]
- In scope (domains, data, semantic models, reports, distribution): [TBD]
- Explicit exclusions, dependencies and constraints: [TBD]
- Delivery increments, priorities and legacy coexistence/retirement: [TBD]

| Outcome ID | Success metric | Baseline | Target | Measurement method / cadence | Owner |
|---|---|---|---|---|---|
| OUT-001 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

| Persona ID | Role / business decisions | Data access scope | Usage / device / locale | Accessibility needs |
|---|---|---|---|---|
| PER-001 | [TBD] | [TBD] | [TBD] | [TBD] |

## 2. Requirements and acceptance criteria

| REQ ID | Persona | Requirement / business rationale | Priority | Given / When / Then acceptance | Owner | Status |
|---|---|---|---|---|---|---|
| REQ-001 | PER-001 | [TBD] | Must/Should/Could | Given [context], when [action], then [observable result] | [TBD] | Draft |

Include functional behavior, exceptions, security, data quality, accessibility, migration parity (if applicable) and nonfunctional requirements. Each approved requirement must map to design artifacts and tests. Record explicit approval for changed KPI definitions or migration deviations.

## 3. Architecture and technology decisions
- Context diagram: [reference] showing users, upstream systems, transformation layers, semantic models, reports/apps, optional AI/embedded access and security boundaries.
- Data flow diagram: [reference]; identify refresh direction, identities, dependencies, failure handling, data residency and ownership.
- Data architecture: [existing warehouse / Fabric Lakehouse or Warehouse / source / other; rationale]. Use Fabric only if required.
- Shared semantic model vs dedicated model; thin/live-connected report vs local/composite model: [ADR].
- Tenant/region, workspace topology, capacity SKU, licensing for creators/consumers, gateway and networking: [TBD].
- Feature support matrix: [Desktop/service version, GA/preview, region, capacity, tenant setting, item/API support, exception approval].
- Migration if relevant: [legacy inventory, parity method, approved redesigns, cutover and retirement].

| ADR ID | Decision | Options / trade-offs | Rationale | Impact | Owner / approver | Status |
|---|---|---|---|---|---|---|
| ADR-001 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | Proposed |

## 4. Source inventory and data contracts

| SRC ID | System / object / API | Owner | Connector / environment | Volume / growth | Change semantics | Classification | Auth / gateway / network |
|---|---|---|---|---|---|---|---|
| SRC-001 | [TBD] | [TBD] | [TBD] | [TBD] | [snapshot/CDC/delete/etc.] | [TBD] | [identity reference only] |

| MAP ID | Source field / type | Target table.column / type | Transformation / layer | Null/default / error handling | Classification | REQ/DQ ID |
|---|---|---|---|---|---|---|
| MAP-001 | [TBD] | [TBD] | [SQL/M/notebook/other] | [TBD] | [TBD] | [TBD] |

Specify contracts for required columns, type conversions, keys, uniqueness, referential integrity, missing/late-arriving records, duplicates, deletes, SCD behavior, historical retention, timezone, currency and schema drift. Document where each business transformation lives; avoid competing implementations.

| DQ ID | Rule / field | Threshold / tolerance | On failure / quarantine | Owner | TEST ID |
|---|---|---|---|---|---|
| DQ-001 | [TBD] | [TBD] | [TBD] | [TBD] | TEST-001 |

### 4.1 Transformation and refresh
| Flow/query ID | Input → output | Engine / layer | Parameters | Folding requirement / evidence method | Dependency / load behavior |
|---|---|---|---|---|---|
| ETL-001 | [TBD] | [TBD] | [TBD] | [TBD/N/A] | [TBD] |

- Freshness SLA and end-to-end watermark: [TBD].
- Import refresh schedule, incremental policy (RangeStart/RangeEnd, filter folding, retention, refresh window, change detection/deletes, first load, time zone) if applicable: [TBD].
- DirectQuery: source SLA/indexing, concurrency, query limits, caching and automatic page refresh if applicable: [TBD].
- Direct Lake: OneLake vs SQL endpoint, reframing and freshness, identity, source permissions, fallback where supported and capacity guardrails: [TBD].
- Composite model: table modes, source groups, cross-source relationship/security effects: [TBD].
- Credentials/connection owner, gateway cluster, privacy levels, retry, timeout, alerts, recovery/backfill and upstream dependencies: [TBD].

## 5. Semantic model specification
- Model ID/name, domain, owner, reuse and dependent reports/Excel/agents: [TBD].
- Storage mode by table, compatibility level where relevant, expected compressed size, concurrency, capacity, refresh and feature rationale: [ADR].
- Naming convention, model culture, descriptions, format and display-folder conventions: [TBD].
- Diagram: [reference]. Avoid unnecessary columns and high-cardinality fields; identify exceptions.

### 5.1 Table contracts
| Table ID / name | Fact/dimension/bridge/other | Grain (one row per...) | PK / business key | Source / MAP IDs | Storage / refresh | History / unknown member |
|---|---|---|---|---|---|---|
| TBL-001 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

### 5.2 Column contracts
| COL ID | Table.column | Source MAP / expression | Data type | Nullable / unique | Format / sort-by / summarize-by | Visible / classification | Description |
|---|---|---|---|---|---|---|---|
| COL-001 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

For calculated tables/columns, specify dependencies, refresh-time semantics and rationale for not using upstream logic. Include hierarchies, field parameters, perspectives, translations and calculation groups only when needed; define calculation-item expressions, format expressions and precedence.

### 5.3 Relationships
| REL ID | Many/child column | One/parent column | Cardinality | Filter direction (explicit arrow) | Active? | Security propagation / exception |
|---|---|---|---|---|---|---|
| REL-001 | [TBD] | [TBD] | [TBD] | [e.g. Dim → Fact] | [TBD] | [TBD] |

Document role-playing dimensions, inactive relationship activation, ambiguity, bridge tables, many-to-many semantics and unmatched keys where relevant. Test one-side uniqueness and intended propagation. Do not set Assume referential integrity without evidence.

### 5.4 Calendar and aggregation rules
- Date table(s), date range, uniqueness and completeness; mark date table when required for chosen time-intelligence approach; auto date/time policy: [TBD].
- Fiscal calendar/week convention, timezone, incomplete periods, as-of dates: [TBD].
- Additive/semi-additive/non-additive metrics; totals, snapshots, weighted rates, distinct counts, currency conversion and rounding: [TBD].

## 6. KPI and DAX calculation contracts

| KPI ID / measure | REQ ID | Business definition | Grain / filter behavior | Source/dependencies | DAX or approved formula reference | Format / unit | Blank/zero / totals rule | Owner / TEST IDs |
|---|---|---|---|---|---|---|---|---|
| KPI-001 | REQ-001 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

For each material measure include examples and independently calculated expected values. Record exceptions for filter removal, inactive relationships, time comparisons, currency, negative values and rounding. Do not use DAX implementation as the only business definition.

**Illustrative contract (not approved project scope):** Gross Sales is sum of line amount before discounts, excluding cancelled lines; currency INR; no eligible rows returns BLANK. Fixture: eligible amounts 100 and 200; cancelled amount 50. Expected total 300; cancelled-only context BLANK. Expected values must derive from approved logic and independent fixture, not the DAX being tested.

| TEST ID | KPI ID | Fixture / filter context | Expected value | Tolerance / unit | Independent oracle |
|---|---|---|---|---|---|
| [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [SQL/control totals/manual calculation] |

## 7. Security, governance and privacy

| Access role | Persona / Entra group reference | Workspace role | Item access / Build / Reshare | App audience | Source identity / data scope |
|---|---|---|---|---|---|
| SEC-001 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

| RLS/OLS ID | Role / mapping source | DAX rule or secured object | Effective identity | Expected allowed / denied data | Actual test persona / TEST ID |
|---|---|---|---|---|---|
| SEC-002 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

- RLS applies to consumers without edit permissions, not workspace Admin/Member/Contributor; verify with actual Viewer/app consumer and test combined roles (RLS filters are additive). Unmapped identities must follow approved deny policy. Test OLS with affected fields and report behavior.
- Verify upstream SSO/fixed identity, service principals, connection ownership, source access and alternate routes such as export, Analyze in Excel, Build, shared semantic models, embedded and AI access. Report filters/hidden objects are not security.
- Classification, sensitivity labels in supported service workflows, endorsements, lineage, ownership, audit/retention, data residency, export/sharing restrictions: [TBD]. PBIP currently does not support sensitivity labels in the project format; verify service application after deployment.
- Test data: synthetic or approved masked samples; never store sensitive payloads in Git, prompts, logs or screenshots. Healthcare/regulated requirements only when applicable and approved.

## 8. Report and UX specification

| RPT ID | Report / audience | Semantic model ID / binding | Distribution / app | Theme / layout | Mobile / locale |
|---|---|---|---|---|---|
| RPT-001 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

| PG ID | RPT ID / page name | Decision / user question | Page filters / slicers | Navigation / drillthrough / tooltip | Wireframe / REQ IDs |
|---|---|---|---|---|---|
| PG-001 | RPT-001 / [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

| VIS ID | Page / title / visual type | Field wells (axis/value/legend/etc.) / KPI IDs | Aggregation / sort | Visual filters / conditional formatting | Interaction / tooltip / drill | Position / accessibility / TEST ID |
|---|---|---|---|---|---|---|
| VIS-001 | PG-001 / [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

- Approved theme JSON, grid, canvas dimensions, fonts, color contrast, number/date formats: [TBD].
- Slicer defaults, sync behavior, bookmarks (data/display/current page), reset behavior, cross-filter/highlight matrix, empty/no-access/error state: [TBD].
- Tab order, descriptive titles, alt text, keyboard usage, non-color cues and accessible mobile layout: [TBD].
- Custom visual approval/license/privacy, export/subscription expectations, embedded identity if applicable: [TBD].
- Visual QA baseline: screenshots/wireframes plus field and interaction assertions. Screenshots alone are not functional tests.

## 9. Optional features and AI readiness
Complete only if in scope; otherwise mark N/A with reason. Keep separate requirements and approvals for each.
- Power BI Copilot/agent consumption: model descriptions, approved AI data schema or instructions where supported, verified answers, business terminology, question/expected-answer benchmark, capacity/tenant/region eligibility, security and human review.
- Embedded analytics: embed approach, token/effective identity, tenant isolation, capacity, host app owner and access tests.
- Paginated reports, dashboard tiles, alerts, subscriptions, writeback/translytical workflows: separate artifact/API contracts, permissions, validation and operational owner. Do not assume all are represented by PBIP/PBIR.

## 10. Nonfunctional requirements

| NFR ID | Category | Target | Test conditions / method | Owner / TEST ID |
|---|---|---|---|---|
| NFR-001 | Performance | [p95 visual/page time] | [data volume, concurrency, capacity, cold/warm cache, sample size] | [TBD] |
| NFR-002 | Freshness / refresh | [max age/window] | [source watermark + service history] | [TBD] |
| NFR-003 | Availability/recovery | [SLA/RTO/RPO] | [recovery exercise] | [TBD] |
| NFR-004 | Accessibility | [approved criteria] | [keyboard, contrast, screen reader/manual checks] | [TBD] |
| NFR-005 | Capacity/cost | [CU, budget, headroom] | [capacity telemetry/load profile] | [TBD] |

Targets are project decisions, not universal Microsoft thresholds. Record baseline, units, tolerance, representative dataset and test conditions. Distinguish DAX query, visual rendering, end-to-end page and refresh durations.

## 11. Development and source control
- Git provider (Azure DevOps/GitHub), repo, branch policy, code owners and review rules: [TBD].
- PBIP/TMDL/PBIR or approved exception, supported Desktop/service versions, Git integration and deployment compatibility: [TBD].
- AI host/model (optional), available authoring tooling, official Microsoft Power BI Agentic skill/plugin version if used, MCP target/permissions, CLI/API versions and approved community tools: [TBD].
- Git ignore/cache/secret scanning, encoding/line-ending policy, merge conflict procedure, CI runner (Desktop validation typically separate), dependencies/version pinning: [TBD].

The public framework contains exactly three root files. In an actual project, use the following illustrative structure; the extra project artifacts are created only when needed:

```text
INSTRUCTIONS.md
SDD.md
SKILL.md
src/
  Solution.pbip                 # optional shortcut; Desktop-generated
  Solution.SemanticModel/       # definition.pbism + TMDL definition/
  Solution.Report/              # definition.pbir + PBIR definition/
tests/                          # approved rules, DAX queries, fixtures, evidence references
deployment/                     # environment mappings, pipeline definitions
.gitignore
```

## 12. Environment, CI/CD and deployment

| Environment | Tenant / workspace / capacity ref | Branch or release artifact | Deployment method / identity | Connection / model binding | Access owner |
|---|---|---|---|---|---|
| Dev | [TBD] | feature/integration | [TBD] | [TBD] | [TBD] |
| Test | [TBD] | reviewed commit/tag | [TBD] | [TBD] | [TBD] |
| Prod | [TBD] | approved release | [TBD] | [TBD] | [TBD] |

| Config ID | Setting / dependency | Dev ref | Test ref | Prod ref | Application/verification method |
|---|---|---|---|---|---|
| CFG-001 | [data source / gateway / model / parameter / identity] | [TBD] | [TBD] | [TBD] | [TBD] |

- Select Fabric deployment pipelines, supported Git integration, fabric-cicd, supported REST/XMLA or approved method; verify item support, licensing, auth and rules before automation. Avoid conflicting deployment mechanisms for the same item.
- CI: validate supported schemas/model parsing, dependency references, model/report rules, secret scanning, test scripts and approved exceptions. Pin versions and use explicit fail criteria. BPA and PBI Inspector are optional community tools cited in Microsoft guidance.
- CD: deploy reviewed version, resolve dependencies/bindings, provision credentials/gateway, configure RLS membership/permissions/labels, refresh/reframe, smoke test, update app if needed. Verify what is not carried by deployment. Fabric item definition APIs do not restore RLS members or incremental-refresh partitions.
- Release controls: technical review, security review, QA/UAT, business acceptance, release approver and explicit production authorization: [TBD].
- Rollback: known-good version, binding/security configuration restoration, refresh/recovery and app rollback; assess schema/data/partition compatibility and RTO/RPO. Git revert alone does not restore service state. Document escalation if forward-fix is safer: [TBD].

## 13. Test strategy, traceability and evidence

| REQ ID | Design IDs (SRC/TBL/KPI/PG/VIS/SEC/NFR) | Artifact path/object | TEST IDs | Work item / PR | Acceptance status |
|---|---|---|---|---|---|
| REQ-001 | [TBD] | [TBD] | [TBD] | [TBD] | Draft |

| TEST ID | Requirement/design ID | Scenario / fixture / identity | Expected / tolerance | Actual | Environment / version | Evidence ref | Result / owner |
|---|---|---|---|---|---|---|---|
| TEST-001 | REQ-001 | [TBD] | [TBD] | [not run] | [TBD] | [TBD] | NOT RUN / [TBD] |

Required applicable coverage: source-to-model row/control totals, data quality, keys, relationships, DAX unit/regression and totals, no-data/date boundaries, security positive/negative/multi-role, refresh/failure/recovery, report visual/interaction/accessibility/mobile, performance/capacity, deployment/binding/app/smoke, business UAT and rollback readiness. Migration includes source-to-target KPI parity or approved differences.

Result vocabulary: PASS (evidence), FAIL (defect), NOT RUN (missing execution/evidence), N/A (approved rationale). Record evidence date, commit, dataset/fixture, identity, tool/version and sanitized logs. No fabricated execution. Required NOT RUN or FAIL blocks applicable gate unless a permissible written exception exists; security/compliance and production authorization cannot be waived by the AI.

## 14. Operations and support
- Ownership, backup owners, L1/L2/L3, runbook and service hours: [TBD].
- Monitoring: source freshness, refresh/gateway, capacity metrics, query performance, activity logs, access changes, failures and alert routing: [TBD].
- Incident priorities, response/resolution targets, escalation, disaster recovery, backfill/reconciliation: [TBD].
- Usage/adoption, cost review, access recertification, dependency/feature updates, deprecation/archive: [TBD].

## 15. Risks, questions and change control

| Risk ID | Risk / impact | Probability / severity | Mitigation | Owner / due | Status |
|---|---|---|---|---|---|
| RSK-001 | [TBD] | [TBD] | [TBD] | [TBD] | Open |

| Question ID | Question / impacted requirement | Blocking? | Owner / due | Resolution / evidence |
|---|---|---|---|---|
| OQ-001 | [TBD] | Yes/No | [TBD] | [TBD] |

| CR ID | Requested change / REQ IDs | Impact on data/model/reports/security/NFR/deployment | Regression tests | Decision / approver | New baseline |
|---|---|---|---|---|---|
| CR-001 | [TBD] | [TBD] | [TBD] | Proposed | [TBD] |

## 16. Approval and engineering gates

| Gate | Minimum evidence | Accountable approver | Status / reference |
|---|---|---|---|
| Ready for implementation | Approved scoped requirements, validated sources/grain, KPI definitions, security, NFRs, tests, no blocking questions | Business + architect | Pending |
| Ready for PR | Reviewed plan, traceable changes, applicable pre-PR checks, no unresolved blocking defects | Developer / reviewer | Pending |
| Ready for Test | Approved PR, CI green, reviewed release candidate, target readiness | Technical/QA lead | Pending |
| Ready for Production | Test deployment, reconciliation, security, UAT, NFR evidence, rollback readiness and release approval | Business + security + release owner | Pending |
| Released/accepted | Authorized deployment, smoke tests, service configuration, monitoring/handover | Release + support owner | Pending |

## 17. Microsoft and GitHub reference baseline
Reviewed 2026-12-07; verify current limitations when applying.
- [BI solution planning](https://learn.microsoft.com/en-us/power-bi/guidance/powerbi-implementation-planning-bi-strategy-bi-solution-planning)
- [Plan and design content](https://learn.microsoft.com/en-us/power-bi/guidance/powerbi-implementation-planning-content-lifecycle-management-plan-design)
- [Star schema](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) · [Storage modes](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-storage-mode) · [Direct Lake overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview)
- [Direct Lake security](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-security-integration) · [RLS](https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security)
- [Power Query folding](https://learn.microsoft.com/en-us/power-bi/guidance/power-query-folding) · [Power Query best practices](https://learn.microsoft.com/en-us/power-query/best-practices) · [DAX references](https://learn.microsoft.com/en-us/dax/best-practices/dax-column-measure-references)
- [PBIP](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview) · [TMDL model folder](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-dataset) · [PBIR](https://learn.microsoft.com/en-us/power-bi/developer/embedded/projects-enhanced-report-format)
- [Azure DevOps validation](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-build-pipelines) · [Fabric CI/CD](https://learn.microsoft.com/en-us/fabric/fundamentals/understand-best-practices-fabric-cicd) · [Deployment process](https://learn.microsoft.com/en-us/fabric/cicd/deployment-pipelines/understand-the-deployment-process)
- [Power BI Agentic](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-agentic-overview) · [AI readiness](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-evaluate-data)