# Functional Design & Requirements — OMOP FL Interface

> **Template basis:** ISO/IEC/IEEE 29148:2018 (Software Requirements Specification), supplemented with
> ISO/IEC 25010 (quality characteristics), arc42 §3 (context & interfaces) and Gherkin acceptance criteria.
>
> **Status of this draft:** first draft. Items between `[square brackets]` still need a decision or input;
> open points are collected in §10.1. Give every requirement a unique ID — Claude Code and reviewers refer to it.

---

## 0. Document control

| Field | Value |
|---|---|
| Document version | 0.2 |
| Status | Draft |
| Author(s) | Johan van Soest |
| Reviewers | [name, role] |
| Sponsor / product owner | [name] |
| Last updated | 2026-12-07 |

### 0.1 Change history

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | 2026-12-07 | Johan van Soest | Initial draft |
| 0.2 | 2026-12-07 | Johan van Soest | Processed decisions DEC-004 – DEC-007: FL-platform agnostic, approval = protected main branch, outputs are always patient-level (data minimisation instead of SDC), no prescribed archive package standard |

### 0.2 Related documents

| ID | Document | Location / link |
|---|---|---|
| DOC-01 | OMOP Common Data Model specification (v5.4) | https://ohdsi.github.io/CommonDataModel/ |
| DOC-02 | Apache Parquet format specification | https://parquet.apache.org/docs/ |
| DOC-03 | REST API specification of this tool | `specs/api.openapi.yaml` (to be created) |
| DOC-04 | Query manifest JSON Schema | `specs/query-manifest.schema.json` (to be created) |
| DOC-05 | DPIA of the hosting organisation | [link] |

---

## 1. Introduction

### 1.1 Purpose of this document
This document describes the functional and non-functional requirements of the OMOP FL Interface. It is
intended for developers (including Claude Code as an AI coding assistant), testers, the data stewards of the
participating data-holding organisations and the sponsor. It is the basis for building, testing and accepting
the tool.

### 1.2 Purpose of the tool (problem statement)
Federated Learning (FL) and federated analytics platforms (e.g. vantage6, LinkSight, NVIDIA FLARE) need
patient-level data from local clinical databases, which are often standardised in the OMOP Common Data Model.
An OMOP database usually contains far more patients and variables than a given research question needs.
Today, extracting the relevant subset for an FL node is done with ad-hoc scripts that run unreviewed SQL
directly against the OMOP database, with little control over *which* queries run, *when* they run and *what*
data is handed to the FL platform. This conflicts with the GDPR principle of data minimisation. Results are
also hard to reproduce, because the query version, database state and vocabulary version are not recorded,
and data that underpins a scientific publication is not archived in a verifiable way.
The OMOP FL Interface solves this by only running queries from an approved (Git) repository, letting a local
user select and schedule them, writing the resulting patient-level subset as Parquet files with full
provenance, exposing those files to the FL node via a REST API, S3 bucket or volume mount, and archiving result
sets on request. The tool is independent of any specific FL platform: aggregation and analysis are the
responsibility of the FL platform.

### 1.3 Scope
**In scope:**
- Connecting to one or more approved Git repositories containing query definitions (SQL + manifest).
- Verifying that queries are approved before they can be run.
- Browsing, selecting, parameterising and scheduling queries (one-off and recurring).
- Read-only execution of queries against an OMOP CDM database on PostgreSQL, DuckDB and other SQL
  databases supported via a pluggable driver.
- Writing query results (patient-level subsets of the OMOP database) to Apache Parquet files with provenance metadata.
- Making results available via a REST API, an S3-compatible bucket and/or a volume mount, in a way that any
  FL platform can consume.
- Supporting data minimisation: only approved queries, selected per site, are run, so the FL platform receives only
  the subset defined in an approved query. The tool performs no checks on the query content itself (DEC-010).
- Archiving result sets on user request (e.g. for a scientific publication), immutable and verifiable.
- Audit logging of all relevant actions; web UI and REST API for users and administrators.

**Out of scope (explicit):**
- The Federated Learning algorithms, training or aggregation itself — the FL node is an external system.
- Producing aggregate results or statistical disclosure control on aggregates — this is the responsibility of
  the FL platform.
- Platform-specific integrations or plugins for a particular FL platform (vantage6, LinkSight, NVIDIA FLARE, …);
  the tool offers generic output channels only.
- ETL of source data into OMOP, or any write operation on the OMOP database.
- Authoring, reviewing and approving queries — this happens in the Git repository's own review process
  (pull/merge requests); the tool only *verifies* the approval.
- Hosting the Git repository, the S3 storage or the identity provider.
- Running arbitrary/ad-hoc SQL typed in by a user.
- Long-term digital preservation services (e.g. assigning DOIs); the tool only produces an archive package
  that can be deposited in such a service.
- Cross-node orchestration: one instance of the tool serves one data-holding organisation (one node).

### 1.4 Glossary

| Term / abbreviation     | Meaning                                                                                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| OMOP CDM                | Observational Medical Outcomes Partnership Common Data Model, maintained by OHDSI                                                                                        |
| OHDSI                   | Observational Health Data Sciences and Informatics community                                                                                                             |
| FL                      | Federated Learning: training models across sites without moving the data                                                                                                 |
| FL node                 | The local component of an FL infrastructure that runs algorithms on local data                                                                                           |
| Query definition        | A SQL file plus a manifest (metadata, parameters, output schema) stored in the query repository                                                                          |
| Query repository        | The approved Git repository containing query definitions                                                                                                                 |
| Approved query          | A query definition at a commit on the protected `main` branch of the query repository (FR-003), or a query definition added manually by a data steward (FR-006)          |
| Manual query definition | A query definition uploaded directly into the tool instead of synchronised from Git (FR-006)                                                                             |
| Run                     | One execution of one query definition (at a specific commit) with specific parameters                                                                                    |
| Schedule                | A rule that creates runs: one-off or recurring (cron expression)                                                                                                         |
| Result set              | The Parquet file(s) plus metadata produced by one successful run; always patient-level data                                                                              |
| Output target           | A location where result sets are published: REST API, S3 bucket or volume mount                                                                                          |
| Archive package         | An immutable, checksummed copy of one or more result sets with provenance and citation metadata                                                                          |
| Protected main branch   | The `main` branch of the query repository, on which direct pushes are blocked and changes only arrive via reviewed pull/merge requests                                   |
| Data minimisation       | GDPR principle (art. 5(1)(c)): personal data shall be limited to what is necessary for the purpose; here: only the patients and variables needed for a research question |
| Dialect                 | The SQL variant of a database engine (PostgreSQL, DuckDB, SQL Server, …)                                                                                                 |

---

## 2. Overall description

### 2.1 Product context
The OMOP FL Interface is a new, standalone tool deployed inside the network of a data-holding organisation
(e.g. a hospital), next to its OMOP database and its FL node. It is the only component that has
(read-only) access to the OMOP database on behalf of the FL infrastructure. It replaces ad-hoc extraction
scripts. It is deployed per site; multiple sites in a federated consortium each run their own instance and
can share the same query repository.

### 2.2 User roles (stakeholders & actors)

| Role ID | Role | Description | Permissions (general) | Estimated number |
|---|---|---|---|---|
| ROL-01 | Data steward | Local person responsible for which data leaves the OMOP database. Selects and schedules queries, approves archiving. | Read all; manage selections, schedules, runs and archives | 1–3 per site |
| ROL-02 | Researcher | Consortium researcher who uses the results (via the FL platform) and requests archiving for a publication. | Read query catalogue, run status and result metadata; request archive. No download of result contents (patient-level data). | 1–20 per site |
| ROL-03 | Administrator | Technical administrator who installs and configures the tool. | Manage configuration (DB connection, repositories, output targets, users); no access to result content by default | 1–2 per site |
| ROL-04 | Auditor | Reviews what has been run and published. | Read-only access to audit log, runs and archives | 0–2 per site |
| ROL-SYS-01 | FL node | Node of any FL platform (vantage6, LinkSight, NVIDIA FLARE, …). Retrieves result sets for use in FL algorithms. | Read result sets it is authorised for, via REST API / S3 / volume | 1–n per site |
| ROL-SYS-02 | Query repository (Git) | Source of approved query definitions. | n/a (pulled by the tool) | 1–n |
| ROL-SYS-03 | OMOP database | Source of data; accessed read-only. | n/a | 1 (n optional) |

### 2.3 Business processes / workflows

**Main process: from approved query to available result**

```mermaid
flowchart LR
    A[Query author opens PR in query repo] --> B[Review & merge into protected main branch]
    B --> C[Tool syncs repository]
    C --> D{On main & manifest readable?}
    D -->|no| E[Query shown as not runnable + reason]
    D -->|yes| F[Data steward selects query, sets parameters & schedule]
    F --> G[Scheduler starts run]
    G --> H[Read-only execution on OMOP DB]
    H --> K[Patient-level Parquet + metadata written]
    K --> M[Published to output targets: REST / S3 / volume]
    M --> N[FL node of any platform consumes result]
```

**Secondary process: archiving for publication**

