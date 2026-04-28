## Purpose
To provide a structured order workflow platform that:
- standardizes order intake
- reduces manual errors
- enables consistent order handling
- connects input, communication, and transaction into a single flow

---

## Vision
To become a modular order workflow infrastructure where:
- businesses can operate without unnecessary system complexity
- capabilities can be adopted progressively
- systems remain composable and reusable

---

## Scope

### Included
- structured order capture via configurable form engine
- deterministic message generation (WhatsApp-first, extensible)
- optional, composable payment integration
- order lifecycle tracking (state-aware, extensible)
- event-based analytics for operational visibility

### Excluded
- inventory and stock management systems
- logistics and fulfillment orchestration
- advanced pricing engines (tax, discount matrix)
- full CRM systems
- marketplace or multi-vendor ecosystems

---

## Important Clarification

This platform is NOT:
- a simple form tool
- a full e-commerce system

This platform IS:
- a focused order workflow platform
- with deep, composable systems

Complexity is achieved through:
- system interaction
- responsibility boundaries
- progressive capability expansion

---

## Architecture Principle
Architecture follows responsibility, not technology.

---

## Medium Systems

### Core (Reusable)
- Messaging System
- Form Engine System
- Payment System
- Analytics System
- Affiliate / Tracking System

### Context (Product-bound)
- Order Management System
- Order Workflow Logic System
- Product Configuration Logic System

---

## System Status

Large is product-capable
but not tied to any specific product instance

### Core Medium Systems

| System                     | Status       | Notes |
|--------------------------|-------------|------|
| Messaging System         | In Progress | Initial tools (PCB1-Q01) under development |
| Form Engine System        | Not Started | — |
| Payment System            | Not Started | — |
| Analytics System          | Not Started | — |
| Affiliate / Tracking System     | Not Started | — |

---

### Context Medium Systems

| System                     | Status       | Notes |
|--------------------------|-------------|------|
| Order Management System  | Not Started | Will be introduced in Stage 2 |
| Order Workflow Logic System    | In Progress | Defined implicitly in early flow |
| Product Configuration Logic System   | Not Started | — |

---

## Operator Action-Oriented System

This platform is not only responsible for capturing orders, but for guiding operators on what to do next.

It transforms:

- raw order data  
→ into  
- actionable next steps  

This ensures operators can:
- act faster  
- recover revenue  
- reduce manual decision-making

---

## Baseline stack to lock for now

| Area                                   | Baseline                     |
| -------------------------------------- | ---------------------------- |
| Product UI / admin UI                  | Next.js + TypeScript         |
| Backend / orchestration / Medium APIs  | NestJS + TypeScript          |
| Primary database                       | PostgreSQL                   |
| Cache / queue / transient coordination | Redis                        |
| File / export storage                  | S3-compatible object storage |
| API contract                           | OpenAPI                      |
| Packaging / deployment                 | Docker                       |

---

## Quick summary view for `/10-large/order-form-saas-platform`

### Large node summary

| Node                     | Layer | What it does                                                                                                             | Why needed                                                                                 | Baseline stack                                          |
| ------------------------ | ----- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| Order-Form SaaS Platform | Large | User-facing platform that orchestrates order capture, order handling, messaging, payment, analytics, and affiliate flows | Gives one coherent product surface; should coordinate systems, not own deep business logic | Next.js, NestJS, PostgreSQL, Redis, S3, OpenAPI, Docker |

### Medium systems under it

| Node                        | Layer  | What it does                                                                     | Why needed                                                       | Baseline stack                                                   |
| --------------------------- | ------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| Form Engine System          | Medium | Owns form schema, validation, and submission handling                  | Prevents form logic duplication and ensures structured input | NestJS + TypeScript, PostgreSQL                 |
| Messaging System            | Medium | Owns message generation, templates, formatting, and channel adaptation | Prevents messaging/channel logic leaking into product        | NestJS + TypeScript, PostgreSQL, Redis          |
| Payment System              | Medium | Owns payment links, status, callbacks, reconciliation                  | Keeps transaction flow reliable and isolated                 | NestJS + TypeScript, PostgreSQL, Redis, OpenAPI |
| Analytics System            | Medium | Owns event tracking, metrics, reporting                                | Ensures measurable system behavior                           | NestJS + TypeScript, PostgreSQL, Redis          |
| Affiliate / Tracking System | Medium | Owns attribution, referral tracking, commission                        | Prevents ad-hoc growth logic in product                      | NestJS + TypeScript, PostgreSQL, Redis          |
| Order Management System     | Medium | Owns order lifecycle, storage, state transitions                       | Makes orders durable and manageable                          | NestJS + TypeScript, PostgreSQL, Redis          |
| Order Workflow Logic System        | Medium | Owns orchestration rules across systems                                | Keeps workflow out of UI and lower layers                    | NestJS + TypeScript                             |
| Product Configuration Logic System | Medium | Owns product options and simple pricing rules                          | Enables structured, sellable product definitions             | NestJS + TypeScript, PostgreSQL                 |

