# Functional Design & Requirements — [Name of the tool]

> **Template basis:** ISO/IEC/IEEE 29148:2018 (Software Requirements Specification), supplemented with
> ISO/IEC 25010 (quality characteristics), arc42 §3 (context & interfaces) and Gherkin acceptance criteria.
>
> **Instructions for use:** replace everything between `[square brackets]`, remove sections that do not apply
> (write "N/A" with a reason instead) and remove these instruction blocks (`>`) once the document is complete.
> Give every requirement a unique ID — Claude Code and reviewers refer to it.

---

## 0. Document control

| Field | Value |
|---|---|
| Document version | [0.1] |
| Status | [Draft / In review / Approved] |
| Author(s) | [name] |
| Reviewers | [name, role] |
| Sponsor / product owner | [name] |
| Last updated | [YYYY-MM-DD] |

### 0.1 Change history

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | [date] | [name] | Initial draft |

### 0.2 Related documents

| ID | Document | Location / link |
|---|---|---|
| DOC-01 | [e.g. project plan, DPIA, existing API specification] | [link] |

---

## 1. Introduction

### 1.1 Purpose of this document
[What does this document describe and who is it intended for (developers, Claude Code, testers, sponsor)?]

### 1.2 Purpose of the tool (problem statement)
[What problem does the tool solve? What currently goes wrong or takes too much time? 3–6 sentences.]

### 1.3 Scope
**In scope:**
- [functionality / process]

**Out of scope (explicit):**
- [what the tool does *not* do — prevents Claude Code from building it]

### 1.4 Glossary

| Term / abbreviation | Meaning |
|---|---|
| [term] | [definition] |

---

## 2. Overall description

### 2.1 Product context
[Is it a new standalone tool, an extension, or a replacement of an existing system? Where does it fit in the landscape?]

### 2.2 User roles (stakeholders & actors)

| Role ID | Role | Description | Permissions (general) | Estimated number |
|---|---|---|---|---|
| ROL-01 | [e.g. Researcher] | [what this user does] | [read / write / manage] | [n] |
| ROL-02 | [e.g. Administrator] | | | |
| ROL-SYS-01 | [external system as actor] | | | N/A |

### 2.3 Business processes / workflows
> Describe the process step by step, optionally with a Mermaid diagram.

```mermaid
flowchart LR
    A[Start] --> B[Step 1]
    B --> C{Decision}
    C -->|yes| D[Step 2a]
    C -->|no| E[Step 2b]
```

### 2.4 Constraints

| ID | Constraint | Explanation |
|---|---|---|
| CON-01 | [e.g. must run on Azure / on-premise] | |
| CON-02 | [e.g. mandatory programming language, framework, license: open source] | |
| CON-03 | [e.g. laws and regulations: GDPR, NEN 7510, MDR] | |

### 2.5 Assumptions and dependencies

| ID | Assumption / dependency | Consequence if it does not hold |
|---|---|---|
| ASM-01 | [e.g. system X provides data via a REST API] | |

---

## 3. Functional requirements

