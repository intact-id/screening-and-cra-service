# Screening & Customer Risk Assessment (CRA) Service

A multi-tenant Spring Boot service that answers the two questions every regulated
financial company must ask about each customer:

1. **Is this person or business on a sanctions, debarment or PEP list?** This is *screening*.
2. **Given everything we know about them, how risky are they?** This is the *Customer Risk Assessment (CRA)*.

It screens customers against global watchlists through [OpenSanctions](https://www.opensanctions.org/),
then scores them `LOW`, `MEDIUM` or `HIGH` using a risk model that each client
defines as **configuration data, not code**. Every score stores a line-by-line
breakdown, so it can be explained to an auditor months later.

Built as the compliance backend for **Intact ID**, an identity verification and KYC platform.

---

## Overview

### The problem

Banks, fintechs, payment companies and lenders are legally required to follow
**KYC** (Know Your Customer) and **AML** (Anti-Money Laundering) rules. Regulators
expect a *risk-based approach*: you don't treat every customer the same, you work
out how risky each one is and apply more checks to the risky ones.

Here are the terms you need:

| Term | Meaning |
|---|---|
| **Sanctions list** | People and companies that governments (UN, US OFAC, EU, UK, etc.) have banned from doing business with. Serving one can mean heavy fines. |
| **Debarment list** | Entities barred from public contracts, e.g. by the World Bank, for fraud or corruption. |
| **PEP** | *Politically Exposed Person*: a senior official, or their family and close associates. Not illegal, but a higher bribery and corruption risk, so it needs enhanced checks. |
| **Adverse media** | Negative news linking someone to crime, fraud or corruption. |
| **Screening** | Matching a customer's name (and date of birth or jurisdiction) against those lists. Names are messy (transliteration, spelling variants, aliases), so matching is fuzzy and scored. |
| **CRA** | Customer Risk Assessment: combining *many* factors (where the customer lives, what product they use, their age, screening results…) into one risk level that decides how much scrutiny they get. |

In many systems, CRA logic is hardcoded as `if` statements. Compliance teams
can't change it without a deploy, two clients can't have different risk
appetites, and nobody can explain *why* a customer was rated HIGH last year.
This service is built to fix those three problems.

### What the service does

```mermaid
flowchart LR
    A[Client app] -->|POST /v1/assessments| B[Load tenant's ACTIVE risk model]
    B --> C[Screen customer<br/>OpenSanctions / yente / motiva]
    C --> D[Add sanctions, PEP and<br/>adverse-media results to the customer's data]
    D --> E[Score each attribute]
    E --> F[Roll up into categories]
    F --> G[Combine into overall score]
    G --> H[Apply override rules]
    H --> I[(Save assessment<br/>+ full breakdown)]
```

**1. Screening.** A person (name, father's name, date of birth) or a business (name, jurisdiction) is
checked against sanctions, sanctions-linked, debarment and PEP lists. The result
is a verdict:

- `NO_HIT`: nothing above the 0.8 match threshold.
- `POTENTIAL_MATCH`: similar names were found; a human analyst should review them.
- `CONFIRMED_MATCH`: an exact (1.0) match.

Three matching engines are supported and can be chosen per request: the hosted
OpenSanctions API, self-hosted **yente** (so customer data never leaves your
network), or self-hosted **motiva** (a fast, low-memory Rust matcher).

**2. Risk model.** Each tenant (client) defines how *they* want to score risk.
A model is a JSON document made of:

- **Categories** such as *Geography*, *Customer profile* or *Screening*. Each has a weight and its own LOW/MEDIUM/HIGH bands.
- **Attributes** inside each category, such as `country_of_residence`, `age`, `product_tier` or `pep`.
- **Rules** that turn an attribute's value into points from 0 to 100. Examples: "country in {KE, UG, TZ} → 20", "age between 25 and 60 → 10", "anything else → 60".
- **Thresholds** that turn a score into a level, e.g. 0–39.99 LOW, 40–69.99 MEDIUM, 70–100 HIGH.
- **Override rules**, hard policies such as "a confirmed sanctions match is always HIGH". They can only *raise* a level, never lower it.

Models are **versioned**: `DRAFT → ACTIVE → RETIRED`. A live model is never
edited. To change it, you create and activate a new version. The service refuses to
activate any model that lacks a sanctions override.

**3. Assessment.** An assessment is one run of the model against one customer
at one point in time. It is saved permanently and never edited. Every scored attribute is
stored as a *contribution line*: the value, the rule that matched, the points and the weight.
That gives an audit trail of exactly how the level was reached.

### Worked example

A bank's model for individuals, combined by weighted sum:

| Category (weight) | Attribute | Customer's value | Rule matched | Points |
|---|---|---|---|---|
| Geography (0.4) | `country_of_residence` | `KE` | in {KE, UG, TZ} | 20 |
| Customer profile (0.3) | `age` | `34` | range 25–60 | 10 |
| | `product_tier` | `PREMIUM` | equals PREMIUM | 60 |
| Screening (0.3) | `sanctions` | `NO_HIT` | equals NO_HIT | 0 |
| | `pep` | `true` | equals true | 80 |

1. **Category scores.** Geography = **20** (LOW). Customer profile = average(10, 60) = **35** (LOW).
   Screening = max(0, 80) = **80** (HIGH).
2. **Overall score.** 0.4 × 20 + 0.3 × 35 + 0.3 × 80 = 8 + 10.5 + 24 = **42.5**, which is **MEDIUM**.
3. **Override.** The bank's policy says `pep = true → HIGH`, so the final level is
   **HIGH**, and the assessment records that an override was applied.

The customer is flagged for enhanced due diligence. Anyone can later open
`GET /v1/assessments/{id}?include=breakdown` and see each of these numbers.

### Key engineering decisions

- **Configuration as data.** Weights, rules, thresholds and overrides are Postgres
  rows created through an API, never Java constants. Compliance changes need no deploy.
- **Immutable, versioned records.** Risk models and assessments are append-only,
  so historical scores remain reproducible and auditable.
- **Framework-free scoring engine.** `risk.engine` is pure Java records and static
  functions with no Spring or JPA, which makes it unit-testable and reusable (e.g. for simulating a
  new model version against past customers).
- **Pluggable screening engines.** A routing client sends each request to the hosted
  API or to self-hosted yente or motiva through OpenFeign.
- **A small rule language.** Override conditions are JSON with `all`/`any`
  composition and `eq`, `in`, `gt`, `gte`, `exists`… operators, parsed into a condition tree.
- **Validation before activation.** Threshold bands must be contiguous and cover
  0–100, scores must be in range, keys unique, and a sanctions override must be present.
- **Multi-tenant.** Every model and assessment belongs to a tenant, and only one model
  is active per tenant and customer type.
- **Schema by migration only.** 16 Flyway migrations; Hibernate runs in
  `validate` mode, so the schema can never drift silently.

### Status and roadmap

Working today: screening (3 engines), risk model create/validate/activate,
assessments with full breakdowns, assessment history and current level per customer.

Planned next:
- **Ongoing monitoring.** Periodic reassessment on a schedule based on risk level (HIGH every 6 months, MEDIUM 12, LOW 24–36), plus event-driven reassessment when a new screening hit appears.
- Authentication and authorization.
- Unit tests for the scoring engine.
- A dedicated adverse-media source.

The service is still early. See [Known gaps](#known-gaps) before deploying it.

---

## Contents

- [Overview](#overview)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Architecture](#architecture)
- [How scoring works](#how-scoring-works)
- [API reference](#api-reference)
- [Risk model config format](#risk-model-config-format)
- [Database](#database)
- [Deployment](#deployment)
- [Project docs](#project-docs)
- [Known gaps](#known-gaps)

---

## Tech stack

| Area | Choice |
|---|---|
| Language / runtime | Java 25 |
| Framework | Spring Boot 4.1 (Web MVC, Data JPA, Validation, Actuator) |
| HTTP client | Spring Cloud OpenFeign (OpenSanctions) |
| Database | PostgreSQL 17, schema managed by Flyway |
| API docs | springdoc-openapi (Swagger UI) |
| Build | Maven (wrapper included) |
| Packaging | Docker multi-stage image, published by GitHub Actions |

---

## Getting started

### Prerequisites

- JDK 25
- Docker (for the local Postgres container)
- An OpenSanctions API key

### Run locally

```bash
# 1. Start Postgres (localhost:5432, db/user/password = sactions_service)
docker compose -f compose.yaml up -d

# 2. Provide your OpenSanctions key
export OPENSANCTIONS_API_KEY=your-key-here

# 3. Run the app (Flyway migrates the schema on startup)
./mvnw spring-boot:run
```

The app starts on `http://localhost:8080` with no context path.

> `spring-boot-docker-compose` is on the classpath, so `./mvnw spring-boot:run`
> will also start `compose.yaml` automatically if Docker is running.

### Useful URLs

| URL | What |
|---|---|
| `http://localhost:8080/swagger-ui.html` | Interactive API docs |
| `http://localhost:8080/v3/api-docs` | Raw OpenAPI JSON |
| `http://localhost:8080/actuator/health` | Health check |

### Build & test

```bash
./mvnw clean package          # build the jar into target/
./mvnw test                   # run tests
docker build -t sactions-service .
```

---

## Configuration

All settings live in `src/main/resources/application.yaml` and can be overridden
with environment variables.

| Variable | Default | Purpose |
|---|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/sactions_service` | JDBC URL |
| `DB_USERNAME` | `sactions_service` | DB user |
| `DB_PASSWORD` | `sactions_service` | DB password |
| `OPENSANCTIONS_API_KEY` | *(none — required for the hosted engine)* | OpenSanctions API key |
| `OPENSANCTIONS_DEFAULT_ENGINE` | `OPENSANCTIONS` | Engine used when a request doesn't pick one |
| `YENTE_BASE_URL` | `http://localhost:8002` | Self-hosted yente |
| `YENTE_ALGORITHM` | `logic-v2` | yente matching algorithm |
| `MOTIVA_BASE_URL` | `http://localhost:8001` | Self-hosted motiva |
| `MOTIVA_ALGORITHM` | `logic-v1` | motiva matching algorithm (it has no `logic-v2`) |
| `SERVER_PORT` | `8080` | HTTP port |

OpenSanctions matching options (`application.yaml → open-sanctions`):

| Key | Value | Meaning |
|---|---|---|
| `algorithm` | `logic-v2` | Matching algorithm for the hosted API |
| `threshold` | `0.8` | Minimum score for a result to count as a match |
| `topics` | `sanction, sanction.linked, debarment, role.pep` | Lists searched |

### Screening engines

| Engine | What it is | Key |
|---|---|---|
| `OPENSANCTIONS` (default) | Hosted API at api.opensanctions.org — all datasets, incl. global PEPs | Yes |
| `YENTE` | Self-hosted yente on Elasticsearch — only the datasets in its manifest | No |
| `MOTIVA` | Self-hosted Rust matcher on the same index — fast, low memory, no search | No |

Screening endpoints take an optional `engine` query parameter. Assessments use the default engine.

---

## Architecture

```
com.codify.sactionsservice
├── screening/        OpenSanctions integration (complete, standalone)
│   ├── api/          MatchController → /api/v1/match/*, ScreeningLookupController → /api/v1/screening/*
│   ├── client/       Feign clients per engine (OpenSanctionsApi), ScreeningClient router, DTOs, enums
│   └── service/      Person/Business match services, ScreeningResultMapper
├── risk/             CRA engine
│   ├── api/          AssessmentController, RiskModelController
│   ├── config/       Config DTOs, validator, mappers
│   ├── domain/       JPA entities + enums
│   ├── engine/       Pure scoring pipeline (no Spring, no JPA)
│   ├── repository/   Spring Data repositories
│   └── service/      AssessmentService, RiskModelService, ScreeningAttributeMapper
├── tenant/           Tenant CRUD
└── common/           ApiResult envelope, exceptions, JSONB converters, config
```

Design rules the code follows:

- **Everything a tenant can tune is data, not code** — weights, rules,
  thresholds and overrides are database rows, never Java constants.
- **Nothing is mutated once active** — risk model versions and assessments are
  append-only. Changing a model means a new draft version.
- **`risk.engine` is framework-free** — plain records in, plain records out, so
  it's unit-testable without a Spring context.
- **`risk` depends on `screening`, never the reverse.**

---

## How scoring works

`POST /v1/assessments` runs this flow:

```
 request ──► load tenant's ACTIVE risk model (by customerType)
         ──► screen customer via OpenSanctions
         ──► enrich payload: sanctions = verdict, pep = bool, adverse_media = bool
         ──► ScoringPipeline
               1. AttributeScorer   value → first matching rule (by priority) → 0-100
               2. CategoryRollup    attributes → category score → category level
               3. OverallCombiner   categories → overall score → overall level
               4. Override rules    may RAISE the level (never lower it)
         ──► persist RiskAssessment + CategoryResults + ContributionLines
```

**Screening verdicts**

| Verdict | When |
|---|---|
| `NO_HIT` | No results above the threshold |
| `POTENTIAL_MATCH` | Matches found, none scored 1.0 |
| `CONFIRMED_MATCH` | At least one match scored 1.0 |

**Attribute rules** (`matchType`): `EXACT`, `BOOLEAN`, `SET`, `RANGE`, `DEFAULT`.
Rules are tried in ascending `priority`; the first match wins.

**Missing values** (`missingBehavior`):

| Value | Effect |
|---|---|
| `DEFAULT_SCORE` | Use the attribute's `defaultScore` (optional attributes only) |
| `MAX_RISK` | Score 100 |
| `INCOMPLETE` | Score 100 and flag the whole assessment as incomplete |

**Category rollup** (`rollupMethod`): `WEIGHTED_SUM`, `WEIGHTED_AVG`, `AVERAGE`, `MAX`.
**Overall combine** (`combineMethod`): `WEIGHTED_SUM`, `MAX`, `HYBRID` (currently behaves like `WEIGHTED_SUM`).

**Stages**: `ONBOARDING` scores only categories with `timing = ONBOARDING`;
`POST_ONBOARDING` scores everything.

Every scored attribute is stored as a **contribution line** (raw value, matched
rule, points, weight, weighted points, note), so each assessment can explain
exactly how it reached its level.

---

## API reference

Risk and tenant endpoints wrap responses in a standard envelope:

```json
{
  "data": { },
  "status": "SUCCESS | FAILED",
  "message": "human-readable summary",
  "isTechnical": false,
  "errors": [{ "field": "...", "message": "..." }]
}
```

Status codes: `200` read OK · `201` created · `400` validation (see `errors`) ·
`404` not found · `409` conflict (e.g. activating a non-draft model).

### Tenants

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/tenant` | Create a tenant |
| `GET` | `/v1/tenant?id={id}` | Get a tenant |
| `PATCH` | `/v1/tenant?id={id}` | Update a tenant |

```json
POST /v1/tenant
{
  "tenantIdentifier": "acme-bank",
  "tenantType": "ENTITY",
  "tenantName": "Acme Bank",
  "description": "Retail bank client",
  "extraDetails": {}
}
```

`tenantType`: `SERVICE` (internal service) or `ENTITY` (external client).

### Risk models

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/risk-models?tenantId={id}` | Create a DRAFT model (version auto-assigned) |
| `POST` | `/v1/risk-models/{id}/activate` | Activate a draft; retires the current ACTIVE one |

Lifecycle: `DRAFT → ACTIVE → RETIRED`. Only one ACTIVE model per tenant and customer type.

### Assessments

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/assessments` | Screen + score a customer |
| `GET` | `/v1/assessments/{id}?include=breakdown` | Fetch an assessment (with contribution lines) |
| `GET` | `/v1/assessments?tenantId=&customerId=` | A customer's assessment history, newest first |
| `GET` | `/v1/assessments/current?tenantId=&customerId=` | The customer's current risk level (latest assessment) |

```json
POST /v1/assessments
{
  "tenantId": "…",
  "customerId": "cust-123",
  "customerType": "INDIVIDUAL",
  "stage": "POST_ONBOARDING",
  "triggeredBy": "ONBOARDING",
  "attributePayload": {
    "age": 34,
    "country_of_residence": "KE",
    "product_tier": "PREMIUM"
  },
  "personIdentity": {
    "firstName": "Jane",
    "lastName": "Doe",
    "fatherName": null,
    "birthDate": "1991-04-12"
  }
}
```

- `customerType`: `INDIVIDUAL` (requires `personIdentity`) or `BUSINESS`
  (requires `businessIdentity: { "name", "jurisdiction" }`).
- `triggeredBy`: `ONBOARDING`, `SCREENING_EVENT`, `PERIODIC`, `MANUAL`.
- `sanctions`, `pep` and `adverse_media` are filled in from screening — don't send them.
- `stage`: `ONBOARDING` scores only `ONBOARDING`-timing categories; `POST_ONBOARDING`
  scores all of them, including screening. Override rules (e.g. confirmed sanctions → HIGH)
  apply at both stages.

### Raw screening

| Method | Path | Body |
|---|---|---|
| `POST` | `/api/v1/match/person` | `{ "firstName", "lastName", "fatherName", "birthDate" }` |
| `POST` | `/api/v1/match/business` | `{ "name", "jurisdiction" }` |

Both take `?engine=OPENSANCTIONS|YENTE|MOTIVA`. Returns
`{ "verdict": "...", "matches": [{ id, caption, score, datasets, topics, sourceUrls }] }`
directly (no envelope).

### Screening lookups

Read-only, returned as the engine sends them. All take `?engine=`.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/screening/search?q=&schema=&countries=&topics=&limit=&offset=` | Name search (not on MOTIVA). `schema` and `topics` are enums, case-insensitive |
| `GET` | `/api/v1/screening/entities/{id}` | Full entity record behind a match |
| `GET` | `/api/v1/screening/catalog` | Loaded datasets and versions — shows how fresh the data is |
| `GET` | `/api/v1/screening/algorithms` | Matching algorithms the engine supports |

Search has no date-of-birth filter (the engines don't offer one); use `/match/person` with `birthDate`.

---

## Risk model config format

The body of `POST /v1/risk-models`. Versions are assigned by the server.

```json
{
  "customerType": "INDIVIDUAL",
  "combineMethod": "WEIGHTED_SUM",
  "description": "Retail individuals v1",
  "overallThresholds": [
    { "riskLevel": "LOW",    "minScore": 0,  "maxScore": 39.99 },
    { "riskLevel": "MEDIUM", "minScore": 40, "maxScore": 69.99 },
    { "riskLevel": "HIGH",   "minScore": 70, "maxScore": 100 }
  ],
  "overrideRules": [
    {
      "condition": { "attribute": "sanctions", "op": "eq", "value": "CONFIRMED_MATCH" },
      "forceLevel": "HIGH",
      "reason": "Confirmed sanctions match"
    }
  ],
  "categories": [
    {
      "key": "geography",
      "displayName": "Geography",
      "weight": 0.6,
      "rollupMethod": "WEIGHTED_AVG",
      "timing": "ONBOARDING",
      "ordering": 1,
      "thresholds": [
        { "riskLevel": "LOW",    "minScore": 0,  "maxScore": 39.99 },
        { "riskLevel": "MEDIUM", "minScore": 40, "maxScore": 69.99 },
        { "riskLevel": "HIGH",   "minScore": 70, "maxScore": 100 }
      ],
      "attributes": [
        {
          "attributeDefinitionKey": "country_of_residence",
          "weight": 1,
          "required": true,
          "missingBehavior": "MAX_RISK",
          "rules": [
            { "matchType": "SET",     "matchValue": { "in": ["KE", "UG", "TZ"] }, "score": 20, "priority": 1 },
            { "matchType": "DEFAULT", "matchValue": {},                          "score": 60, "priority": 99 }
          ]
        }
      ]
    }
  ]
}
```

**Rule `matchValue` shapes**: `EXACT`/`BOOLEAN` → `{ "eq": … }` · `SET` → `{ "in": [ … ] }` ·
`RANGE` → `{ "min": …, "max": … }` · `DEFAULT` → `{}`.

**Override conditions** are a small JSON grammar:

- Leaf: `{ "attribute": "pep", "op": "eq", "value": true }`
- Composite: `{ "all": [ … ] }` or `{ "any": [ … ] }`
- Operators: `eq`, `ne`, `in`, `not_in`, `gt`, `gte`, `lt`, `lte`, `exists`

`forceLevel` is `MEDIUM` or `HIGH`; overrides can only raise a level.

**Validation** (on create/activate) checks, among other things, that scores are
within 0–100, threshold bands are contiguous and cover 0–100, keys are unique,
and category weights are present. A model without a sanctions override gets a
warning on draft and is blocked on activation.

**Seeded attribute definitions** (platform catalog, see `V15`/`V16` migrations):
`age`, `country_of_residence`, `product_tier`, `pep`, `adverse_media`, plus the
reserved `sanctions` key.

---

## Database

Flyway migrations in `src/main/resources/db/migration` (`V1`–`V16`). Hibernate
runs with `ddl-auto: validate`, so the schema must always come from a migration.

Main tables: `tenant`, `attribute_definition`, `risk_model`, `category`,
`attribute`, `value_score_rule`, `threshold`, `override_rule`,
`risk_assessment`, `category_result`, `contribution_line`.

Full entity reference: [`docs/cra-data-model.md`](docs/cra-data-model.md).

---

## Deployment

- **CI** — `.github/workflows/deploy.yml` builds the Docker image on every push
  to `main` and pushes `sactions-service:latest` and `sactions-service:<sha>` to
  Docker Hub (`DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` secrets).
- **Server** — `docker-compose.yml` runs the image with an `.env` file on the
  external `app-net` network. It's labelled for **Watchtower**, which pulls new
  `latest` images automatically.

Required `.env` on the server: `DOCKERHUB_USERNAME`, `SERVER_PORT`,
`SACTIONS_SERVICE_PORT`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`,
`OPENSANCTIONS_API_KEY`.

---

## Project docs

| Doc | Contents |
|---|---|
| [`docs/cra-data-model.md`](docs/cra-data-model.md) | Full entity reference and ERD |
| [`docs/cra-engine-implementation-plan.md`](docs/cra-engine-implementation-plan.md) | Phased build plan and design constraints |
| [`docs/ui-handover.md`](docs/ui-handover.md) | Frontend integration guide |

---

## Known gaps

- **No authentication** — all endpoints are open. Don't expose the service publicly yet.
- **Adverse media is approximated** from screening topics (sanction, debarment,
  crime, etc.), so it can overlap with the sanctions signal.
- **Engine errors** — a value with no matching rule and no `DEFAULT` rule, or a
  score outside every band, raises an exception (HTTP 500).
- **Tests** — only the context-load test exists; the scoring engine needs unit tests.
- Screening endpoints use `/api/v1/...` and no envelope, unlike the rest of the API.
