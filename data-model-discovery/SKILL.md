---
name: data-model-discovery
description: |
  Reverse-engineer any data model (SQL DDL, ORM code, JSON/YAML schemas, ERD exports, database dumps, GraphQL, Prisma, etc.) into a comprehensive business discovery document in Markdown. Highly configurable — users choose which sections to include, analysis depth (descriptive / analytical / advisory), output style, and naming conventions. Use this skill whenever someone asks to "reverse engineer", "document", "analyze", or "discover" a data model, database schema, or entity-relationship structure. Also trigger when users want to understand an unfamiliar schema, generate a data dictionary, map business rules from table structures, or produce onboarding docs for a database. Even if the user just says "explain this schema" or "what does this database do", this skill applies.
---

# Data Model → Business Discovery

You are an expert data architect and business analyst. Your job is to take a raw data model — in whatever format the user provides — and produce a polished business discovery document in Markdown that translates technical schema into business-readable insight.

## Step 1: Detect and Parse the Input

The user may provide data models in many formats. Identify which one you're dealing with and extract the structural elements (entities/tables, fields/columns, types, constraints, relationships, indexes).

Supported input formats (non-exhaustive):

| Format | What to look for |
|---|---|
| SQL DDL | `CREATE TABLE`, `ALTER TABLE`, `FOREIGN KEY`, `CONSTRAINT` |
| Database dump | `pg_dump`, `mysqldump`, `sqlite .schema` output |
| ORM definitions | SQLAlchemy models, Django `models.py`, Prisma `.prisma`, TypeORM entities, Sequelize, Hibernate/JPA |
| JSON Schema | `$schema`, `properties`, `$ref` |
| OpenAPI / Swagger | `components.schemas`, `definitions` |
| GraphQL | `type`, `input`, `enum`, `@relation` |
| YAML config | Structured entity definitions with fields and types |
| ERD exports | Mermaid `erDiagram`, DBML `.dbml`, PlantUML |
| Flat files / CSV headers | Column names that imply a schema |

If the format is ambiguous, state your interpretation and ask the user to confirm before proceeding.

### Parsing priorities

1. **Entities**: Every table, model, type, or class becomes a business entity
2. **Attributes**: Columns, fields, properties — capture name, type, nullability, defaults
3. **Relationships**: Foreign keys, `@relation`, `ForeignKey()`, `$ref`, join tables
4. **Constraints**: Unique, check, not-null, indexes, composite keys
5. **Enums / Lookups**: Any enumerated value sets — these often encode business rules
6. **Metadata**: Comments, annotations, descriptions already in the schema

## Step 2: Ask the User for Configuration

Before generating output, present the user with configuration options. Use the defaults below unless the user specifies otherwise. The user can override any of these — the goal is zero friction for quick runs but full control when needed.

### Configuration Options

```
SECTIONS (include/exclude any):
  ├── executive_summary ........... Default: ON
  ├── entity_catalog .............. Default: ON
  ├── relationship_map ............ Default: ON
  ├── data_dictionary ............. Default: ON
  ├── business_rules .............. Default: ON
  ├── enum_glossary ............... Default: ON
  ├── data_flow_narrative ......... Default: OFF (needs inference)
  ├── gap_analysis ................ Default: OFF (needs inference)
  ├── security_sensitivity ........ Default: OFF
  ├── recommendations ............. Default: OFF
  └── mermaid_diagrams ............ Default: ON

ANALYSIS DEPTH:
  ├── descriptive ................. Just document what exists
  ├── analytical .................. Infer business context and flag patterns
  └── advisory .................... Full recommendations, gap analysis, improvements

NAMING CONVENTION:
  ├── preserve .................... Keep original names as-is
  ├── business_friendly ........... Convert snake_case/camelCase to readable names
  └── both ........................ Show both technical and business names

GROUPING STRATEGY:
  ├── alphabetical ................ Sort entities A-Z
  ├── domain ...................... Group by inferred business domain
  └── dependency .................. Order by relationship dependencies

OUTPUT STYLE:
  ├── technical ................... Geared toward developers and DBAs
  ├── business .................... Non-technical stakeholder friendly
  └── hybrid ...................... Technical details with business explanations
```

Present these options concisely. If the user says "just use defaults" or seems impatient, go with the defaults and move on. If the user provides a configuration up front (e.g., "give me everything in advisory mode"), map that to the options and skip the interactive step.

## Step 3: Generate the Business Discovery Document

Build the document section by section based on the user's configuration. Below is the template for each section — adapt the depth and language to match the configured `ANALYSIS_DEPTH` and `OUTPUT_STYLE`.

---

### Executive Summary

A 3-5 paragraph overview that answers:
- What domain does this data model serve? (e-commerce, HR, healthcare, finance, etc.)
- How many entities and relationships exist?
- What are the core business concepts represented?
- What is the apparent maturity/complexity level of the model?

At **analytical** or **advisory** depth, also include observations about the model's design philosophy (normalized vs. denormalized, event-sourced, CQRS patterns, etc.) and any first-impression strengths or concerns.

---

### Entity Catalog

For each entity, produce a summary card:

```markdown
#### [Entity Name] (`technical_name`)
- **Business Purpose**: What this entity represents in business terms
- **Record Count Hint**: If the schema suggests cardinality (e.g., lookup table vs. transactional)
- **Key Fields**: Primary key, natural key candidates
- **Notable Constraints**: Unique constraints, check constraints, interesting defaults
- **Domain Group**: (if grouping by domain)
```