```mermaid
flowchart LR
    A["Researcher requests archive of result set(s), with publication reference"] --> B{"Data steward approves?"}
    B -->|no| C["Request rejected with reason"]
    B -->|yes| D["Archive package created: Parquet + SQL + manifest + provenance + checksums"]
    D --> E["Stored immutably in archive storage"]
    E --> F["Archive ID + checksum returned for citation"]
```

### 2.4 Constraints

| ID | Constraint | Explanation |
|---|---|---|
| CON-01 | Must run on-premise inside the data-holding organisation's network, as a container. | Patient data may not leave the organisation; hospitals rarely allow SaaS access to clinical databases. |
| CON-02 | Open source license [Apache-2.0]. | Allows adoption by all consortium partners. |
| CON-03 | Must comply with GDPR, the Dutch UAVG and [NEN 7510]. | Processing of health data. |
| CON-04 | Database access must be read-only. | The tool must never alter the OMOP database. |
| CON-05 | Only queries from approved repositories may be executed; no ad-hoc SQL. | Core control mechanism of the tool. |
| CON-06 | Must work without internet access except to the configured Git repository and output targets, and must also work without any Git access at all. | Hospital networks are often restricted. Supported options: an internal mirror of the Git repository, or query definitions added manually through the UI/API (FR-006). |
| CON-07 | Must support OMOP CDM v5.3 and v5.4. | Versions in use at partner sites. |
| CON-08 | Must be independent of any specific FL platform. | Sites use different platforms (vantage6, LinkSight, NVIDIA FLARE, …); output is offered via generic channels (REST, S3, volume) and an open format (Parquet). |
| CON-09 | All output targets must be within the site's trust boundary. | Result sets always contain pseudonymised patient-level data. |

### 2.5 Assumptions and dependencies

| ID | Assumption / dependency | Consequence if it does not hold |
|---|---|---|
| ASM-01 | Each site has an OMOP CDM database that is reachable from the tool's host with a read-only account. | Tool cannot run; site must first provide access. |
| ASM-02 | The consortium maintains a Git repository whose `main` branch is protected (no direct pushes; changes only via reviewed pull/merge requests), configured in the Git hosting platform. | Commits on `main` cannot be trusted as approved; FR-003 needs another mechanism. |
| ASM-03 | The FL node of every supported platform can read Parquet from at least one of: REST API, S3-compatible storage, shared volume. | An additional output connector is needed. |
| ASM-04 | Queries are written either in a dialect-neutral form that can be translated (see DEC-001) or provided per dialect. | Queries may fail on some databases. |
| ASM-05 | An identity provider (OIDC) is available at the site; otherwise local accounts are used. | Fall back to local user management (FR-052). |
| ASM-06 | Result sets are small enough to be written on the tool's host (up to [10 GB] per run). | Streaming/chunked writing and larger storage are needed. |

---

## 3. Functional requirements