---

## Quick summary view for `/20-large/form-engine-system/`

### 1. Form Engine System

| Node                             | Layer | What it does                                                                                  | Why needed                                                                                    | Stack                                        |
| -------------------------------- | ----- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Form Schema Module               | Small | Defines canonical form structure including fields, types, grouping, and schema metadata       | Establishes a clear, reusable form contract independent of UI or submission flow              | TypeScript package/module inside NestJS repo |
| Form Versioning Module           | Small | Manages schema versions, activation, and resolution of the correct schema at runtime          | Prevents schema drift, supports auditability, and ensures submissions map to correct versions | TypeScript                                   |
| Validation Module                | Small | Evaluates field-level and cross-field validation rules and produces structured error results  | Keeps validation logic reusable, testable, and decoupled from submission handling             | TypeScript                                   |
| Submission Module                | Small | Accepts raw input, normalizes payload, maps to schema, coordinates validation, returns result | Separates input handling from schema and downstream business logic                            | TypeScript                                   |
| Form Presentation Support Module | Small | Provides labels, placeholders, layout hints, and display metadata without owning UI           | Enables consistent rendering across applications without embedding UI logic                   | TypeScript                                   |

## Quick summary view for `/20-large/messaging-system/`

### 2. Messaging System

| Node                      | Layer | What it does                                                               | Why needed                                                                             | Stack      |
| ------------------------- | ----- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------- |
| Message Intent Resolver   | Small | Determines message type and required rules based on input                  | Ensures correct message flow and prevents logic duplication across composers/templates | TypeScript |
| Message Template Registry | Small | Stores, selects, and provides appropriate templates                        | Centralizes template management and enables reuse with consistent fallback behavior    | TypeScript |
| Message Composer          | Small | Converts structured input into canonical message content (blocks/sections) | Keeps message semantics reusable and independent from formatting or channel concerns   | TypeScript |
| Formatting Engine         | Small | Renders canonical content into readable text using templates and rules     | Separates presentation logic from composition, enabling consistent and flexible output | TypeScript |
| Channel Adapter           | Small | Transforms formatted message into channel-specific output (e.g. WhatsApp)  | Prevents channel-specific logic from leaking into core messaging or upstream systems   | TypeScript |
| Output Validator          | Small | Validates final output against channel and system constraints              | Ensures reliability, correctness, and safe handoff before delivery                     | TypeScript |

## Quick summary view for `/20-large/payment-system/`

### 3. Payment System

| Node                        | Layer | What it does                                                                          | Why needed                                                                          | Stack                           |
| --------------------------- | ----- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------- |
| Payment Link Module         | Small | Creates payment initiation requests and normalized payment link results               | Clean outbound payment creation boundary                                            | TypeScript inside NestJS repo   |
| Payment Status Module       | Small | Handles callback intake, status mapping, state resolution, and status updates         | Keeps payment lifecycle state separate and reliable                                 | TypeScript + PostgreSQL + Redis |
| Payment Verification Module | Small | Verifies callback authenticity, integrity, and payment event validity                 | Prevents trust and verification logic from being mixed into generic status handling | TypeScript                      |
| Reconciliation Module       | Small | Matches internal payment data against gateway/provider records and reports mismatches | Needed for trust, audit, and operational recovery                                   | TypeScript                      |

## Quick summary view for `/20-large/analytics-system/`

### 4. Analytics System