> **Format per requirement:** one requirement per block, unique ID, priority according to MoSCoW
> (Must / Should / Could / Won't), a user story and testable acceptance criteria in Given/When/Then.
> Group requirements by functional area (module/feature).
> Use "shall" for mandatory and "should" for desired requirements.

### 3.1 [Functional area A, e.g. User management]

#### FR-001 — [Short title]

| Field | Value |
|---|---|
| Priority | [Must / Should / Could / Won't] |
| Role(s) | [ROL-01] |
| Source | [who requested this / which document] |
| Depends on | [FR-xxx, INT-xxx] |
| Status | [Proposed / Agreed / Built / Tested] |

**User story**
As a [role] I want [functionality], so that [value/goal].

**Description**
[Detailed description of the behaviour, including business rules.]

**Business rules**
- BR-001: [e.g. a project always has exactly one owner]

**Acceptance criteria**
```gherkin
Scenario: [name of the scenario]
  Given [initial situation]
  When  [action by the user or the system]
  Then  [expected result]

Scenario: [error situation / edge case]
  Given [initial situation]
  When  [invalid action]
  Then  [error message / behaviour]
```

**UI notes (optional)**
[Reference to wireframe/mockup, or a short description of screens and fields.]

---

#### FR-002 — [Short title]
[Repeat block]

### 3.2 [Functional area B]
[...]

---

## 4. Data requirements

### 4.1 Data model (logical)
> Describe the main entities and relationships. A Mermaid ER diagram works well for Claude Code.

```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : "has"
    ENTITY_A {
        uuid id PK
        string name
        datetime created_at
    }
```

### 4.2 Entity descriptions

| Entity | Attribute | Type | Required | Validation / range | Sensitive (personal data?) |
|---|---|---|---|---|---|
| [ENTITY_A] | [name] | [string(255)] | [yes] | [unique within project] | [no] |

### 4.3 Data management

| ID | Requirement |
|---|---|
| DR-001 | [Retention period: e.g. log data 1 year, then delete] |
| DR-002 | [Origin/ownership of the data: which system is the "source of truth"?] |
| DR-003 | [Backup / recovery: RPO / RTO] |
| DR-004 | [Migration of existing data, if applicable] |

---

## 5. External interfaces

> Based on ISO/IEC/IEEE 29148 "external interface requirements" and arc42 §3 (context & scope).
> Each interface gets its own INT ID. Refer to a formal specification
> (OpenAPI, AsyncAPI, FHIR profile, JSON Schema) where one exists — store it in the repo under `/specs`.

### 5.1 Context diagram

```mermaid
flowchart LR
    U[User] --> T((New tool))
    T <-->|INT-001 REST| S1[System 1]
    T -->|INT-002 SFTP export| S2[System 2]
    S3[Identity provider] -->|INT-003 OIDC| T
```

### 5.2 Interface overview

| ID | External system | Direction | Purpose | Protocol / format | Frequency | External system owner |
|---|---|---|---|---|---|---|
| INT-001 | [name] | [in / out / both] | [what is exchanged] | [REST/JSON, FHIR, HL7v2, SFTP/CSV, webhook, DB] | [real-time / daily / on demand] | [contact person] |

### 5.3 Interface details

#### INT-001 — [Tool] ↔ [External system]

| Field | Value |
|---|---|
| Purpose | [why this interface] |
| Direction / initiative | [who initiates the exchange: push or pull] |
| Protocol & transport | [HTTPS REST, gRPC, message queue, SFTP …] |
| Data format & schema | [JSON according to `specs/int-001.openapi.yaml`, FHIR R4 Patient …] |
| Endpoint(s) | [URL per environment: test / acceptance / production] |
| Authentication & authorization | [OAuth2 client credentials, API key, mTLS, OIDC] |
| Data fields (mapping) | see table below |
| Frequency / volume | [e.g. 500 messages per day, peak 50/min] |
| Latency requirement | [e.g. < 2 s] |
| Error handling | [retry policy, backoff, dead-letter, notification to administrator] |
| Idempotency | [how we prevent duplicate processing] |
| Versioning | [API version, how we handle changes] |
| Rate limits / quotas | [imposed by external system] |
| Test/mock options | [sandbox available? mock server needed?] |
| Related FRs | [FR-001, FR-004] |

**Field mapping**

| Field in tool | Field in external system | Transformation | Required |
|---|---|---|---|
| [project.name] | [study.title] | [trim, max 200 characters] | [yes] |

**Example message**
```json
{
  "example": "request or response"
}
```

**Acceptance criteria**
```gherkin
Scenario: External system unreachable
  Given [External system] returns a timeout
  When  the tool performs [action]
  Then  the message is resent at most [3] times
  And   the administrator receives a notification after the last failed attempt
```

### 5.4 User interface (general)
[Platform (web, desktop, CLI), supported browsers, language(s), house style, accessibility (e.g. WCAG 2.1 AA).]

### 5.5 Other interfaces
[Hardware, file import/export, e-mail/notifications, reporting.]

---

## 6. Non-functional requirements (quality requirements)

> Organized according to ISO/IEC 25010. Make each requirement measurable (number + measurement method).

| ID | Characteristic (ISO 25010) | Requirement | Measurable criterion | Priority |
|---|---|---|---|---|
| NFR-001 | Performance efficiency | [Pages load quickly] | [95% of requests < 1 s with 50 concurrent users] | [Must] |
| NFR-002 | Reliability / availability | | [99.5% during office hours] | |
| NFR-003 | Security | [Authentication via SSO] | [OIDC via [IdP], MFA mandatory] | |
| NFR-004 | Security | [Authorization] | [role-based according to §2.2] | |
| NFR-005 | Security | [Audit logging] | [who, what, when for all changes; retained 1 year] | |
| NFR-006 | Maintainability | [Test coverage] | [≥ 80% unit test coverage on domain logic] | |
| NFR-007 | Maintainability | [Documentation] | [README, API docs generated from code] | |
| NFR-008 | Portability | [Deployment] | [Docker container, configuration via env variables] | |
| NFR-009 | Usability | [Accessibility] | [WCAG 2.1 AA] | |
| NFR-010 | Compatibility | [Interoperability] | [e.g. FHIR R4 / OMOP CDM] | |
| NFR-011 | Scalability | | [e.g. 10× current volume without redesign] | |

---

## 7. Privacy, information security and compliance

| ID | Topic | Requirement / status |
|---|---|---|
| SEC-001 | Processing of personal data | [Yes/no; which categories; special categories of personal data (health)?] |
| SEC-002 | Legal basis & DPIA | [GDPR legal basis; DPIA required / performed (refer to DOC-xx)] |
| SEC-003 | Pseudonymization / anonymization | [where and how] |
| SEC-004 | Data storage location | [e.g. only within the EU] |
| SEC-005 | Standards framework | [e.g. NEN 7510, ISO 27001, BIO] |
| SEC-006 | Data processing agreements | [with which parties] |
| SEC-007 | Medical device? | [Does the tool fall under the MDR/IVDR? If so: classification] |
| SEC-008 | Secrets management | [no secrets in code; use [vault / env]] |

---

## 8. Technical guidelines for construction (for Claude Code)

> This section is not part of ISO 29148, but helps an AI coding assistant build consistently.
> Also copy the fixed agreements from here into `CLAUDE.md` in the repository.

| Topic | Choice |
|---|---|
| Programming language & version | [e.g. Python 3.12 / TypeScript 5] |
| Framework(s) | [e.g. FastAPI, React] |
| Database | [e.g. PostgreSQL 16] |
| Architectural style | [e.g. modular monolith, hexagonal, microservices] |
| Folder structure | [sketch briefly or refer] |
| Code conventions / linting | [e.g. ruff, black, eslint, prettier] |
| Test strategy | [unit, integration, e2e; tools: pytest, Playwright] |
| CI/CD | [e.g. GitHub Actions; which checks are mandatory] |
| Environments | [dev / test / acceptance / production] |
| License | [e.g. Apache-2.0] |
| Libraries that must *not* be used | [..] |

### 8.1 Build order / releases

| Release | Content (requirement IDs) | Goal / milestone |
|---|---|---|
| MVP (v0.1) | [FR-001, FR-002, INT-001] | [working prototype] |
| v1.0 | [...] | |

---

## 9. Verification and acceptance

### 9.1 Test strategy
[How is it demonstrated that the requirements are met: automated tests, review, demo, user acceptance test.]

### 9.2 Traceability matrix

| Requirement ID | Design / component | Test ID(s) | Status |
|---|---|---|---|
| FR-001 | [module/file] | [TC-001, TC-002] | [Open / Passed] |
| INT-001 | | | |
| NFR-001 | | | |

### 9.3 Definition of Done
- [ ] All acceptance criteria of the requirement pass as automated tests
- [ ] Code has been reviewed
- [ ] Documentation has been updated
- [ ] No open critical security findings
- [ ] [add more]

---

## 10. Open issues, risks and decisions

### 10.1 Open questions

| ID | Question | Owner | Deadline | Answer |
|---|---|---|---|---|
| Q-001 | [question] | [name] | [date] | |

### 10.2 Risks

| ID | Risk | Likelihood (L/M/H) | Impact (L/M/H) | Mitigation |
|---|---|---|---|---|
| RSK-001 | [e.g. external system API not yet available] | | | |

### 10.3 Decision log

| ID | Date | Decision | Rationale | Made by |
|---|---|---|---|---|
| DEC-001 | [date] | [decision] | [motivation] | [name] |

---

## Appendices

- **A.** Wireframes / mockups
- **B.** API specifications (OpenAPI / AsyncAPI / FHIR profiles) — in repo under `/specs`
- **C.** Sample data / test datasets
- **D.** Reference to DPIA and other compliance documents