> **Format per requirement:** one requirement per block, unique ID, priority according to MoSCoW
> (Must / Should / Could / Won't), a user story and testable acceptance criteria in Given/When/Then.
> "Shall" indicates mandatory, "should" desired behaviour.

### 3.1 Query repository management

#### FR-001 — Configure query repositories

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-03 |
| Source | Initial requirements |
| Depends on | INT-002 |
| Status | Proposed |

**User story**
As an administrator I want to register one or more Git repositories as query sources, so that the tool knows
where approved queries come from.

**Description**
The administrator shall be able to add, edit, disable and remove a query repository with: name, clone URL
(HTTPS or SSH), credentials (reference to a secret, never stored in plain text), approved branch (default and
recommended: `main`), and sync interval. Optionally, a Git hosting API endpoint and token (GitHub, GitLab, …)
can be configured so the tool can verify that the branch is protected (FR-003). Supported: GitHub (github.com and
GitHub Enterprise Server) and GitLab (gitlab.com and self-hosted).

**Business rules**
- BR-001: A repository can only be removed when no active schedules refer to its queries; otherwise it can only be disabled.
- BR-002: Credentials are stored as references to a secret store or environment variable, never in the internal database.

**Acceptance criteria**
```gherkin
Scenario: Register a repository
  Given I am logged in as administrator
  When  I add a repository with a valid URL, credentials reference and branch "main"
  Then  the repository is saved
  And   an initial sync is started
  And   an audit event "repository.created" is logged

Scenario: Unreachable repository
  Given I am logged in as administrator
  When  I add a repository with a URL that cannot be reached
  Then  the repository is saved with status "sync failed"
  And   the error message of the Git client is shown
```

---

#### FR-002 — Synchronise query repositories

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-SYS-02, ROL-03 |
| Source | Initial requirements |
| Depends on | FR-001, INT-002 |
| Status | Proposed |

**User story**
As a data steward I want the tool to fetch new and updated queries automatically, so that the catalogue is
up to date without manual steps.

**Description**
The tool shall pull each enabled repository at the configured interval (default [1 hour]) and on manual
request. Only the protected `main` branch is fetched. For each query definition the tool records the commit SHA.
Previously synchronised versions remain available so that existing schedules keep running the version they
were pinned to (FR-013).

**Acceptance criteria**
```gherkin
Scenario: New query merged into approved branch
  Given repository "consortium-queries" is configured with branch "main"
  And   a new query "cohort_lung_ct" was merged into "main"
  When  the next sync runs
  Then  "cohort_lung_ct" appears in the query catalogue with the merge commit SHA

Scenario: Query on unapproved branch
  Given a query "experimental_x" exists only on branch "feature/x"
  When  the sync runs
  Then  "experimental_x" does not appear in the query catalogue
```

---

#### FR-003 — Verify query approval

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-SYS-02 |
| Source | Initial requirements, CON-05 |
| Depends on | FR-002 |
| Status | Proposed |

**User story**
As a data steward I want only approved queries to be runnable, so that no unreviewed SQL touches the OMOP
database.

**Description**
A query version is "approved" when its commit is part of the history of the protected `main` branch of a
configured query repository. Review and approval happen in the Git hosting platform through pull/merge
requests; the tool relies on that process. The approval check shall be repeated immediately before every run:
the pinned commit SHA must still be reachable from `main`.
If a Git hosting API is configured (FR-001), the tool should also verify at every sync that branch protection
is enabled on `main`, and mark all queries of that repository "not approved: branch not protected" if it is not.

**Business rules**
- BR-003: Queries on any other branch than `main` (feature branches, forks, open pull requests) are never runnable.
- BR-004: A query that is removed from `main` stays visible in history but cannot be newly scheduled; existing schedules are paused and the data steward is notified.
- BR-005: If `main` is force-pushed so that a pinned commit is no longer reachable, schedules using that commit are paused and the data steward is notified.

**Acceptance criteria**
```gherkin
Scenario: Query merged into protected main
  Given repository "consortium-queries" has a protected branch "main"
  And   query "cohort_lung_ct" was merged into "main" via a pull request
  When  the sync runs
  Then  "cohort_lung_ct" is marked "approved"

Scenario: Branch protection switched off
  Given a Git hosting API is configured for repository "consortium-queries"
  And   branch protection on "main" has been disabled
  When  the sync runs
  Then  all queries of "consortium-queries" are marked "not approved: branch not protected"
  And   the administrator and data steward are notified

Scenario: Pinned commit no longer on main
  Given schedule "weekly-lung" is pinned to commit "a1b2c3"
  And   "a1b2c3" is no longer reachable from "main" after a force push
  When  the next run of "weekly-lung" is due
  Then  the run is not started
  And   the schedule is paused with reason "commit no longer on main"
```

---

#### FR-004 — Query definitions

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-SYS-02 |
| Source | Initial requirements |
| Depends on | FR-002, DOC-04 |
| Status | Proposed |

**User story**
As a data steward I want every query to have complete metadata, so that I know what it does and what data it
returns before I run it.

**Description**
Each query definition shall consist of a manifest (`query.yaml`) and one or more SQL files. The manifest
contains the information the tool needs to show and run the query: `id`, `version`, `title`, `description`,
`sql` (file per dialect or a dialect-neutral file) and `parameters` (name, type, default, allowed values).
Optional, informational fields: `author`, `purpose` (research question / project), `cdm_versions` and `output`
(expected columns with a description). The output is always patient-level: one row per patient or per
patient-event, as described in `description`.
The tool performs **no checks on the query content** (DEC-010): it does not inspect the SQL, nor compare the
result with the `output` section. Review of the query is done entirely in the pull/merge request to the
protected `main` branch. The tool only needs to be able to read the manifest and the referenced SQL file; if it
cannot (e.g. YAML syntax error, missing file), the query is shown as "not runnable" with the reason.

**Example manifest**
```yaml
id: cohort_lung_ct
version: 1.2.0
title: Lung cancer patients with a CT scan — baseline features
description: >
  One row per patient diagnosed with lung cancer since start_date who had a CT scan
  within 90 days of diagnosis, with baseline features for model training.
author: [name]
purpose: "Project LUNG-FL: survival prediction after lung cancer diagnosis"
cdm_versions: ["5.3", "5.4"]
sql:
  default: cohort_lung_ct.sql        # dialect-neutral (see DEC-001)
  duckdb: cohort_lung_ct.duckdb.sql  # optional dialect-specific override
parameters:
  - name: start_date
    type: date
    default: "2015-01-01"
output:
  - {name: person_id, type: int64, description: "Pseudonymised OMOP person_id, needed to link rows"}
  - {name: age_at_diagnosis, type: int32, description: "Predictor"}
  - {name: gender_concept_id, type: int64, description: "Predictor"}
  - {name: tumour_stage_concept_id, type: int64, description: "Predictor"}
  - {name: days_to_death_or_censor, type: int32, description: "Outcome"}
  - {name: death_event, type: bool, description: "Outcome"}
```

**Acceptance criteria**
```gherkin
Scenario: Unreadable manifest
  Given a query manifest with a YAML syntax error
  When  the sync runs
  Then  the query is shown as "not runnable" with the parse error
  And   it cannot be selected for scheduling

Scenario: No checks on SQL content
  Given a query on the protected main branch whose SQL uses "SELECT *"
  When  the sync runs
  Then  the query is shown as runnable
```

---

#### FR-005 — Browse the query catalogue

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01, ROL-02, ROL-04 |
| Source | Initial requirements |
| Depends on | FR-002 – FR-004 |
| Status | Proposed |

**User story**
As a data steward I want to browse and search the available queries, so that I can decide which ones to run.

**Description**
The catalogue shall show per query: title, description, purpose, repository, version, commit SHA, approval
status, parameters, expected output columns (if given), and the SQL text (read-only,
with syntax highlighting). It shall be filterable by repository and status, and searchable on
title/description/purpose. Differences between two versions of a query (SQL and manifest) should be viewable.

**Acceptance criteria**
```gherkin
Scenario: View query details
  Given query "cohort_lung_ct" is approved
  When  I open its detail page
  Then  I see its manifest fields, SQL text and commit SHA
```

---

#### FR-006 — Add query definitions manually

| Field | Value |
|---|---|
| Priority | Should |
| Role(s) | ROL-01 |
| Source | CON-06 |
| Depends on | FR-004 |
| Status | Proposed |

**User story**
As a data steward at a site without access to the query repository, I want to add query definitions manually,
so that I can still use the tool.

**Description**
If the site setting `allow_manual_queries` is enabled (default: [disabled]), a data steward can add a query
definition by uploading a `.zip` file or a folder with the same structure as in the query repository
(`query.yaml` + SQL files, FR-004), via the web UI or the REST API. Typically this is a copy of a query from the
consortium repository that was transferred to the site by other means.
- A manually added query definition gets source `manual`. Instead of a commit SHA it is identified by a SHA-256
  hash of its contents, and the uploader and upload time are recorded.
- Uploading a query counts as approval by the uploading data steward (it is not on a protected `main` branch);
  the catalogue, run metadata (FR-031) and archive packages clearly show the source `manual`, the uploader and
  the content hash.
- The tool performs no content checks (DEC-010); only that the manifest and SQL files can be read.
- Uploading a new version with the same `id` adds a new version; existing versions are never overwritten, so
  schedules stay pinned to the exact content (FR-013).
- Manual queries must still be enabled before they can be scheduled (FR-010); the uploader may do this in the
  same step.
- Upload, enabling and removal are logged in the audit log.

**Acceptance criteria**
```gherkin
Scenario: Upload a query definition
  Given allow_manual_queries is enabled
  And   I am logged in as data steward
  When  I upload "cohort_lung_ct.zip" containing query.yaml and cohort_lung_ct.sql
  Then  the query appears in the catalogue with source "manual", my name and a content hash
  And   an audit event "query.uploaded" is logged

Scenario: Manual upload disabled
  Given allow_manual_queries is disabled
  When  I try to upload a query definition
  Then  the upload is refused with "manual query definitions are not allowed at this site"

Scenario: New version does not change existing schedules
  Given schedule "weekly-lung" uses manually added "cohort_lung_ct" with content hash "h1"
  When  I upload a changed "cohort_lung_ct" with content hash "h2"
  Then  "weekly-lung" keeps running the version with hash "h1"
  And   I see "update available" on the schedule
```

---

### 3.2 Selection and scheduling

#### FR-010 — Select queries for a site

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01 |
| Source | Initial requirements |
| Depends on | FR-005 |
| Status | Proposed |

**User story**
As a data steward I want to explicitly enable the queries I allow on my database, so that being approved in
the consortium repository does not automatically mean being run at my site.

**Description**
Approved queries are disabled by default at a site. The data steward shall enable a query (at a specific
version) before it can be scheduled, and can disable it again at any time. Enabling requires a short
justification text (e.g. reference to the project's approval and data agreement), which is stored in the audit
log.

**Acceptance criteria**
```gherkin
Scenario: Enable a query
  Given query "cohort_lung_ct" version 1.2.0 is approved
  When  I enable it with justification "Project LUNG-FL, DTA 2027-03"
  Then  the query can be scheduled
  And   an audit event "query.enabled" with my justification is logged

Scenario: Researcher cannot enable
  Given I am logged in as researcher
  When  I try to enable a query
  Then  the action is refused with "insufficient permissions"
```

---

#### FR-011 — Schedule runs

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01 |
| Source | Initial requirements |
| Depends on | FR-010 |
| Status | Proposed |

**User story**
As a data steward I want to run a query once or on a recurring schedule, so that the FL node gets fresh
results when the OMOP database is refreshed.

**Description**
A schedule shall contain: query + pinned version, parameter values, trigger (`now`, a single date/time, or a
cron expression), time zone, output targets (FR-032 – FR-034), active period (optional start/end) and
an optional maximum number of runs. Schedules can be paused, resumed, edited and deleted. If a run of the same
schedule is still running when the next trigger fires, the new run is skipped and logged (no overlap).
Runs should optionally be triggered after an OMOP refresh, detected by a change in the `cdm_source` table
(see FR-014).

**Acceptance criteria**
```gherkin
Scenario: Weekly schedule
  Given query "cohort_lung_ct" is enabled
  When  I create a schedule with cron "0 2 * * MON" and output target "fl-node-s3"
  Then  a run starts every Monday at 02:00 local time

Scenario: No overlapping runs
  Given a run of schedule "weekly-lung" is still running
  When  the next trigger of "weekly-lung" fires
  Then  no new run is started
  And   a "run.skipped" event with reason "previous run still active" is logged
```

---

#### FR-012 — Query parameters

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01 |
| Source | Initial requirements |
| Depends on | FR-004, FR-011 |
| Status | Proposed |

**User story**
As a data steward I want to fill in the parameters defined in the manifest, so that a query can be reused for
different periods or cohorts.

**Description**
Parameters shall be typed (`string`, `integer`, `float`, `date`, `boolean`, `concept_id`, `list<…>`), validated
against type and allowed values, and passed to the database as bound parameters — never by string
concatenation. The OMOP schema names (`cdm_schema`, `vocabulary_schema`, `results_schema`) are system
parameters filled from configuration, not by the user.

**Acceptance criteria**
```gherkin
Scenario: Invalid parameter value
  Given query "cohort_lung_ct" has parameter "start_date" of type date
  When  I schedule it with start_date "yesterday"
  Then  the schedule is refused with "start_date: invalid date"

Scenario: SQL injection attempt
  Given a query with a string parameter "site_code"
  When  I enter "x'; DROP TABLE person; --"
  Then  the value is passed as a bound parameter
  And   the database receives no additional statement
```

---

#### FR-013 — Version pinning

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01 |
| Source | Reproducibility |
| Depends on | FR-002, FR-011 |
| Status | Proposed |

**User story**
As a researcher I want a schedule to keep using the exact query version it was created with, so that results
are comparable over time.

**Description**
Every schedule is pinned to a commit SHA (or, for manual query definitions, a content hash, FR-006). When a newer approved version of the query appears, the data steward
is notified and can explicitly upgrade the schedule; there is no automatic upgrade.

**Acceptance criteria**
```gherkin
Scenario: New version available
  Given schedule "weekly-lung" is pinned to "cohort_lung_ct" at commit "a1b2c3"
  When  a new approved version at commit "d4e5f6" is synced
  Then  the schedule keeps running commit "a1b2c3"
  And   the data steward sees "update available" on the schedule
```

---

#### FR-014 — Trigger on OMOP refresh

| Field | Value |
|---|---|
| Priority | Could |
| Role(s) | ROL-01 |
| Source | Initial requirements |
| Depends on | FR-011 |
| Status | Proposed |

**User story**
As a data steward I want runs to start after the OMOP database has been refreshed, so that results are always
based on the latest data without guessing an ETL time.

**Description**
The tool polls `cdm_source` (e.g. `source_release_date`, `cdm_release_date`) at a configurable interval and
fires schedules of type "on refresh" when the values change.

---

### 3.3 Query execution

#### FR-020 — Read-only execution

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-SYS-03 |
| Source | CON-04 |
| Depends on | INT-001 |
| Status | Proposed |

**User story**
As a data steward I want the tool to be technically unable to change the OMOP database, so that I can grant
access without risk to the clinical data.

**Description**
Execution shall be read-only in two layers, independent of the query content: (1) the database account is
configured read-only (documented requirement for the site, verified at start-up where the engine allows it);
(2) each run uses a read-only transaction / read-only connection mode (e.g. `SET TRANSACTION READ ONLY` in
PostgreSQL, `read_only=True` in DuckDB).

**Acceptance criteria**
```gherkin
Scenario: Write attempt blocked at transaction level
  Given an approved query that (by mistake) tries to write data
  When  the run executes on PostgreSQL
  Then  the database rejects the write
  And   the run fails with status "failed: write attempt"
  And   the data steward is notified
```

---

#### FR-021 — Multiple database engines and SQL dialects

| Field | Value |
|---|---|
| Priority | Must (PostgreSQL, DuckDB) / Should (SQL Server) / Could (Oracle, Snowflake, Databricks/Spark, BigQuery) |
| Role(s) | ROL-03 |
| Source | Initial requirements |
| Depends on | INT-001, DEC-001 |
| Status | Proposed |

**User story**
As an administrator I want to connect the tool to the database engine my OMOP CDM runs on, so that the tool
can be used at every site in the consortium.

**Description**
Database access shall go through a pluggable connector interface, with connectors for PostgreSQL and DuckDB in
the MVP. The SQL to execute is chosen as: the dialect-specific file from the manifest if present, otherwise the
dialect-neutral file translated to the target dialect (DEC-001). The rendered SQL that was actually executed is
stored with the run.

**Acceptance criteria**
```gherkin
Scenario Outline: Same query on different engines
  Given an OMOP test database (Eunomia/synthetic) on <engine>
  When  query "person_count_by_year" is run
  Then  the result equals the reference result

  Examples:
    | engine     |
    | postgresql |
    | duckdb     |
```

---

#### FR-022 — Resource limits, timeout and cancellation

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01, ROL-03 |
| Source | Operational safety |
| Depends on | FR-020 |
| Status | Proposed |

**User story**
As an administrator I want limits on query execution, so that a heavy query does not overload the database.

**Description**
Configurable per site and overridable per query (lower only): statement timeout (default [60 min]),
maximum result rows (default [10 million]), maximum concurrent runs (default [2]). Running runs can be
cancelled by the data steward; cancellation is propagated to the database.

**Acceptance criteria**
```gherkin
Scenario: Timeout
  Given the statement timeout is 60 minutes
  When  a run takes longer than 60 minutes
  Then  the query is cancelled on the database
  And   the run gets status "failed: timeout"
```

---

#### FR-023 — Run status, history and logs

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01, ROL-02, ROL-04 |
| Source | Initial requirements |
| Depends on | FR-011 |
| Status | Proposed |

**User story**
As a data steward I want to see the status and history of all runs, so that I can monitor and troubleshoot.

**Description**
Each run has a status: `queued`, `running`, `awaiting_release`, `succeeded`, `failed`, `cancelled`, `skipped`,
`rejected`. Shown per run: schedule, query + commit SHA, parameters, start/end time, duration, row count,
patient count, rendered SQL, error message, output targets and publication status. Logs never contain result data.

---

#### FR-024 — Run transparency and gated release

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01 |
| Source | GDPR art. 5(1)(c) data minimisation (SEC-001, SEC-003) |
| Depends on | FR-010, FR-030 |
| Status | Proposed |

**User story**
As a data steward I want to see how much data each run hands over, and optionally check a new schedule's first
result before it is published, so that I stay in control of what the FL platform receives.

**Description**
The tool's purpose is to hand over a *subset* of the OMOP database. Aggregation and disclosure control on
aggregates are the responsibility of the FL platform and out of scope. Which patients and columns a query may
return is decided in the review of the query on the protected `main` branch (FR-003); the tool performs no
checks on query content or result columns (DEC-009, DEC-010). It supports the data steward with:
1. **Row limit:** an optional maximum number of rows per run (FR-022) guards against a query accidentally
   returning the whole database.
2. **Transparency:** row and patient counts (number of distinct `person_id` values, if present) are recorded per
   run and shown to the data steward, so a sudden increase is visible.
3. **Gated release (optional, per site):** a site setting `release_mode` with values `immediate` (default) and
   `gated_first_result`. With `immediate`, every successful result set is published straight away. With
   `gated_first_result`, the first result set of every new schedule (and of a schedule upgraded to a new query
   version, FR-013) gets status `awaiting_release` and is only published after the data steward has reviewed the
   row/patient counts and columns and released it; later runs of that schedule are published automatically.
   This is meant for hospitals whose policy requires such a check; it is off by default.

**Acceptance criteria**
```gherkin
Scenario: Default: immediate release
  Given the site release_mode is "immediate"
  When  the first run of new schedule "weekly-lung" succeeds
  Then  the result set is published to its output targets without manual action

Scenario: Gated release of first result
  Given the site release_mode is "gated_first_result"
  When  the first run of new schedule "weekly-lung" succeeds
  Then  the run gets status "awaiting_release"
  And   the data steward sees row and patient counts and the column list
  And   the result is only published after the data steward releases it
  And   the second run of "weekly-lung" is published without manual action
```

---

### 3.4 Result storage and publication

#### FR-030 — Write results as Parquet

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-SYS-01 |
| Source | Initial requirements |
| Depends on | FR-020 |
| Status | Proposed |

**User story**
As an FL node I want results in Parquet with a stable schema, so that I can load them efficiently and
type-safely.

**Description**
Results shall be written as Apache Parquet (compression [zstd]), streamed in batches so that memory use is
bounded. Column names and types are taken from the query result as returned by the database (mapped to Arrow
types); the `output` section of the manifest is not enforced. Large results are split into multiple files (part files) of max [512 MB].
File layout per result set:
```
<query_id>/<query_version>/<run_id>/
    part-00000.parquet
    part-00001.parquet
    _metadata.json          # provenance, see FR-031
    _SUCCESS                # written last; consumers only read complete result sets
```
A pointer `<query_id>/latest` (file or API alias) refers to the most recent successful result set of each
schedule.

**Acceptance criteria**
```gherkin
Scenario: Column types from the database
  Given a query returns a column "age_at_diagnosis" of database type INTEGER
  When  the run succeeds
  Then  the Parquet file contains "age_at_diagnosis" as int32

Scenario: Failed run publishes nothing
  Given a run fails while writing part files
  Then  no partial result set is published
```

---

#### FR-031 — Provenance metadata

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-02, ROL-SYS-01 |
| Source | Reproducibility |
| Depends on | FR-030 |
| Status | Proposed |

**User story**
As a researcher I want each result set to describe exactly how it was produced, so that results are
reproducible and citable.

**Description**
`_metadata.json` (and the Parquet key-value metadata) shall contain at least: run ID, query ID, version, repository
URL and commit SHA (or source `manual`, uploader and content hash), manifest hash, rendered SQL hash, parameters, database engine and version, CDM version and
`cdm_source` contents (source name, release dates, vocabulary version), start/end time (UTC), row count,
patient count, query purpose, release decision (if applicable), tool version, and SHA-256 checksum per Parquet file.

---

#### FR-032 — Publish via REST API

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-SYS-01 |
| Source | Initial requirements |
| Depends on | FR-030, INT-003 |
| Status | Proposed |

**User story**
As an FL node I want to list and download result sets via a REST API, so that I can fetch data without access
to shared storage.

**Description**
The API shall offer: list result sets (filter by query, schedule, date, status), get metadata, download a
Parquet file (with HTTP range support and checksum header), and get the "latest" result of a query/schedule.
Access is restricted per client to the queries/schedules it is authorised for. See INT-003.

---

#### FR-033 — Publish to S3-compatible storage

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-03 |
| Source | Initial requirements |
| Depends on | FR-030, INT-004 |
| Status | Proposed |

**User story**
As an administrator I want results uploaded to an S3 bucket, so that an FL node that reads from object storage
can use them.

**Description**
Upload to any S3-compatible endpoint (AWS S3, MinIO, Ceph, …) with configurable bucket, prefix, region,
credentials reference and server-side encryption. The `_SUCCESS` marker is uploaded last. Failed uploads are
retried with exponential backoff (default 5 attempts); after the final failure the data steward is notified and
the upload can be retried manually.

---

#### FR-034 — Publish to a volume mount

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-03 |
| Source | Initial requirements |
| Depends on | FR-030, INT-005 |
| Status | Proposed |

**User story**
As an administrator I want results written to a mounted directory, so that an FL node container on the same
host can read them directly.

**Description**
Files are written to a temporary directory on the same filesystem and atomically renamed into place, after which
`_SUCCESS` is written. File permissions and owner (UID/GID) are configurable.

---

#### FR-035 — Retention and clean-up of non-archived results

| Field | Value |
|---|---|
| Priority | Should |
| Role(s) | ROL-01, ROL-03 |
| Source | Data minimisation (GDPR) |
| Depends on | FR-030 |
| Status | Proposed |

**User story**
As a data steward I want old results to be deleted automatically, so that no more data is kept than needed.

**Description**
Per output target and/or schedule a retention rule can be set: keep the last *n* result sets and/or results
younger than *d* days. Result sets that are part of an archive package are never touched by clean-up (the
archive holds its own copy). Deletion is logged.

---

#### FR-036 — Revoke a published result

| Field | Value |
|---|---|
| Priority | Should |
| Role(s) | ROL-01 |
| Source | Privacy incident handling |
| Depends on | FR-032 – FR-034 |
| Status | Proposed |

**User story**
As a data steward I want to withdraw a result set from all output targets, so that I can act on an incident
or a withdrawn consent.

**Description**
Revoking removes the result set from all output targets, marks it "revoked" with a reason, and logs the action.
Archived copies are handled separately (FR-044).

---

### 3.5 Archiving

#### FR-040 — Request an archive

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-02, ROL-01 |
| Source | Initial requirements |
| Depends on | FR-030, FR-031 |
| Status | Proposed |

**User story**
As a researcher I want to request that the result sets used for a publication are archived, so that the
analysis can be verified and reproduced later.

**Description**
An archive request contains: one or more result sets, a title, a reason (e.g. "publication"), an optional
publication reference (DOI, PubMed ID, preprint URL, or "in preparation"), authors, a requested retention period
(default [10 years]) and a contact person. The data steward approves or rejects the request (four-eyes
principle: requester and approver must be different persons, configurable).

**Acceptance criteria**
```gherkin
Scenario: Request and approve
  Given result set "run-0142" exists
  When  researcher "R" requests an archive for "run-0142" with publication reference "doi:10.xxxx/yyyy"
  And   data steward "S" approves the request
  Then  an archive package is created
  And   researcher "R" receives the archive ID and package checksum

Scenario: Self-approval not allowed
  Given four-eyes approval is enabled
  When  data steward "S" requests an archive and tries to approve it themself
  Then  the approval is refused
```

---

#### FR-041 — Archive package contents

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-02 |
| Source | Reproducibility |
| Depends on | FR-040 |
| Status | Proposed |

**User story**
As a researcher I want an archive package to be self-contained, so that it can be understood without the tool
or the Git repository.

**Description**
An archive package shall contain: the Parquet files, `_metadata.json` per result set, the exact rendered SQL and
the manifest, a copy of the query definition files at the pinned commit, the archive request (title, reason,
publication reference, authors, approver, dates), a `README.md` describing the contents, and a `manifest-sha256.txt`
listing checksums of all files. No specific packaging standard is prescribed (DEC-007): the package is a plain
directory, also downloadable as a single `.zip`, with a documented, stable layout:
```
ARC-2027-0003/
  README.md
  archive.json              # archive request, approver, dates, publication reference, retention
  manifest-sha256.txt
  results/<run_id>/part-*.parquet
  results/<run_id>/_metadata.json
  queries/<query_id>/       # query definition at the pinned commit, incl. rendered SQL
```
The layout should be chosen so that a later export to a standard (e.g. BagIt or RO-Crate) remains possible.

---

#### FR-042 — Immutability and integrity

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01, ROL-04 |
| Source | Scientific integrity |
| Depends on | FR-041, INT-006 |
| Status | Proposed |

**User story**
As an auditor I want archives to be unchangeable and verifiable, so that published results can be trusted.

**Description**
Archive packages are written to a separate archive storage (S3 with Object Lock in compliance mode, or a
WORM-capable volume). Once created, the package cannot be modified or deleted through the tool until the
retention period has expired. The tool shall periodically (default [monthly]) verify the checksums of all
archives and alert the data steward on any mismatch. Every archive has a persistent archive ID.

**Acceptance criteria**
```gherkin
Scenario: Integrity check detects tampering
  Given archive "ARC-2027-0003" exists
  And   one Parquet file in it was altered outside the tool
  When  the scheduled integrity check runs
  Then  "ARC-2027-0003" is marked "integrity failure"
  And   the data steward and administrator are notified
```

---

#### FR-043 — Find and retrieve archives

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-01, ROL-02, ROL-04 |
| Source | Initial requirements |
| Depends on | FR-042 |
| Status | Proposed |

**User story**
As a researcher I want to find an archive by its ID or publication reference and download it, so that I can
answer reviewer questions or reproduce an analysis.

**Description**
Archives are searchable by ID, title, publication reference, query ID and date. All users with access can view
archive metadata and checksums; downloading the archive package (which always contains patient-level data) is
restricted to the data steward. Each download is logged.

---

#### FR-044 — End of retention and legal deletion

| Field | Value |
|---|---|
| Priority | Should |
| Role(s) | ROL-01 |
| Source | GDPR |
| Depends on | FR-042 |
| Status | Proposed |

**User story**
As a data steward I want to be notified when an archive reaches its retention end date, so that I can decide to
extend or delete it.

**Description**
[90] days before the end date the data steward is notified. Deletion is only possible after the end date, requires
a reason, and leaves a tombstone record (ID, metadata, checksums, deletion reason/date) so the archive's existence
remains verifiable. Early deletion for legal reasons (e.g. a court order) is an administrative procedure outside
the tool, documented in Q-005.

---

#### FR-045 — Update publication reference

| Field | Value |
|---|---|
| Priority | Could |
| Role(s) | ROL-02 |
| Source | Initial requirements |
| Depends on | FR-040 |
| Status | Proposed |

**User story**
As a researcher I want to add the DOI once my paper is published, so that the archive links to the publication.

**Description**
The publication reference is stored as versioned, append-only metadata next to the immutable package; the
package contents themselves do not change.

---

### 3.6 Administration, security and audit

#### FR-050 — Configuration

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-03 |
| Source | Operations |
| Depends on | — |
| Status | Proposed |

**Description**
All configuration (database connection(s), schema names, repositories, output targets, archive storage, release
mode, limits, identity provider) shall be settable via a configuration file and environment variables, so that
deployment can be fully automated. Secrets are referenced, never stored in the configuration file. A
"test connection" action is available for the database, repositories and output targets.

---

#### FR-051 — Audit log

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-04 |
| Source | NFR-005, SEC-005 |
| Depends on | — |
| Status | Proposed |

**Description**
Every security-relevant action shall be logged append-only with timestamp (UTC), actor (user or system client),
action, object and outcome: logins, configuration changes, repository syncs, query enable/disable, schedule
changes, runs, release decisions, publications, downloads, revocations, archive requests/approvals/downloads/
deletions. The audit log is viewable and exportable (CSV/JSON) by the auditor and can be forwarded to a
syslog/SIEM.

---

#### FR-052 — User and role management

| Field | Value |
|---|---|
| Priority | Must |
| Role(s) | ROL-03 |
| Source | NFR-003, NFR-004 |
| Depends on | INT-007 |
| Status | Proposed |

**Description**
Users log in via OIDC (INT-007); roles are mapped from IdP groups/claims. A local-accounts fallback should
exist for sites without an IdP. Machine clients (FL node) authenticate with API tokens or OAuth2 client
credentials, each scoped to specific queries/schedules.

---

#### FR-053 — Notifications

| Field | Value |
|---|---|
| Priority | Should |
| Role(s) | ROL-01, ROL-03 |
| Source | Operations |
| Depends on | INT-008 |
| Status | Proposed |

**Description**
Notifications by e-mail and/or webhook for: failed runs, results awaiting release, sync/approval failures
(incl. branch protection disabled), new query
versions for pinned schedules, archive requests, integrity failures and retention end dates. Recipients are
configurable per event type.

---

## 4. Data requirements

### 4.1 Data model (logical)
> Internal data model of the tool (not the OMOP CDM). Result data itself lives in Parquet files, not in this
> database.

```mermaid
erDiagram
    QUERY_REPOSITORY ||--o{ QUERY_VERSION : contains
    QUERY_VERSION ||--o| SITE_QUERY_SELECTION : "enabled as"
    SITE_QUERY_SELECTION ||--o{ SCHEDULE : "scheduled by"
    SCHEDULE ||--o{ RUN : creates
    DATA_SOURCE ||--o{ RUN : "executed on"
    RUN ||--o| RESULT_SET : produces
    RESULT_SET ||--o{ PUBLICATION : "published as"
    OUTPUT_TARGET ||--o{ PUBLICATION : receives
    ARCHIVE_REQUEST }o--o{ RESULT_SET : includes
    ARCHIVE_REQUEST ||--o| ARCHIVE_PACKAGE : "results in"
    USER ||--o{ AUDIT_EVENT : performs

    QUERY_REPOSITORY {
        uuid id PK
        string name
        string url
        string approved_ref_pattern
        string secret_ref
        bool enabled
    }
    QUERY_VERSION {
        uuid id PK
        uuid repository_id FK "null for manual"
        string source "git or manual"
        string query_id
        string version
        string commit_sha "null for manual"
        string content_hash
        string uploaded_by
        json manifest
        string approval_status
        string parse_status
    }
    SCHEDULE {
        uuid id PK
        uuid selection_id FK
        string trigger_type
        string cron
        json parameters
        bool active
    }
    RUN {
        uuid id PK
        uuid schedule_id FK
        uuid data_source_id FK
        string status
        datetime started_at
        datetime finished_at
        text rendered_sql
        bigint row_count
    }
    RESULT_SET {
        uuid id PK
        uuid run_id FK
        string storage_path
        json provenance
        string status
    }
    ARCHIVE_PACKAGE {
        string archive_id PK
        string checksum
        string storage_uri
        date retention_until
        string integrity_status
    }
```

### 4.2 Entity descriptions

| Entity | Attribute | Type | Required | Validation / range | Sensitive (personal data?) |
|---|---|---|---|---|---|
| QUERY_VERSION | query_id | string(100) | yes | `^[a-z0-9_]+$`, unique with version per repository | no |
| QUERY_VERSION | commit_sha | string(40/64) | yes | valid Git SHA-1/SHA-256 | no |
| SCHEDULE | parameters | json | yes | validated against manifest parameters | no (should not contain identifiers; to be checked) |
| RUN | rendered_sql | text | yes | — | no |
| RUN | row_count | bigint | no | ≥ 0 | no |
| RESULT_SET | storage_path | string | yes | — | no (the files themselves may be) |
| ARCHIVE_REQUEST | publication_ref | string | no | DOI / PMID / URL format | no |
| USER | email, name | string | yes | — | yes (staff personal data) |
| AUDIT_EVENT | actor, action, object | string | yes | append-only | yes (staff personal data) |

Parquet result files and archive packages always contain pseudonymised patient-level data (special category
personal data) and are treated accordingly.

### 4.3 Data management

| ID | Requirement |
|---|---|
| DR-001 | The OMOP database is the source of truth for patient data; the query repository is the source of truth for query definitions. The tool's internal database holds only operational metadata. |
| DR-002 | Internal metadata is stored in [PostgreSQL; SQLite allowed for single-user/test setups]. |
| DR-003 | Non-archived result sets follow the retention rules of FR-035; default [90 days]. |
| DR-004 | Archive packages are kept for the requested retention period (default [10 years], in line with the [Netherlands Code of Conduct for Research Integrity]). |
| DR-005 | Audit log retention [at least 5 years]; the audit log is never deleted through the tool. |
| DR-006 | Backup of the internal database daily; RPO [24 h], RTO [8 h]. Result sets can be regenerated from the OMOP database and are not backed up; archives rely on the archive storage's own replication. |
| DR-007 | No migration of existing data is needed (new tool). |

---

## 5. External interfaces

> Each interface has its own INT ID. Formal specifications are stored in the repo under `/specs`.

### 5.1 Context diagram

```mermaid
flowchart LR
    DS[Data steward / Researcher / Admin] -->|Web UI / REST| T((OMOP FL Interface))
    GIT[Query repository - Git] -->|INT-002 Git pull| T
    T -->|INT-001 SQL read-only| DB[(OMOP CDM database<br/>PostgreSQL / DuckDB / ...)]
    T -->|INT-003 REST API| FL[FL node]
    T -->|INT-004 S3 upload| S3[(S3-compatible storage)]
    T -->|INT-005 files| VOL[(Shared volume)]
    S3 --> FL
    VOL --> FL
    T -->|INT-006 archive| ARC[(Archive storage<br/>WORM / Object Lock)]
    IDP[Identity provider] -->|INT-007 OIDC| T
    T -->|INT-008 e-mail / webhook| N[Notifications]
```

### 5.2 Interface overview

| ID | External system | Direction | Purpose | Protocol / format | Frequency | External system owner |
|---|---|---|---|---|---|---|
| INT-001 | OMOP CDM database | in (read) | Execute approved queries | SQL via DB driver (PostgreSQL wire, DuckDB file, ODBC/JDBC-like drivers) | per run | Site data warehouse team |
| INT-002 | Query repository (Git) | in | Retrieve approved query definitions | Git over HTTPS/SSH | hourly + on demand | Consortium |
| INT-003 | FL node / API clients | out (pull by client) | Provide result sets | HTTPS REST/JSON + Parquet download | on demand | Site FL node operator |
| INT-004 | S3-compatible storage | out | Publish result sets | S3 API over HTTPS | per run | Site / consortium |
| INT-005 | Shared volume | out | Publish result sets | POSIX file system | per run | Site infrastructure |
| INT-006 | Archive storage | out | Store archive packages immutably | S3 API with Object Lock, or WORM file system | on archive approval | Site infrastructure |
| INT-007 | Identity provider | in | Authenticate users | OIDC (authorization code + PKCE) | on login | Site IT |
| INT-008 | Mail server / webhook receiver | out | Notifications | SMTP / HTTPS webhook (JSON) | on event | Site IT |

### 5.3 Interface details

#### INT-001 — Tool → OMOP CDM database

| Field | Value |
|---|---|
| Purpose | Execute approved, rendered SQL and stream results |
| Direction / initiative | Pull, initiated by the tool |
| Protocol & transport | PostgreSQL: libpq/psycopg over TLS; DuckDB: embedded, database file mounted read-only; others via pluggable connector |
| Data format & schema | OMOP CDM v5.3 / v5.4; schema names from configuration (`cdm_schema`, `vocabulary_schema`, `results_schema`) |
| Endpoint(s) | Per environment in configuration |
| Authentication & authorization | Dedicated read-only database account (SELECT on CDM and vocabulary schemas only); password/cert via secret reference |
| Frequency / volume | Per run; result sizes from a few rows up to [10 million] rows |
| Latency requirement | n/a (batch); statement timeout per FR-022 |
| Error handling | Connection errors retried 3× with backoff before the run fails; query errors fail the run immediately |
| Idempotency | Runs are read-only and therefore idempotent; a retried run gets a new run ID |
| Versioning | CDM version read from `cdm_source.cdm_version` and checked against the manifest's `cdm_versions` |
| Test/mock options | OHDSI Eunomia / synthetic (Synthea-based) OMOP datasets in DuckDB and PostgreSQL |
| Related FRs | FR-020, FR-021, FR-022, FR-014 |

#### INT-002 — Query repository (Git) → Tool

| Field | Value |
|---|---|
| Purpose | Retrieve approved query definitions |
| Direction / initiative | Pull by the tool (optionally triggered by a webhook) |
| Protocol & transport | Git over HTTPS (token) or SSH (deploy key) |
| Data format & schema | Directory per query with `query.yaml` (DOC-04) + SQL files |
| Authentication & authorization | Read-only deploy key / token |
| Error handling | Sync failure keeps the last known good state; administrator notified after [3] consecutive failures |
| Versioning | Commit SHA per query version; manifest `version` (SemVer) |
| Test/mock options | Local bare Git repository in tests |
| Related FRs | FR-001 – FR-005 |

Proposed repository layout:
```
queries/
  cohort_lung_ct/
    query.yaml
    cohort_lung_ct.sql
    README.md
  person_count_by_year/
    ...
```

#### INT-003 — REST API (FL node and users)

| Field | Value |
|---|---|
| Purpose | List and download result sets; manage queries, schedules, runs and archives |
| Direction / initiative | Pull by client |
| Protocol & transport | HTTPS REST, JSON; Parquet as `application/vnd.apache.parquet` |
| Data format & schema | `specs/api.openapi.yaml` (DOC-03), generated from code |
| Endpoint(s) | `https://<host>/api/v1/...` |
| Authentication & authorization | Users: OIDC bearer token; machine clients: OAuth2 client credentials or scoped API token; optional mTLS |
| Frequency / volume | Low (tens of requests per hour); downloads up to several GB |
| Latency requirement | Metadata endpoints p95 < 500 ms |
| Error handling | RFC 9457 problem+json error responses |
| Versioning | URL-versioned (`/v1`); breaking changes only in a new major version |
| Rate limits / quotas | Configurable per client |
| Related FRs | FR-032, FR-043, and management functions |

Key endpoints (draft):

| Method | Path | Description |
|---|---|---|
| GET | `/api/v1/queries` | Query catalogue |
| GET | `/api/v1/queries/{id}/versions/{version}` | Query details incl. SQL |
| POST | `/api/v1/queries` | Upload a manual query definition (zip), if allowed (FR-006) |
| POST | `/api/v1/selections` | Enable a query at a version |
| POST / GET / PATCH | `/api/v1/schedules` | Manage schedules |
| GET | `/api/v1/runs`, `/api/v1/runs/{run_id}` | Run status and history |
| POST | `/api/v1/runs/{run_id}/cancel` | Cancel a run |
| GET | `/api/v1/results?query_id=&schedule_id=&since=` | List result sets |
| GET | `/api/v1/results/{result_id}` | Result metadata (provenance) |
| GET | `/api/v1/results/{result_id}/files/{name}` | Download Parquet file |
| GET | `/api/v1/results/latest?schedule_id=` | Latest successful result set |
| POST | `/api/v1/archives` | Request archive |
| POST | `/api/v1/archives/{id}/approve` / `reject` | Decide on archive request |
| GET | `/api/v1/archives/{id}` / `/download` | Archive metadata / package |

**Example message** — `GET /api/v1/results/{result_id}`
```json
{
  "result_id": "c0a8012e-…",
  "run_id": "run-0142",
  "query": {"id": "cohort_lung_ct", "version": "1.2.0", "commit_sha": "a1b2c3d…"},
  "parameters": {"start_date": "2015-01-01"},
  "data_source": {"engine": "postgresql", "cdm_version": "5.4", "vocabulary_version": "v5.0 30-AUG-26"},
  "finished_at": "2027-01-11T02:14:07Z",
  "row_count": 1873,
  "patient_count": 1873,
  "purpose": "Project LUNG-FL: survival prediction after lung cancer diagnosis",
  "files": [{"name": "part-00000.parquet", "size": 4211, "sha256": "9f86d0…"}]
}
```

**Acceptance criteria**
```gherkin
Scenario: FL node only sees authorised results
  Given FL node client "fl-node-1" is authorised for schedule "weekly-lung" only
  When  it calls GET /api/v1/results
  Then  only result sets of "weekly-lung" are returned
```

#### INT-004 — Tool → S3-compatible storage

| Field | Value |
|---|---|
| Purpose | Publish result sets for FL nodes reading from object storage |
| Protocol & transport | S3 API over HTTPS (multipart upload for large files) |
| Data format & schema | Layout of FR-030 under the configured prefix |
| Authentication & authorization | Access key/secret via secret reference, or IAM role / web identity |
| Error handling | Retry 5× with exponential backoff; then notify and allow manual retry |
| Idempotency | Object keys contain the run ID; re-upload overwrites identical content; `_SUCCESS` last |
| Test/mock options | MinIO container in integration tests |
| Related FRs | FR-033 |

#### INT-005 — Tool → shared volume

| Field | Value |
|---|---|
| Purpose | Publish result sets to a directory read by a co-located FL node |
| Protocol & transport | POSIX file system (bind mount / Kubernetes PVC) |
| Error handling | Write to temp dir + atomic rename; disk-full fails the publication and notifies |
| Related FRs | FR-034 |

#### INT-006 — Tool → archive storage

| Field | Value |
|---|---|
| Purpose | Immutable storage of archive packages |
| Protocol & transport | S3 API with Object Lock (compliance mode, retention = archive retention), or WORM file system |
| Error handling | Archive creation is all-or-nothing; on failure the request stays "approved, pending storage" and is retried |
| Test/mock options | MinIO with Object Lock enabled |
| Related FRs | FR-041 – FR-044 |

#### INT-007 — Identity provider → Tool

OIDC authorization code flow with PKCE; roles derived from a configurable groups/roles claim. See FR-052.

#### INT-008 — Tool → notifications

SMTP (TLS) for e-mail; HTTPS POST with JSON payload (event type, object ID, link; never result data) and HMAC
signature for webhooks. See FR-053.

### 5.4 User interface (general)
Web UI served by the tool, for current versions of Chrome, Edge and Firefox. Language: English (UI texts
translatable; Dutch [Could]). Accessibility WCAG 2.1 AA. Main screens: query catalogue & details, selections,
schedules, runs (incl. release of first results), results, archives, audit log, configuration. Everything that can be done in
the UI can also be done via the REST API. A CLI client is [Could].

### 5.5 Other interfaces
- Prometheus metrics endpoint (`/metrics`) and health endpoints (`/healthz`, `/readyz`).
- Structured JSON logging to stdout.

---

## 6. Non-functional requirements (quality requirements)

> Organized according to ISO/IEC 25010. Each requirement is measurable.

| ID | Characteristic (ISO 25010) | Requirement | Measurable criterion | Priority |
|---|---|---|---|---|
| NFR-001 | Performance efficiency | Responsive UI and API | p95 < 500 ms for metadata endpoints with 20 concurrent users | Must |
| NFR-002 | Performance efficiency | Bounded memory during result writing | Peak memory < [1 GB] for a 10-million-row result (streaming) | Must |
| NFR-003 | Performance efficiency | Low overhead | Tool overhead (Parquet write + publish) < 20% of query execution time for results < 1 GB | Should |
| NFR-004 | Reliability / availability | Availability | 99% during office hours; scheduled runs missed due to downtime are caught up once at start-up (configurable) | Should |
| NFR-005 | Reliability | Consistency of published results | Consumers never see partial result sets (`_SUCCESS` marker / atomic rename); verified by test | Must |
| NFR-006 | Security | Authentication | OIDC via site IdP; MFA enforced by IdP; machine clients via client credentials / scoped tokens | Must |
| NFR-007 | Security | Authorization | Role-based according to §2.2, deny by default; per-client scoping for result access | Must |
| NFR-008 | Security | Audit logging | All actions of FR-051 logged; append-only; retained ≥ [5 years] | Must |
| NFR-009 | Security | Transport and storage encryption | TLS 1.2+ on all network interfaces; server-side encryption for S3 and archive | Must |
| NFR-010 | Security | Secure development | No high/critical findings in dependency scan (e.g. pip-audit/Trivy) and SAST at release; container runs as non-root, read-only root FS | Must |
| NFR-011 | Maintainability | Test coverage | ≥ 80% unit test coverage on domain logic; integration tests on PostgreSQL and DuckDB | Must |
| NFR-012 | Maintainability | Extensibility | A new database connector or output target can be added by implementing one interface, without changes to core modules | Should |
| NFR-013 | Maintainability | Documentation | README, admin guide, query author guide, API docs generated from code | Must |
| NFR-014 | Portability | Deployment | Single Docker image (amd64 + arm64); docker-compose example and Helm chart [Could]; configuration via env variables / config file | Must |
| NFR-015 | Usability | Accessibility | WCAG 2.1 AA | Should |
| NFR-016 | Usability | Learnability | A data steward can enable and schedule a query without training in < 10 minutes (usability test with 3 users) | Should |
| NFR-017 | Compatibility | Interoperability | OMOP CDM v5.3/v5.4; Parquet readable by pyarrow, pandas, polars, DuckDB, R arrow and Spark | Must |
| NFR-018 | Scalability | Volume | 100 enabled queries, 50 schedules, 1,000 runs/month, 10 million rows per run without redesign | Should |
| NFR-019 | Reproducibility | Re-run gives same result | Re-running a pinned query on an unchanged database yields a Parquet file with identical content hash (deterministic ordering required by query author guide) | Should |

---

## 7. Privacy, information security and compliance

| ID | Topic | Requirement / status |
|---|---|---|
| SEC-001 | Processing of personal data | Yes. OMOP data is pseudonymised health data (special category, GDPR art. 9). Every result set is a patient-level subset and remains pseudonymised personal data; it stays within the site's trust boundary (CON-09) and is only processed further by the local FL node. Staff personal data in user and audit records. |
| SEC-002 | Legal basis & DPIA | Determined per project by the data-holding organisation (e.g. scientific research, GDPR art. 9(2)(j) / UAVG art. 24). A DPIA for the tool deployment is [required — to be performed by each site] (DOC-05). |
| SEC-003 | Pseudonymisation & data minimisation | The tool does not pseudonymise itself; it relies on the OMOP database being pseudonymised. Its main privacy function is data minimisation (GDPR art. 5(1)(c)): only the subset defined by a reviewed query on `main`, enabled by the site's data steward, is handed over (FR-003, FR-010); what that subset contains is decided in the query review, not checked by the tool. Anonymisation/disclosure control of aggregates is done by the FL platform. |
| SEC-004 | Data storage location | All result sets and archives are stored within the site's infrastructure or storage approved by the site, within the EU. |
| SEC-005 | Standards framework | [NEN 7510 / ISO 27001] of the hosting organisation; logging aligned with NEN 7513 where applicable. |
| SEC-006 | Data processing / sharing agreements | Not with the tool itself (runs at the site). Use of results by the consortium is covered by the project's data transfer / collaboration agreements; the data steward's justification (FR-010) references them. |
| SEC-007 | Medical device? | No: the tool does not provide information for diagnosis or treatment of individual patients; it is research infrastructure. Not in scope of MDR/IVDR. [To be confirmed by regulatory advisor.] |
| SEC-008 | Secrets management | No secrets in code, configuration files or the internal database; secrets via environment variables, Docker/Kubernetes secrets or [HashiCorp Vault]. |
| SEC-009 | Principle of least privilege | Read-only DB account limited to CDM and vocabulary schemas; FL node clients scoped to specific schedules; administrators have no default access to result contents. |

---

## 8. Technical guidelines for construction (for Claude Code)

> Proposed choices; to be confirmed (see §10.3). Copy the agreed items into `CLAUDE.md`.

| Topic | Choice |
|---|---|
| Programming language & version | Python 3.12+ |
| Framework(s) | FastAPI (REST API), Pydantic v2 (models/validation), SQLAlchemy 2 (internal DB + DB connectors), pyarrow (Parquet), APScheduler or equivalent (scheduling), GitPython / dulwich or the `git` CLI (repository sync), boto3 (S3); UI: [server-rendered (HTMX) / React] (Q-006) |
| SQL dialect translation | [sqlglot / OHDSI SqlRender] (DEC-001) |
| Database | Internal: PostgreSQL 16 (SQLite for development/tests). OMOP: PostgreSQL, DuckDB (MVP) |
| Architectural style | Modular monolith with hexagonal boundaries: core domain (queries, schedules, runs, results, archives) with ports for `DatabaseConnector`, `OutputTarget`, `ArchiveStore`, `QuerySource`, `Notifier` |
| Folder structure | `src/omop_fl_interface/{domain,api,connectors,outputs,archive,scheduler,repository,ui}`, `tests/{unit,integration,e2e}`, `specs/`, `docs/`, `deploy/` |
| Code conventions / linting | ruff (lint + format), mypy (strict on domain), pre-commit |
| Test strategy | pytest unit tests; integration tests with Testcontainers (PostgreSQL, MinIO) and DuckDB Eunomia dataset; API contract tests against OpenAPI; Gherkin scenarios from this document as pytest-bdd tests |
| CI/CD | GitHub Actions: lint, type-check, tests, coverage ≥ 80%, dependency & container scan, build multi-arch image |
| Environments | dev / test / acceptance / production (per site) |
| License | Apache-2.0 |
| Packaging | `uv` for dependency management; Docker image as primary distribution |
| Libraries that must *not* be used | Libraries without an OSI-approved license; no ORM-generated writes against the OMOP database |

### 8.1 Build order / releases

| Release | Content (requirement IDs) | Goal / milestone |
|---|---|---|
| MVP (v0.1) | FR-001 – FR-005, FR-010 – FR-013, FR-020 – FR-024, FR-030 – FR-032, FR-034, FR-050, FR-051 (basic), INT-001 (PostgreSQL, DuckDB), INT-002, INT-003, INT-005 | End-to-end: approved query → scheduled run → Parquet on volume and via API, on a synthetic OMOP database |
| v0.2 | FR-006, FR-033, FR-052, FR-053, INT-004, INT-007, INT-008 | Pilot at one site with real (pseudonymised) data |
| v0.3 | FR-040 – FR-043, INT-006 | Archiving for publications |
| v1.0 | FR-014, FR-035, FR-036, FR-044, FR-045, SQL Server connector, NFRs fully met | Production at all consortium sites |

---

## 9. Verification and acceptance

### 9.1 Test strategy
- **Automated tests:** every Gherkin scenario in this document becomes an automated test (pytest-bdd).
  Integration tests run against PostgreSQL and DuckDB with the OHDSI Eunomia (synthetic) dataset, MinIO for S3
  and Object Lock, and a local Git repository with a `main` branch and feature branches (plus a mocked Git
  hosting API for the branch-protection check).
- **Security tests:** SQL-injection tests on parameters, attempts at write statements, authorisation matrix
  tests per role and per machine client, dependency/container scanning.
- **Review:** code review on every pull request; privacy/security review before the pilot (v0.2).
- **Pilot:** user acceptance test with the data steward(s) of [pilot site] on pseudonymised data.

### 9.2 Traceability matrix

| Requirement ID | Design / component | Test ID(s) | Status |
|---|---|---|---|
| FR-001 – FR-005 | `repository` module | [TC-001 …] | Open |
| FR-010 – FR-014 | `scheduler`, `domain.schedules` | | Open |
| FR-020 – FR-024 | `connectors`, `domain.runs`, `domain.minimisation` | | Open |
| FR-030 – FR-036 | `outputs`, `api.results` | | Open |
| FR-040 – FR-045 | `archive` | | Open |
| FR-050 – FR-053 | `config`, `audit`, `auth`, `notify` | | Open |
| INT-001 – INT-008 | see §5.3 | | Open |
| NFR-001 – NFR-019 | — | | Open |

### 9.3 Definition of Done
- [ ] All acceptance criteria of the requirement pass as automated tests
- [ ] Code has been reviewed
- [ ] Documentation has been updated (incl. OpenAPI spec and query author guide where relevant)
- [ ] No open critical or high security findings
- [ ] Audit events are emitted for new actions
- [ ] Works on both PostgreSQL and DuckDB

---

## 10. Open issues, risks and decisions

### 10.1 Open questions

| ID | Question | Owner | Deadline | Answer |
|---|---|---|---|---|
| Q-001 | Which FL platform(s) must be supported first? | Johan van Soest | 2026-12-07 | None in particular: platform-agnostic (DEC-004). |
| Q-002 | What exactly counts as "approved" in the consortium? | Johan van Soest | 2026-12-07 | A commit on the protected `main` branch (DEC-005). |
| Q-003 | Are record-level outputs needed for the first use cases, or only aggregates? | Johan van Soest | 2026-12-07 | Always patient-level Parquet; aggregation is done by the FL platform (DEC-006). |
| Q-004 | Archive package format? | Johan van Soest | 2026-12-07 | No specific standard; simple documented directory/zip layout (DEC-007). |
| Q-005 | Procedure for early deletion of archives (legal request, withdrawn consent). | [name] | [date] | |
| Q-006 | UI technology: server-rendered (HTMX) or SPA (React)? | [name] | [date] | |
| Q-007 | Which other database engines are in use at consortium sites (SQL Server, Oracle, Databricks, …)? | [name] | [date] | |
| Q-008 | (a) Default content of a column deny-list. (b) Should the first result of a new schedule be held back for review by the data steward before publication? | Johan van Soest | 2026-12-07 | (a) No deny-list: column choice is part of the query approval (DEC-009). (b) Configurable per site; default is immediate release (DEC-008). |
| Q-010 | Which Git hosting platforms must the branch-protection check support? | Johan van Soest | 2026-12-07 | GitHub and GitLab (incl. self-hosted GitLab). |
| Q-009 | Should one instance support multiple OMOP databases (e.g. production and research copy)? | [name] | [date] | |

### 10.2 Risks

| ID | Risk | Likelihood (L/M/H) | Impact (L/M/H) | Mitigation |
|---|---|---|---|---|
| RSK-001 | SQL dialect differences make queries fail or give different results across engines. | H | M | Dialect-neutral SQL + translation (DEC-001), per-dialect overrides, CI tests on all supported engines with the same reference dataset. |
| RSK-002 | A reviewed query returns more patients or variables than the research question needs (e.g. a too-broad cohort definition). | M | H | Query review on protected `main` (FR-003), site-level enablement (FR-010), patient counts visible per run, optional release of first result, query author guide. |
| RSK-007 | Patient-level result sets are exposed outside the site (e.g. a misconfigured S3 bucket). | L | H | CON-09, scoped access per client (FR-052), encryption (NFR-009), configuration review in the deployment checklist. |
| RSK-003 | Heavy queries degrade the performance of the OMOP database used by others. | M | M | Timeouts, concurrency limits, scheduling at night (FR-022), optionally a read replica. |
| RSK-004 | Compromise of the query repository leads to malicious SQL being "approved". | L | H | Protected `main` branch with mandatory review in the Git hosting platform, branch-protection check (FR-003), site-level enablement and version pinning (FR-010, FR-013), read-only enforcement (FR-020). |
| RSK-005 | Sites lack WORM/Object Lock storage for archives. | M | M | Support plain storage with checksum verification as fallback, clearly marked "not immutable". |
| RSK-006 | Hospital IT policies block outbound Git access. | M | M | Support an internal mirror of the query repository, or manual query definitions (FR-006). |
| RSK-008 | A manually added query differs from the reviewed version in the consortium repository. | M | M | Content hash shown in catalogue, run metadata and archives, so it can be compared with the repository; manual upload is off by default and limited to data stewards; audit log. |

### 10.3 Decision log

| ID | Date | Decision | Rationale | Made by |
|---|---|---|---|---|
| DEC-001 | [date] | [Proposed] Queries are written in one dialect-neutral SQL (OHDSI SQL / SQL Server-like syntax) and translated per engine, with optional per-dialect overrides. Translation library [sqlglot vs. SqlRender] to be chosen. | OHDSI community convention; avoids maintaining N versions of every query. | [name] |
| DEC-002 | [date] | [Proposed] Python + FastAPI + pyarrow stack (§8). | Strong Parquet/Arrow ecosystem, fits data science teams at partner sites. | [name] |
| DEC-003 | [date] | [Proposed] One instance per site (per FL node); no central multi-site deployment. | Data may not leave the site; aligns with FL architecture. | [name] |
| DEC-004 | 2026-12-07 | The tool is FL-platform agnostic (vantage6, LinkSight, NVIDIA FLARE, …); no platform gets priority or platform-specific integration. | Sites use different platforms; generic channels (REST, S3, volume) + Parquet suffice. | Johan van Soest |
| DEC-005 | 2026-12-07 | A query is approved when it is on the protected `main` branch of the query repository. No signed tags/commits. | Review via pull/merge requests in the Git platform is the approval process. | Johan van Soest |
| DEC-006 | 2026-12-07 | Result sets are always patient-level Parquet files. No aggregate outputs or disclosure control in the tool. | Aggregation is part of the FL platform; the tool's role is to deliver a minimal subset of the OMOP database (GDPR data minimisation). | Johan van Soest |
| DEC-007 | 2026-12-07 | No specific archive packaging standard; a simple, documented directory/zip layout with checksums. | No requirement for a standard; keeps implementation simple. | Johan van Soest |
| DEC-008 | 2026-12-07 | Gated release of the first result of a new schedule is a per-site setting; default is immediate release. | Only needed for hospitals whose policy requires a manual check; should not slow down other sites. | Johan van Soest |
| DEC-009 | 2026-12-07 | No site-level column deny-list. | Which columns a query returns is decided when the query is approved on the protected `main` branch; a second check in the tool adds nothing. | Johan van Soest |
| DEC-010 | 2026-12-07 | For now, the tool performs no checks on query content: no static SQL analysis (read-only statements, `SELECT *`) and no comparison of the result with the manifest's `output` section. Read-only execution is still enforced by the database account and read-only transactions (FR-020). | The query review on the protected `main` branch is the control; may be revisited later. | Johan van Soest |
| DEC-011 | 2026-12-07 | Query definitions can also be added manually (upload) by a data steward, as a per-site option (FR-006). | Supports sites without (any) Git access (CON-06). | Johan van Soest |

---

## Appendices

- **A.** Wireframes / mockups — [to be added]
- **B.** API specification (`specs/api.openapi.yaml`) and query manifest schema (`specs/query-manifest.schema.json`) — to be created
- **C.** Test data: OHDSI Eunomia (GiBleed) and Synthea-based synthetic OMOP datasets
- **D.** DPIA and other compliance documents — per site