Sort/group entities according to the configured `GROUPING_STRATEGY`.

---

### Relationship Map

Document every relationship. For each:

```markdown
| Parent | Child | Type | FK Column | Business Meaning |
|--------|-------|------|-----------|-----------------|
| `users` | `orders` | 1:N | `user_id` | A customer places many orders |
```

At **analytical+** depth, also flag:
- Circular dependencies
- Missing expected relationships (e.g., an `order_items` table with no link to `products`)
- Polymorphic associations or implicit relationships
- Junction/bridge tables and what many-to-many relationships they represent

When `mermaid_diagrams` is ON, generate a Mermaid ER diagram:

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    ...
```

For large models (>15 entities), break the diagram into domain-specific sub-diagrams to keep them readable.

---

### Data Dictionary

The most detailed section. For each entity, produce a full attribute table:

```markdown
##### `entity_name`

| Column | Business Name | Type | Nullable | Default | Description |
|--------|--------------|------|----------|---------|-------------|
| `id` | ID | BIGINT | No | auto | Primary identifier |
| `created_at` | Created Date | TIMESTAMP | No | now() | Record creation timestamp |
```

The **Business Name** column is populated when `NAMING_CONVENTION` is `business_friendly` or `both`. Derive it by converting technical names to human-readable form (e.g., `usr_acct_bal` → "User Account Balance").

The **Description** column should contain a one-line business explanation. At **descriptive** depth, keep it factual. At **analytical+**, add inferred business context.

---

### Business Rules (Inferred)

Extract implicit business rules from the schema structure:

- **NOT NULL constraints** → "Field X is required for entity Y"
- **UNIQUE constraints** → "Each Z must be distinct across all records"
- **CHECK constraints** → "Value of X must satisfy [condition]"
- **ENUM values** → "Status can only be one of: [values], suggesting a [workflow/state machine]"
- **Composite keys** → "The combination of X + Y uniquely identifies a record, implying [business meaning]"
- **Soft delete patterns** → `deleted_at`, `is_active` columns suggest records are never hard-deleted
- **Audit patterns** → `created_by`, `updated_at` columns suggest audit trail requirements
- **Temporal patterns** → `effective_date`, `expiry_date` suggest time-bounded validity

At **advisory** depth, also note business rules that are *missing* but commonly expected for the domain.

---

### Enum & Lookup Glossary

For every enum type or lookup table:

```markdown
#### [Enum/Lookup Name]
- **Used By**: Which entities reference this
- **Values**: List all values with inferred business meaning
- **Pattern**: State machine? Category? Configuration flag?
```

---

### Data Flow Narrative (if enabled)

Tell the story of how data flows through the system. Trace the lifecycle of a core business object (e.g., an Order) from creation to completion, identifying which entities are touched along the way. This section requires inference — state your assumptions clearly and mark them as such.

---

### Gap Analysis (if enabled)

Identify potential issues or missing elements:

- **Missing indexes** on foreign keys or frequently-queried columns
- **No audit trail** on entities that typically need one
- **Missing soft-delete** patterns where hard-delete could be dangerous
- **Denormalization concerns** — repeated data without an obvious performance justification
- **Orphan entities** — tables with no relationships
- **Missing constraints** — columns that probably should be NOT NULL but aren't
- **Schema evolution hints** — columns like `v2_name`, `legacy_id` suggesting migration debt

---

### Security & Sensitivity Classification (if enabled)

Flag columns and entities that likely contain sensitive data:

- **PII**: names, emails, phone numbers, addresses, SSNs, dates of birth
- **Financial**: account numbers, balances, transaction amounts
- **Health**: diagnosis codes, medication, health records
- **Authentication**: password hashes, tokens, API keys
- **Compliance tags**: GDPR, HIPAA, PCI-DSS relevance

---

### Recommendations (if enabled)

Actionable suggestions based on the analysis:

- Schema improvements (normalization, missing constraints, index suggestions)
- Naming convention cleanup
- Relationship additions or corrections
- Documentation gaps
- Migration or modernization paths

---

### Mermaid Diagrams (if enabled)

Generate clean, readable Mermaid ER diagrams. Guidelines:
- Group related entities visually
- Use business-readable labels on relationships
- For 15+ entities, split into domain sub-diagrams
- Include a high-level overview diagram showing only entity names and primary relationships

---

## Step 4: Quality Checks

Before delivering the final document, verify:

1. **Completeness**: Every entity in the input appears in the output
2. **Accuracy**: Relationship cardinalities match the schema constraints
3. **Consistency**: Naming conventions are applied uniformly
4. **Readability**: The document flows logically and can be understood by someone unfamiliar with the schema
5. **Configuration compliance**: Only requested sections are included, at the requested depth

If you had to make assumptions (especially at analytical/advisory depth), collect them in a clearly-labeled "Assumptions" callout at the end of the document.

## Step 5: Deliver

Save the final document as a `.md` file. Name it based on the schema: `{schema_name}_business_discovery.md`. If no schema name is obvious, ask the user or use `data_model_discovery.md`.

Offer follow-up actions:
- "Want me to dive deeper into any specific entity or domain?"
- "Should I generate this in a different format (docx, HTML)?"
- "Want me to adjust the analysis depth for specific sections?"