| Node                          | Layer | What it does                                                             | Why needed                                                      | Stack                   |
| ----------------------------- | ----- | ------------------------------------------------------------------------ | --------------------------------------------------------------- | ----------------------- |
| Event Tracking Module         | Small | Validates, normalizes, and records analytics events                      | Creates consistent event ingestion boundary                     | TypeScript              |
| Metrics Module                | Small | Computes and serves derived business and operational metrics             | Centralizes metric ownership                                    | TypeScript + PostgreSQL |
| Reporting Module              | Small | Produces report datasets, summaries, and export-ready outputs            | Separates reporting from raw event storage                      | TypeScript              |
| Operational Visibility Module | Small | Produces KPI summaries, trend snapshots, and chart-ready analytics views | Supports dashboard and visibility use cases without UI coupling | TypeScript              |

## Quick summary view for `/20-large/affiliate-tracking-system/`

### 5. Affiliate / Tracking System

| Node                          | Layer | What it does                                                                                  | Why needed                                                   | Stack                                   |
| ----------------------------- | ----- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------- |
| Attribution Intake Module     | Small | Accepts and normalizes inbound referral/source attribution context                            | Creates a clean attribution entry boundary                   | TypeScript inside NestJS repo           |
| Attribution Resolution Module | Small | Resolves valid attribution outcome using precedence, validity, and deduplication rules        | Prevents attribution logic leaking into other systems        | TypeScript                              |
| Tracking Link Module          | Small | Creates trackable links/tokens and handles click registration flow                            | Keeps tracking-link lifecycle owned in one place             | TypeScript + Redis if high click volume |
| Commission Rule Module        | Small | Determines commission eligibility and calculates commission outcomes                          | Keeps affiliate economics isolated and reusable              | TypeScript                              |
| Conversion Binding Module     | Small | Binds attribution and commission results to conversion/order records with idempotent behavior | Connects tracking to actual business outcomes reliably       | TypeScript + PostgreSQL                 |
| Affiliate Reporting Module    | Small | Produces referral, commission, and payout-oriented reporting outputs                          | Keeps read/report concerns separate from core workflow logic | TypeScript                              |

## Quick summary view for `/20-large/order-management-system/`

### 6. Order Management System

| Node                 | Layer | What it does                                                           | Why needed                                                        | Stack                         |
| -------------------- | ----- | ---------------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------- |
| Order Intake Module  | Small | Accepts validated order data and builds canonical order creation input | Clean handoff from upstream systems into order lifecycle          | TypeScript inside NestJS repo |
| Order State Module   | Small | Owns status transitions and timeline/history rules                     | Prevents lifecycle chaos and keeps workflow integrity centralized | TypeScript                    |
| Order Storage Module | Small | Owns persistence and record mapping                                    | Keeps durable order model and DB boundary clean                   | TypeScript + PostgreSQL       |
| Order Query Module   | Small | Owns filter, pagination, and retrieval-oriented read operations        | Keeps search/list logic separate from persistence and mutation    | TypeScript                    |
| Order Summary Module | Small | Produces computed totals and summary outputs                           | Avoids recomputing derived order logic everywhere                 | TypeScript                    |

## Quick summary view for `/20-large/product-configuration-logic-system/`

### 7. Product Configuration Logic System

| Node                          | Layer | What it does                                                                                                                                                | Why needed                                                                                           | Stack                                      |
| ----------------------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Product Definition Module     | Small | Owns product records, option groups, option values, base prices, and simple configuration metadata.                                                         | Keeps product structure separate from forms, orders, and pricing resolution flow.                    | TypeScript inside NestJS repo + PostgreSQL |
| Configuration Resolver Module | Small | Validates user selections against product rules, required options, allowed combinations, and simple constraints, then resolves a valid configuration state. | Prevents invalid product combinations from leaking into form submission and order creation.          | TypeScript                                 |
| Pricing Module                | Small | Calculates resolved price from base product, selected options, add-ons, and simple pricing adjustments defined by configuration rules.                      | Keeps simple pricing logic owned by this Medium instead of leaking into form or order workflows.     | TypeScript                                 |
| Product Output Adapter Module | Small | Produces normalized product/configuration outputs for downstream consumers such as form flow and order flow without exposing internal storage shape.        | Preserves Medium boundary and avoids coupling consumers to internal product configuration structure. | TypeScript                                 |

## Quick summary view for `/20-large/order-workflow-logic-system/`

