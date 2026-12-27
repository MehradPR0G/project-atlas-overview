::: {align="center"}
# PROJECT ATLAS

### ENTERPRISE IDENTITY & ACCESS MANAGEMENT PLATFORM

**A Modular Identity Infrastructure for Secure, Multi-Tenant Enterprise
Environments.**

Building a unified foundation for digital identity, authentication,
authorization, and secure application integration.

`<br/>`{=html}

`<img src="https://img.shields.io/badge/PROJECT-ACTIVE_DEVELOPMENT-0D9488?style=for-the-badge" alt="Active Development"/>`{=html}
`<img src="https://img.shields.io/badge/ARCHITECTURE-MODULAR_MONOLITH-6366F1?style=for-the-badge" alt="Modular Monolith"/>`{=html}
`<img src="https://img.shields.io/badge/BACKEND-PYTHON%20%7C%20FASTAPI-3776AB?style=for-the-badge&logo=fastapi&logoColor=white" alt="Python FastAPI"/>`{=html}
`<img src="https://img.shields.io/badge/FRONTEND-REACT%20%7C%20TYPESCRIPT-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="React TypeScript"/>`{=html}
`<img src="https://img.shields.io/badge/INTELLECTUAL_PROPERTY-PROPRIETARY-B91C1C?style=for-the-badge" alt="Proprietary"/>`{=html}

`<br/>`{=html}

