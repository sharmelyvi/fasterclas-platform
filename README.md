# FasterClas Platform

Production web platform for generating Peru-aligned planning documents for
teachers.

**Live:** [plataforma.fasterclas.com](https://plataforma.fasterclas.com) ·
**Status:** in production ·
**Product line:** second generation of FasterClas ·
**First generation:** [FasterClas WhatsApp Bot](https://github.com/sharmelyvi/fasterclas-whatsapp-bot)

## Product

- Converts guided or conversational intake into a monthly planning pack:
  learning units or projects, sessions, workshops, and evaluation instruments.
- Requires teacher confirmation before generation and supports block-level
  editing or regeneration without replacing the rest of the document.
- Exports editable DOCX files individually, by week, or as a complete ZIP.
- Includes account registration with email or Google sign-in, organizations,
  subscription gating, and card payments.
- Supports explicit Spanish and English routes, defaulting to Spanish.

## Engineering summary

- Designed a modular monolith with persisted generation jobs, `202 Accepted`
  polling, and bounded model concurrency.
- Kept model output behind deterministic workflow selection, Peru-specific
  curriculum rules organized behind a country-pack boundary, and Pydantic
  validation contracts.
- Modeled documents as canonical blocks so one section can be regenerated
  without replacing teacher-approved work.
- Integrated MercadoPago with signed webhooks, authoritative payment re-fetch,
  and database-enforced idempotent subscription activation.
- Operated the system in production: ran the public surface behind a Cloudflare
  edge, diagnosed
  failures across database pooling, OOXML rendering and third-party payment SDK
  behavior, and covered payment, idempotency and curriculum-contract paths with
  tests against a stubbed generator.

## System architecture

[![FasterClas Platform system architecture](./architecture.svg)](./architecture.svg)

The application is a server-rendered modular monolith: one deployable serves the
product, authentication, billing, support and the public pages, while keeping
internal module boundaries explicit. FastAPI owns the HTTP boundary, PostgreSQL is the system of record, and long-running generation is
represented as persisted jobs that the browser polls after receiving `202
Accepted`. Generation job state is persisted independently from request
handling, so a job survives the connection that created it and carries its own
terminal state.

## Why these design choices

### Deterministic routing before generation

User requests do not go directly to a model. Deterministic matching over YAML
blueprints selects the workflow and loads the relevant country-pack context.
This keeps product behavior inspectable and prevents model output from choosing
the document type or curriculum rules.

The [predecessor](https://github.com/sharmelyvi/fasterclas-whatsapp-bot) ran
semantic retrieval over a ChromaDB index inside its deployed generation path.
Retrieval was useful for finding curriculum examples and poor at selecting a
workflow, so this version keeps embeddings for retrieval and routes discrete
decisions deterministically.

### Explicit AI trust boundary

Multiple model providers sit behind an application-owned orchestration layer.
That layer owns routing, bounded concurrency, a per-job cost guard that refuses
a call whose projected cost exceeds its cap, transient-error fallback across
compatible generation paths, and per-call usage and latency metering. Provider
output must satisfy Pydantic contracts before persistence; schema validation
constrains shape and required fields and does not pretend to prove that
arbitrary model text is factually correct. Curriculum evaluation rules remain in
application-owned code.

### PostgreSQL as the system of record

PostgreSQL stores users, organizations, subscriptions, generation jobs and
canonical document blocks. Tenant access is enforced in the data-access layer and
tested on critical authorization paths — a user from another organization gets a
not-found, not a redirect. Document content stays independent from DOCX
rendering, which is what makes partial regeneration and multiple export formats
possible from the same canonical data.

## Payment gateway integration (MercadoPago)

The payment flow was integrated directly with MercadoPago's REST API, Payment
Brick, and webhooks.

- The browser tokenizes payment details through MercadoPago; FasterClas never
  stores raw card credentials.
- The server verifies the webhook signature and re-fetches the payment from
  MercadoPago before changing subscription state.
- Currency, amount, plan, user reference, and payment status are checked before
  activation.
- A unique MercadoPago payment identifier makes subscription activation
  idempotent when the same notification is delivered more than once.

## Production problems solved

- **Authentication slowed sharply while generation was running.** Long-running
  generation competed with web traffic for database capacity, so unrelated
  requests queued behind it. Pool instrumentation exposed the contention;
  bounded concurrency, environment-specific pool sizing and slow-request logging
  restored predictable latency. Dedicated workers holding only short-lived
  database transactions are the structural next step as generation concurrency
  grows.
- **Microsoft Word reported that exports required repair.** The fault was traced
  to orphan OOXML `w:lineRule` attributes in converted source templates. The
  affected templates were repaired at the document-structure level and the
  rendering path was hardened around XML-safe content.

## Selected implementation patterns

The following excerpts are shortened from the production implementation.
Business payloads and unrelated branches are omitted; the concurrency and trust
invariants are preserved.

### Idempotent job creation under concurrent requests

The API returns an existing job when a client retries with the same key. The
database conflict path closes the race between two requests that both pass the
first lookup. Job construction is omitted.

```python
existing = (
    db.query(GenerationJob)
    .filter(
        GenerationJob.author_id == user.id,
        GenerationJob.idempotency_key == normalized_key,
    )
    .first()
)
if existing is not None:
    return existing

db.add(job)
try:
    db.commit()
except IntegrityError:
    db.rollback()
    existing = (
        db.query(GenerationJob)
        .filter(
            GenerationJob.author_id == user.id,
            GenerationJob.idempotency_key == normalized_key,
        )
        .first()
    )
    if existing is not None:
        return existing
    raise
```

Dispatch happens only after the job row is committed; the dispatch call is
omitted.

### Payment verification with a database-enforced invariant

A webhook is not treated as proof of payment: its signature is verified, the
payment is re-fetched from MercadoPago, and currency, amount, plan and user
reference are checked before any state change. Activation itself is then made
idempotent below the application, by a partial unique index on the provider's
payment identifier — so a replayed notification cannot grant access twice even
if the application logic were wrong.

```python
Index(
    "uq_payment_reports_mercadopago_operation_number",
    "operation_number",
    unique=True,
    postgresql_where=text("method = 'mercadopago'"),
)
```

## Current constraints and evolution triggers

The table documents the system's current trade-offs and the conditions that
would justify a different architecture.

| Area | Current approach | Trade-off | Revisit when |
|---|---|---|---|
| Deployment | Modular monolith | Low operational overhead, but one shared release and failure domain | A boundary needs its own release cadence or failure domain |
| Generation | Jobs persisted, executed inside the application deployment | Job state modeled in the schema without operating a broker, but restarts can interrupt execution | Generation starts competing regularly with web traffic for database capacity, queueing becomes persistent, or restarts affect job completion |
| Tenancy | Enforced in the data-access layer, tested on critical paths | Centralized and simple, but the database is not yet a second isolation boundary | Higher-assurance institutional deployments require defense in depth |
| Model routing | Deterministic matching | Inspectable and reproducible, but coverage has to be maintained explicitly | Deterministic coverage becomes the limiting constraint |
| Documents | Canonical blocks separated from rendering | Partial regeneration without discarding approved work, but no versioning or approval history | Institutional review requires an audit trail |

## Stack

`Python 3.12` · `FastAPI` · `PostgreSQL` · `SQLAlchemy` · `Alembic` · `Pydantic` · `Jinja2` · `HTMX` · `Tailwind CSS` · `Anthropic` · `Gemini` · `Vertex AI` · `docxtpl` · `python-docx` · `MercadoPago` · `Cloudflare` · `Railway`

---

**Role:** solo founder - product, backend and data architecture, AI
orchestration, document rendering, payments, deployment, and operations.

**Repository scope:** this repository contains the engineering case study; the
production source code and customer data remain private.