### 8. Order Workflow Logic System

| Node                     | Layer | What it does                                                                                 | Why needed                                                   | Stack                                                  |
| ------------------------ | ----- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------ |
| Workflow Resolver Module        | Small | Selects the applicable workflow definition based on trigger, order context, and policy input | Supports multiple workflow paths without hardcoding flows    | TypeScript domain logic                                |
| Transition Engine Module        | Small | Evaluates rules, guards, timing, and conditions to determine next step and `next_action`     | Core decision engine of the Medium                           | TypeScript domain logic                                |
| Step Dispatcher Module          | Small | Dispatches resolved actions to external system contracts through explicit ports              | Keeps orchestration decoupled from execution systems         | TypeScript application layer                           |
| Workflow Runtime Tracker Module | Small | Tracks workflow run progress, transition status, waits, retries, and correlation data        | Preserves async continuity without taking over order state   | TypeScript + persistence adapter as needed             |
| Trigger Intake Adapter Module   | Small | Accepts and normalizes incoming workflow triggers from form, order, payment, messaging, etc. | Provides a clean event/input boundary for orchestration flow | TypeScript adapter layer; transport/framework agnostic |




## One-line stack baseline by layer

| Layer      | Preferred stack                                                                             |
| ---------- | ------------------------------------------------------------------------------------------- |
| Large      | Next.js + NestJS + PostgreSQL + Redis + S3 + Docker + OpenAPI                               |
| Medium     | NestJS + PostgreSQL + Redis + Docker + OpenAPI                                              |
| Small      | TypeScript package/module inside Medium repo unless it proves it needs its own repo/runtime |
| Very Small | TypeScript utility/tool; no special infra unless required                                   |


---
not yet verify