[Overview](#01--project-overview) ·
[Capabilities](#03--core-capabilities) ·
[Architecture](#04--architecture) · [Technology](#05--technology-stack)
· [Security](#06--security-architecture) ·
[Roadmap](#07--development-roadmap) · [Vision](#08--product-vision) ·
[Contact](#12--contact--project-ownership)

`<br/>`{=html}

**Identity. Access. Trust.**
:::

------------------------------------------------------------------------

::: {align="center"}
> A centralized identity foundation for organizations, applications, and
> digital ecosystems.
:::

## 01 · Project Overview

Project Atlas is an independently developed Enterprise Identity and
Access Management (IAM) platform. Its purpose is to provide a unified
foundation for identity management, authentication, authorization,
organizational access governance, and application integration.

Modern software environments often contain multiple applications, teams,
organizations, and deployment environments. Managing identities and
access consistently across these boundaries requires more than a
collection of application-specific login systems.

Project Atlas is being engineered to address this problem through a
modular identity infrastructure built around three fundamental pillars:

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td width="33%" align="center">
```
### Identity

Centralized management of digital identities, accounts, and
organizational membership.

```{=html}
</td>
```
```{=html}
<td width="33%" align="center">
```
### Authorization

Structured access governance through roles, permissions, and contextual
policies.

```{=html}
</td>
```
```{=html}
<td width="33%" align="center">
```
### Isolation

Tenant-aware architecture designed to preserve organizational and
customer data boundaries.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
The long-term product direction includes both SaaS and self-hosted
enterprise deployment models. The current development priority is to
stabilize the IAM core before expanding into advanced identity protocols
and broader enterprise capabilities.

------------------------------------------------------------------------

## 02 · Project Status

::: {align="center"}
  -----------------------------------------------------------------------
  Development Area                            Current Status
  ------------------------------- ---------------------------------------
  Project Baseline & Development                 Complete
  Foundation                      

  Identity & Account Foundation      Implemented; under stabilization

  Organization & Membership        Implemented; boundary review ongoing
  Foundation                      

  Role-Based Access Control          Implemented; authorization review
                                                  ongoing

  Application Registry             Implemented; security review planned

  Session Contract & Frontend      Implemented; behavioral verification
  Alignment                                       pending

  Audit Event Semantics &                     Analysis queued
  Coverage                        

  IAM Core Stabilization                        In Progress

  OAuth 2.0 / OpenID Connect                      Planned

  Enterprise Federation &                         Planned
  Provisioning                    

  SaaS & Self-Hosted                              Planned
  Productization                  
  -----------------------------------------------------------------------
:::

Project Atlas is in active development and has **not yet reached a
stable production release**.

### Current Development Checkpoint

The project has completed its initial baseline phase and is now working
through **Phase 01 --- IAM Core Stabilization**.

The current checkpoint includes:

-   **Phase 00 --- Project Baseline:** formally closed.
-   **Task 1.1A --- Session Architecture & Contract Analysis:** analysis
    completed and reviewed.
-   **Task 1.1B --- Session Contract & Frontend Alignment:**
    implementation reported complete.
-   **Session contract:** frontend session identifiers now follow the
    backend UUID contract; unsupported session metadata fields have been
    removed from the frontend contract and UI.
-   **Authentication errors:** machine-readable authentication error
    codes have been introduced to distinguish access-token expiration,
    revoked sessions, and invalid tokens.
-   **Frontend HTTP client:** a shared client with single-flight refresh
    coordination and bounded request retry has been implemented.
-   **Refresh architecture decision:** the frontend refresh path is
    approved to use the Browser Cookie Flow with an HTTP-only refresh
    cookie.
-   **Reported verification:** the backend test suite completed with 148
    passed and 1 warning; the frontend TypeScript check and production
    build were reported successful.
-   **Remaining verification:** end-to-end behavior of browser
    login/refresh, concurrent refresh handling, retry limits, cookie
    security controls, and failure paths still requires focused evidence
    before the session work can be considered fully verified.
-   **Next selected analysis task:** Task 1.2A --- Audit Semantics &
    Event Catalog Design.

Reported test and build results describe the execution reported for this
checkpoint; they should not be interpreted as an independent security
certification or proof that every runtime scenario has been verified.

------------------------------------------------------------------------

## 03 · Core Capabilities

Atlas is organized around interconnected identity and access management
domains. The capabilities below describe the current foundation and
intended product direction; their inclusion does not imply that every
workflow is production-ready.

### 01. Identity Management

A centralized foundation for managing digital identities and accounts.

-   User registration and account management
-   Account state validation
-   Current-user identity workflows
-   Identity-related access boundaries
-   Organizational membership integration

### 02. Multi-Tenant Organization Management

A tenant-aware organizational model intended to support multiple
independent organizations within a shared platform.

-   Organization management
-   Tenant-scoped memberships
-   Organizational context
-   Tenant-aware access validation
-   Separation of organizational data
-   Explicit distinction between Atlas platform tenants/customers and
    organizations or memberships inside a customer environment

### 03. Role-Based Access Control

A structured authorization model based on explicitly assigned roles and
permissions.

-   Role management
-   Permission definitions
-   Role-permission assignments
-   Tenant-scoped authorization foundations
-   Least-privilege access principles
-   Ongoing review of global/platform versus tenant-scoped authorization
    semantics

### 04. Application Registry

A centralized registry for managing applications within the Atlas
ecosystem.

-   Application registration
-   Application metadata management
-   Tenant-aware application ownership
-   Client credential foundations
-   Application-level permission integration
-   Planned review of credential lifecycle, rotation, scopes, and client
    authentication

### 05. Authentication & Session Infrastructure

An authentication foundation designed to manage account verification,
token lifecycle operations, and session state.

-   Credential-based authentication
-   JWT access tokens
-   Refresh-token lifecycle and rotation foundations
-   Refresh-token hashing and token-family tracking
-   Refresh-token reuse-detection foundations
-   Session listing and revocation workflows
-   Stateful access-token validation through the associated session
-   Browser-oriented authentication using HTTP-only cookies
-   Shared frontend request handling and controlled refresh retry

Authentication and session behavior is still undergoing focused review
and hardening. The exact guarantees of rotation, reuse detection,
revocation, and browser security must be established through
implementation review and targeted tests.

### 06. Administrative Interface

A web-based interface for managing core platform capabilities.

-   Organization administration
-   Member management
-   Role and permission management
-   Application registry interface
-   Session visibility and management
-   Centralized management workflows

### 07. Audit & Security Observability --- In Development

An audit foundation intended to make security-relevant activity
traceable and reviewable.

-   Audit event catalog and naming conventions
-   Coverage of security-sensitive operations
-   Payload safety and sensitive-data exclusion
-   Transactional behavior and consistency
-   Review of failure and success semantics

The audit event catalog and coverage are the next selected analysis
area; this capability should not be considered complete.

------------------------------------------------------------------------

## 04 · Architecture

Project Atlas follows a **Modular Monolith** architecture.

The platform is designed as a unified application with clearly separated
business domains, controlled dependencies, and explicit architectural
responsibilities.

This approach prioritizes maintainability, transactional consistency,
and domain separation without introducing premature distributed-system
complexity.

### High-Level Architecture

``` mermaid
flowchart TB
    subgraph Consumers["APPLICATION ECOSYSTEM"]
        Client["Client Applications"]
        Admin["Administrative Users"]
        OrgUsers["Organization Members"]
    end

    subgraph Presentation["PRESENTATION LAYER"]
        API["FastAPI Backend"]
        Web["React Dashboard"]
    end

    subgraph Domains["ATLAS CORE DOMAINS"]
        Identity["Identity Management"]
        Auth["Authentication & Sessions"]
        Org["Organization Management"]
        RBAC["RBAC & Authorization"]
        Registry["Application Registry"]
        Audit["Audit & Security Events"]
    end

    subgraph Infrastructure["INFRASTRUCTURE LAYER"]
        Security["Security & Token Utilities"]
        Persistence["Data Access Layer"]
        DB[("PostgreSQL")]
    end

    Client --> API
    Admin --> Web
    OrgUsers --> Web
    Web --> API

    API --> Identity
    API --> Auth
    API --> Org
    API --> RBAC
    API --> Registry
    API --> Audit

    Identity --> Persistence
    Org --> Persistence
    RBAC --> Persistence
    Registry --> Persistence
    Audit --> Persistence

    Auth --> Security
    Auth --> Persistence

    Persistence --> DB
```

### Architectural Principles

  -----------------------------------------------------------------------
  Principle                           Engineering Direction
  ----------------------------------- -----------------------------------
  Domain Separation                   Independent business
                                      responsibilities

  Tenant Isolation                    Explicit organizational and
                                      customer access boundaries

  Centralized Authorization           Consistent permission evaluation

  Transactional Consistency           Controlled database operations and
                                      audit semantics

  Maintainability                     Clear and sustainable internal
                                      structure

  Extensibility                       Support for future protocols and
                                      integrations

  Simplicity                          Avoid unnecessary architectural
                                      complexity

  Verifiability                       Important security behavior must be
                                      supported by tests and evidence
  -----------------------------------------------------------------------

### Important Domain Boundary

Atlas distinguishes between two different concepts:

-   **Platform Tenant / Customer:** an entity that consumes or is
    managed by the Atlas platform.
-   **Organization / Membership:** an organizational identity and
    membership context represented within the customer-facing IAM
    domain.

These concepts must not be treated as interchangeable. Their
relationship, ownership, and authorization boundaries are subject to
explicit architecture decisions and security review.

### Why Modular Monolith?

A modular monolith provides a practical balance between architectural
organization and operational simplicity.

It allows Atlas to maintain strong internal boundaries while retaining
the benefits of a unified deployment and transaction model. The
architecture also leaves room for future service extraction if
operational or scaling requirements justify it.

------------------------------------------------------------------------

## 05 · Technology Stack

Project Atlas uses a Python-based backend and a React-based frontend.

```{=html}
<table>
```
```{=html}
<thead>
```
```{=html}
<tr>
```
```{=html}
<th align="left">
```
Layer
```{=html}
</th>
```
```{=html}
<th align="left">
```
Technology
```{=html}
</th>
```
```{=html}
<th align="left">
```
Purpose
```{=html}
</th>
```
```{=html}
</tr>
```
```{=html}
</thead>
```
```{=html}
<tbody>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Backend
```{=html}
</td>
```
```{=html}
<td>
```
Python
```{=html}
</td>
```
```{=html}
<td>
```
Application development
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Backend Framework
```{=html}
</td>
```
```{=html}
<td>
```
FastAPI
```{=html}
</td>
```
```{=html}
<td>
```
REST API and application services
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Frontend
```{=html}
</td>
```
```{=html}
<td>
```
React
```{=html}
</td>
```
```{=html}
<td>
```
Administrative interface
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Frontend Language
```{=html}
</td>
```
```{=html}
<td>
```
TypeScript
```{=html}
</td>
```
```{=html}
<td>
```
Type-safe frontend development
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Frontend Tooling
```{=html}
</td>
```
```{=html}
<td>
```
Vite
```{=html}
</td>
```
```{=html}
<td>
```
Development and build tooling
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
UI Styling
```{=html}
</td>
```
```{=html}
<td>
```
Tailwind CSS
```{=html}
</td>
```
```{=html}
<td>
```
Interface styling
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Database
```{=html}
</td>
```
```{=html}
<td>
```
PostgreSQL
```{=html}
</td>
```
```{=html}
<td>
```
Relational data persistence
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
ORM
```{=html}
</td>
```
```{=html}
<td>
```
SQLAlchemy 2
```{=html}
</td>
```
```{=html}
<td>
```
Database interaction
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Migrations
```{=html}
</td>
```
```{=html}
<td>
```
Alembic
```{=html}
</td>
```
```{=html}
<td>
```
Database schema management
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Validation
```{=html}
</td>
```
```{=html}
<td>
```
Pydantic v2
```{=html}
</td>
```
```{=html}
<td>
```
Data validation and schemas
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Authentication
```{=html}
</td>
```
```{=html}
<td>
```
JWT / Argon2
```{=html}
</td>
```
```{=html}
<td>
```
Token-based authentication and password hashing
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td>
```
Testing
```{=html}
</td>
```
```{=html}
<td>
```
Pytest
```{=html}
</td>
```
```{=html}
<td>
```
Backend testing
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</tbody>
```
```{=html}
</table>
```
The technology selection emphasizes explicit data contracts,
maintainable application structure, reliable persistence, and long-term
extensibility.

------------------------------------------------------------------------

## 06 · Security Architecture

Security is a foundational design consideration throughout Project
Atlas.

The platform is being developed with particular attention to
authentication integrity, authorization enforcement, session lifecycle
management, tenant boundaries, and safe handling of security-related
data.

### Authentication Security

The current implementation includes authentication and token-lifecycle
foundations such as:

-   Password hashing using Argon2
-   JWT-based access tokens
-   Refresh-token lifecycle and rotation mechanisms
-   Hashed refresh-token persistence
-   Token-family tracking
-   Refresh-token reuse-detection mechanisms
-   Session-aware access-token validation
-   Session revocation workflows
-   Machine-readable authentication error responses

The exact behavior and security guarantees of these mechanisms remain
subject to focused review and verification.

### Browser Security

The approved frontend refresh architecture uses the Browser Cookie Flow
with an HTTP-only refresh cookie.

The intended client behavior includes:

-   Keeping the refresh secret inaccessible to ordinary client-side
    JavaScript
-   Using the browser refresh endpoint for refresh operations
-   Coordinating simultaneous refresh attempts through a shared promise
-   Retrying an original request no more than once after a refreshable
    access-token expiration
-   Avoiding refresh attempts for revoked sessions or invalid tokens
-   Handling refresh failure as an authentication-expiration event

Cookie configuration, Origin/CSRF protections, login-to-refresh
consistency, and end-to-end browser behavior must be verified as part of
the security review. HTTP-only cookies reduce direct JavaScript access
to the refresh secret, but do not by themselves eliminate CSRF or other
browser threats.

### Authorization Security

The authorization model follows the principle of least privilege.

-   Explicit role and permission assignments
-   Tenant-scoped access validation foundations
-   Centralized permission evaluation
-   Organizational access boundaries
-   Separation of authentication and authorization responsibilities
-   Ongoing resolution of global/platform versus tenant-scoped
    authorization semantics

### Tenant Isolation

Multi-tenancy is treated as an architectural boundary rather than a
simple organizational attribute.

Access-control and data-access workflows must respect tenant ownership
and organizational context. Object-level authorization and negative
isolation tests are part of the planned stabilization work.

### Audit & Sensitive Data

Audit records must support accountability without becoming a secondary
source of secrets or sensitive credentials.

The audit design work will define:

-   Which events must be recorded
-   Which fields are permitted in event payloads
-   Which credentials and sensitive values must never be recorded
-   How audit persistence relates to the transaction being audited
-   How successful and failed operations are represented

```{=html}
<blockquote>
```
Security mechanisms are part of the current implementation, but the
platform is still undergoing security hardening. No independent security
certification, formal compliance attestation, or penetration-testing
claim is made.
```{=html}
</blockquote>
```

------------------------------------------------------------------------

## 07 · Development Roadmap

Project Atlas is being developed incrementally. Each phase strengthens
the identity foundation before introducing more advanced enterprise
capabilities.

### Master Development Phases

``` mermaid
flowchart TD
    P00["PHASE 00<br/>Project Baseline"]
    P01["PHASE 01<br/>IAM Core Stabilization"]
    P02["PHASE 02<br/>Identity Protocols"]
    P03["PHASE 03<br/>B2B Organization Identity"]
    P04["PHASE 04<br/>Advanced Authentication & Security"]
    P05["PHASE 05<br/>Enterprise SSO & Federation"]
    P06["PHASE 06<br/>Developer Experience & Integration"]
    P07["PHASE 07<br/>SaaS Platform"]
    P08["PHASE 08<br/>Self-Hosted Enterprise"]
    P09["PHASE 09<br/>Advanced Enterprise IAM"]
    P10["PHASE 10<br/>Commercial Maturity & Scale"]

    P00 --> P01 --> P02 --> P03 --> P04 --> P05
    P05 --> P06 --> P07 --> P08 --> P09 --> P10

    style P00 fill:#115e59,color:#fff,stroke:#0d9488
    style P01 fill:#115e59,color:#fff,stroke:#0d9488
    style P02 fill:#334155,color:#fff,stroke:#64748b
    style P03 fill:#334155,color:#fff,stroke:#64748b
    style P04 fill:#334155,color:#fff,stroke:#64748b
    style P05 fill:#334155,color:#fff,stroke:#64748b
    style P06 fill:#334155,color:#fff,stroke:#64748b
    style P07 fill:#334155,color:#fff,stroke:#64748b
    style P08 fill:#334155,color:#fff,stroke:#64748b
    style P09 fill:#334155,color:#fff,stroke:#64748b
    style P10 fill:#334155,color:#fff,stroke:#64748b
```

### Phase Status

   Phase  Milestone                               Status
  ------- ------------------------------------ -------------
    00    Project Baseline                       Complete
    01    IAM Core Stabilization                In Progress
    02    Identity Protocols                      Planned
    03    B2B Organization Identity               Planned
    04    Advanced Authentication & Security      Planned
    05    Enterprise SSO & Federation             Planned
    06    Developer Experience & Integration      Planned
    07    SaaS Platform                           Planned
    08    Self-Hosted Enterprise                  Planned
    09    Advanced Enterprise IAM                 Planned
    10    Commercial Maturity & Scale             Planned

### Current Phase --- Phase 01: IAM Core Stabilization

Phase 01 focuses on validating and strengthening the existing IAM
foundation before broader protocol and product expansion.

Current workstreams include:

1.  **Session Management & Frontend Alignment**
    -   Session contract and UUID alignment
    -   Frontend session-management behavior
    -   Structured authentication errors
    -   Shared HTTP client and browser refresh behavior
    -   Refresh rotation, reuse detection, revocation, and browser-flow
        verification
2.  **Audit Semantics & Event Catalog**
    -   Define the audit event catalog
    -   Review event coverage
    -   Establish payload-safety rules
    -   Define transaction and failure semantics
3.  **Tenant & Organization Boundaries**
    -   Clarify platform tenant versus organization boundaries
    -   Define global/platform and tenant-scoped authorization
    -   Review object-level authorization
    -   Verify tenant isolation with negative tests
4.  **Application Registry Security**
    -   Review application credentials
    -   Review credential rotation and storage
    -   Review scopes and client authentication
5.  **Regression & Security Verification**
    -   Strengthen unit, integration, API, and security tests
    -   Verify cross-domain behavior
    -   Record evidence and unresolved risks
    -   Complete a phase-level review

### Next Selected Work Item

**Task 1.2A --- Audit Semantics & Event Catalog Design**

This is the next selected analysis task. It is intended to define the
audit event model, event coverage, payload safety, and transaction
behavior before implementation work is proposed.

The analysis task does not itself authorize code changes, migrations,
command execution, or test execution. Implementation follows only after
findings are reviewed and the relevant scope is approved.

### Roadmap Governance

Roadmap status reflects evidence and explicit decisions:

-   **Complete:** the phase or task has been formally closed.
-   **In Progress:** active work is underway.
-   **Planned:** approved or identified future work that has not
    started.
-   **Pending Verification:** implementation is reported, but required
    behavioral evidence is incomplete.

Roadmap entries describe development direction and do not imply that
planned capabilities are currently available.

------------------------------------------------------------------------

## 08 · Product Vision

The long-term objective of Project Atlas is to establish a flexible
identity infrastructure capable of supporting different enterprise
deployment models.

### SaaS Deployment

A centrally managed identity platform designed to serve multiple
organizations.

Potential capabilities:

-   Managed organizational environments
-   Centralized identity infrastructure
-   Tenant lifecycle management
-   Application integrations
-   Managed platform operations
-   Subscription and customer lifecycle capabilities

### Self-Hosted Deployment

An independently deployable identity infrastructure for organizations
requiring greater control over their systems and operational
environments.

Potential capabilities:

-   Private infrastructure deployment
-   Organization-controlled data boundaries
-   Private-cloud compatibility
-   Restricted-network deployment
-   Enterprise-controlled operations
-   Deployment and upgrade management

Both deployment models are part of the long-term product direction.
Neither should be interpreted as a completed commercial offering at the
current development stage.

------------------------------------------------------------------------

## 09 · Engineering Philosophy

Project Atlas is guided by engineering principles that influence
architectural and implementation decisions.

  -----------------------------------------------------------------------
  Principle                           Direction
  ----------------------------------- -----------------------------------
  Security First                      Security boundaries belong in the
                                      architecture.

  Least Privilege                     Access should be explicitly
                                      governed.

  Separation of Concerns              Business domains maintain clear
                                      responsibilities.

  Tenant Isolation                    Organizational and customer
                                      boundaries must be preserved.

  Maintainability                     Prefer sustainable and
                                      understandable implementations.

  Verifiability                       Security claims require relevant
                                      implementation and test evidence.

  Scalability                         Build a foundation that supports
                                      future growth.

  Simplicity                          Avoid unnecessary complexity.

  Extensibility                       Prepare for future protocols and
                                      integrations.

  Explicit Decisions                  Architectural changes must be
                                      reviewed and approved.
  -----------------------------------------------------------------------

Project execution follows an evidence-based workflow: inspect the
existing implementation, analyze its behavior and dependencies, propose
a bounded change, obtain approval, implement, verify, and record the
resulting checkpoint.

------------------------------------------------------------------------

## 10 · Repository Structure & Project Visibility

Project Atlas separates its private implementation repository from its
public-facing project overview.

::: {align="center"}
``` mermaid
flowchart TB
    A["PROJECT ATLAS"]

    A --> B["Private Repository"]
    A --> C["Public Overview Repository"]

    B --> D["Application Source Code"]
    B --> E["Internal Project Memory & Architecture Decisions"]
    B --> F["Tests & Development Infrastructure"]
    B --> G["Internal Development Roadmap"]

    C --> H["Product Overview"]
    C --> I["Architecture & Technology"]
    C --> J["Public Development Progress"]

    style A fill:#1e293b,color:#fff,stroke:#64748b
    style B fill:#7f1d1d,color:#fff,stroke:#ef4444
    style C fill:#164e63,color:#fff,stroke:#06b6d4
```
:::

The public repository is intended to present the product, its
architectural direction, technology stack, and selected development
progress.

The primary application source code and internal development materials
are maintained separately in a private repository.

The private project memory currently uses the following core documents:

``` text
project-memory/
├── PROJECT_MEMORY.md
├── MASTER_ROADMAP.md
├── CURRENT_STATE.md
└── ARCHITECTURE_DECISIONS.md
```

These internal documents support project continuity and decision
tracking. The public README is a high-level overview and is not a
replacement for the detailed internal roadmap or current-state record.

This public repository does not contain or grant access to the private
application codebase.

------------------------------------------------------------------------

## 11 · Intellectual Property

::: {align="center"}
`<img src="https://img.shields.io/badge/INTELLECTUAL_PROPERTY-PROPRIETARY-B91C1C?style=for-the-badge" alt="Proprietary Intellectual Property"/>`{=html}

### Copyright © 2026 Mehrad. All Rights Reserved.
:::

Project Atlas is an independently developed proprietary software
project.

The product concept, architectural designs, internal implementation,
application logic, database structures, and associated proprietary
technical materials are the intellectual property of the project author.

Unless explicitly authorized in writing, no permission is granted to
reproduce, redistribute, commercially exploit, or create derivative
implementations from proprietary project materials.

This public repository is provided for project presentation,
professional visibility, and architectural overview.

**Public visibility does not imply open-source licensing.**

------------------------------------------------------------------------

## 12 · Contact & Project Ownership

::: {align="center"}
### PROJECT ATLAS

**Architect & Lead Developer**

Mehrad

[![GitHub](https://img.shields.io/badge/GitHub-MehradPR0G-181717?style=for-the-badge&logo=github)](https://github.com/MehradPR0G)

**Security & Vulnerability Reports**

<projectatlas.security@gmail.com>
:::

### Areas of Focus

-   Identity & Access Management
-   Backend Systems Architecture
-   Authentication & Authorization
-   Multi-Tenant Software Systems
-   Application Security
-   Enterprise Software Engineering

For technical discussions, architectural inquiries, or potential
collaboration, please use the contact channels above.

------------------------------------------------------------------------

::: {align="center"}
# PROJECT ATLAS

### Identity. Access. Trust.

**Building the foundation for secure digital identity.**

`<br/>`{=html}

`<sub>`{=html}Independently designed and engineered with a focus on
security, architectural integrity, and long-term
sustainability.`</sub>`{=html}

`<br/>`{=html}`<br/>`{=html}

**© 2026 Mehrad Khodnia · Project Atlas · All Rights Reserved**
:::