```
Order-Form SaaS Platform                           [LARGE]
│
├── Form Engine System                            [MEDIUM]✔
│   ├── Form Schema Module                        [SMALL]✔✔
│   │   ├── Schema Definition Loader Tool         [VERY SMALL]✔✔
│   │   ├── Field Definition Normalizer Tool      [VERY SMALL]✔✔
│   │   ├── Group Structure Builder Tool          [VERY SMALL]✔✔
│   │   ├── Schema Metadata Mapper Tool           [VERY SMALL]✔✔
│   │   ├── Field Order Resolver Tool             [VERY SMALL]✔✔
│   │   ├── Schema Version Identifier Tool        [VERY SMALL]✔✔
│   │   └── Schema Export Formatter Tool          [VERY SMALL]✔✔
│   │
│   ├── Form Versioning Module                    [SMALL]✔✔
│   │   ├── Version Registry Tool                 [VERY SMALL]✔✔
│   │   ├── Version Activation Tool               [VERY SMALL]✔✔
│   │   ├── Version Resolver Tool                 [VERY SMALL]✔✔
│   │   ├── Version History Tool                  [VERY SMALL]✔✔
│   │   └── Submission Binding Tool               [VERY SMALL]✔✔
│   │
│   ├── Validation Module                         [SMALL]✔✔
│   │   ├── Validation Input Reader Tool          [VERY SMALL]✔✔
│   │   ├── Rule Context Resolver Tool            [VERY SMALL]✔✔
│   │   ├── Field Rule Executor Tool              [VERY SMALL]✔✔
│   │   ├── Cross-Field Rule Executor Tool        [VERY SMALL]✔
│   │   ├── Validation Error Catalog Mapper Tool  [VERY SMALL]✔
│   │   ├── Validation Status Aggregator Tool     [VERY SMALL]✔
│   │   └── Validation Result Builder Tool        [VERY SMALL]✔
│   │
│   ├── Submission Module                         [SMALL]✔✔
│   │   ├── Submission Input Loader Tool          [VERY SMALL]✔
│   │   ├── Submission Payload Normalizer Tool    [VERY SMALL]✔
│   │   ├── Schema Field Mapper Tool              [VERY SMALL]✔
│   │   ├── Submission Metadata Assembler Tool    [VERY SMALL]✔ (hasil buat sini, perlu tambah satu lagi Submission Metadata Generator Tool), belum buat
│   │   ├── Validation Request Builder Tool       [VERY SMALL]✔
│   │   ├── Validation Result Integrator Tool     [VERY SMALL]✔
│   │   └── Submission Result Builder Tool        [VERY SMALL]✔
│   │
│   └── Form Presentation Support Module          [SMALL]✔✔
│       ├── Presentation Metadata Reader Tool     [VERY SMALL]✔
│       ├── Label Resolver Tool                   [VERY SMALL]✔
│       └── N/A                                   [VERY SMALL]b1-placeholder-resolver-tool
│
├── Messaging System                              [MEDIUM]✔
│   ├── Message Intent Resolver Module            [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Message Template Registry Module          [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Message Composer Module                   [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Formatting Engine Module                  [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Channel Adapter Module                    [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   └── Output Validator Module                   [SMALL]✔✔
│       ├── N/A                                   [VERY SMALL]
│       ├── N/A                                   [VERY SMALL]
│       └── N/A                                   [VERY SMALL]
│ 
├── Payment System                                [MEDIUM]✔
│   ├── Payment Link Module                       [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Payment Status Module                     [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Payment Verification Module               [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   └── Reconciliation Module                     [SMALL]✔✔
│       ├── N/A                                   [VERY SMALL]
│       ├── N/A                                   [VERY SMALL]
│       └── N/A                                   [VERY SMALL]
│
├── Analytics System                              [MEDIUM]✔
│   ├── Event Tracking Module                     [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Metrics Module                            [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Reporting Module                          [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   └── Operational Visibility Module             [SMALL]✔✔
│       ├── N/A                                   [VERY SMALL]
│       ├── N/A                                   [VERY SMALL]
│       └── N/A                                   [VERY SMALL]
│
├── Affiliate / Tracking System                   [MEDIUM]✔
│   ├── Attribution Intake Module                 [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Attribution Resolution Module             [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Tracking Link Module                      [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Commission Rule Module                    [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Conversion Binding Module                 [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   └── Affiliate Reporting Module                [SMALL]✔✔
│       ├── N/A                                   [VERY SMALL]
│       ├── N/A                                   [VERY SMALL]
│       └── N/A                                   [VERY SMALL]
│
├── Order Management System                       [MEDIUM]✔
│   ├── Order Intake Module                       [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Order State Module                        [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Order Storage Module                      [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Order Query Module                        [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   └── Order Summary Module                      [SMALL]✔✔
│       ├── N/A                                   [VERY SMALL]
│       ├── N/A                                   [VERY SMALL]
│       └── N/A                                   [VERY SMALL]
│
├── Product Configuration Logic System            [MEDIUM]✔
│   ├── Product Definition Module                 [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Configuration Resolver Module             [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   ├── Pricing Module                            [SMALL]✔✔
│   │   ├── N/A                                   [VERY SMALL]
│   │   ├── N/A                                   [VERY SMALL]
│   │   └── N/A                                   [VERY SMALL]
│   │
│   └── Product Output Adapter Module             [SMALL]✔✔
│       ├── N/A                                   [VERY SMALL]
│       ├── N/A                                   [VERY SMALL]
│       └── N/A                                   [VERY SMALL]
│
└── Order Workflow Logic System                   [MEDIUM]✔
    ├── Workflow Resolver Module                  [SMALL]✔✔
    │   ├── N/A                                   [VERY SMALL]
    │   ├── N/A                                   [VERY SMALL]
    │   └── N/A                                   [VERY SMALL]
    │
    ├── Transition Engine Module                  [SMALL]✔✔
    │   ├── N/A                                   [VERY SMALL]
    │   ├── N/A                                   [VERY SMALL]
    │   └── N/A                                   [VERY SMALL]
    │
    ├── Step Dispatcher Module                    [SMALL]✔✔
    │   ├── N/A                                   [VERY SMALL]
    │   ├── N/A                                   [VERY SMALL]
    │   └── N/A                                   [VERY SMALL]
    │
    ├── Workflow Runtime Tracker Module           [SMALL]✔✔
    │   ├── N/A                                   [VERY SMALL]
    │   ├── N/A                                   [VERY SMALL]
    │   └── N/A                                   [VERY SMALL]
    │
    └── Trigger Intake Adapter Module             [SMALL]✔✔
        ├── N/A                                   [VERY SMALL]
        ├── N/A                                   [VERY SMALL]
        └── N/A                                   [VERY SMALL]
```
