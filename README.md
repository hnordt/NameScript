# NameScript

**Status:** First draft (v0.1.0)

A small, strict language for naming in software.  
Singular names mean **types**. Plural names mean **runtime lists**.

---

## Table of contents
- [What is NameScript](#what-is-namescript)
- [Why](#why)
- [Core rule](#core-rule)
- [Language model](#language-model)
- [Spec (v0.1)](#spec-v01)
- [Examples](#examples)
- [How to adopt](#how-to-adopt)
- [Tooling (early plans)](#tooling-early-plans)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [License](#license)

---

## What is NameScript
NameScript is a **controlled English** for naming in programming: variables, tables, classes, files, configs, routes.

It removes flexible grammar and replaces it with a few clear rules so names stay stable and predictable across a codebase.

---

## Why
- Names should describe **what a thing is**, not what it does today.
- Stable names reduce churn and confusion.
- Shared rules help teams work faster and review faster.
- Works across languages, stacks, and tooling.

---

## Core rule
> **Use singular nouns for types and definitions. Use plural nouns only for runtime lists.**

---

## Language model

### Subset of English
- No case inflection
- No verb tenses in names
- No usage words like `to_`, `from_`, `processed_`

### Superset (added meaning)
- **Singular noun** = entity type (definition)
- **Plural noun** = a list of instances (runtime value)

---

## Spec

### 1) Entities (tables, models, classes, types)
Use **singular, uninflected nouns**.
```
project
user
invoice
team
```
Reason: these define one unit of an entity, even when empty.

### 2) Runtime collections (arrays, lists, sets)
Use **plural nouns**.
```
projects
users
```
Reason: these values hold many items at runtime.

### 3) Columns / fields / attributes
Use **singular nouns**.
```
name
email
price
```

**Foreign keys**
```
user_id
project_id
```

### 4) Join tables (many-to-many)
Use **two singular nouns**, alphabetical, underscore.
```
order_product
project_user
role_permission
```

### 5) Event / log tables
**Entity + event/log noun**.
```
project_event
auth_log
```

### 6) Booleans
Pick one style and stick to it.
```
active
is_active
has_access
```

### 7) Hashes, blobs, tokens
**Noun + noun**. No verb forms.
```
password_hash
avatar_blob
api_token
```

### 8) Routes / resources
- Path uses **plural** (collection on the wire)
- Resource name (type) stays **singular** in code
```
GET /projects       -> returns projects
GET /projects/:id   -> returns one project
```

### 9) Files and modules
- Entity file: singular
- Collections in code: plural
```
project.ts
project.repository.ts
projects.fixture.json
```

### 10) Never name by usage or state
Do not encode write/read direction, process state, or tense in names.
```
🚫 to_projects, from_users, processed_invoices, hashed_password
✅ projects, users, invoices, password_hash
```

---

## Examples

### TypeScript (entities and collections)
```ts
// entity (type/definition)
type Project = {
  id: string
  name: string
  ownerId: string
  createdAt: string
  updatedAt: string
}

// runtime collection
const projects: Project[] = await db.project.findMany()
```

### SQL (schema)
```sql
create table project (
  id uuid primary key,
  name text not null,
  owner_id uuid not null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table project_user (
  project_id uuid not null references project(id),
  user_id uuid not null references "user"(id),
  primary key (project_id, user_id)
);

create table project_event (
  id uuid primary key,
  project_id uuid not null references project(id),
  kind text not null,
  occurred_at timestamptz not null default now()
);
```

### JSON config
```json
{
  "project": { "defaultStatus": "active" },
  "projects": ["alpha", "beta"]  // runtime list
}
```

### REST
```
GET    /projects
POST   /projects
GET    /projects/:id
PATCH  /projects/:id
DELETE /projects/:id
```

### GraphQL (concept)
```graphql
type Project {
  id: ID!
  name: String!
  owner_id: ID!
}

type Query {
  project(id: ID!): Project
  projects(limit: Int): [Project!]!
}
```

---

## How to adopt

1. **Pick the core rule**  
   Singular for types, plural for runtime lists.

2. **Rename high-noise areas first**  
   Tables, models, join tables, boolean fields.

3. **Align layers**  
   Class `Project` ↔ table `project` ↔ route `/projects`.

4. **Set lint rules**  
   Block verbs, tenses, and usage words in names.

5. **Document the decision**  
   Add this spec to your README or CONTRIBUTING.

---

## Tooling (early plans)

> CLI: `namescript`

Planned commands:
```
namescript lint      # scan files and report violations
namescript explain   # show which rule a name breaks
namescript suggest   # propose a compliant name
```

Draft ESLint rule ideas:
- `namescript/no-verb-in-name`
- `namescript/singular-entity`
- `namescript/plural-collection`
- `namescript/foreign-key-suffix` (`_id`)
- `namescript/boolean-style` (`active` or `is_*`)

---

## FAQ

**Q: Why singular table names?**  
A table defines the **type** of a row. Row count changes; type does not.

**Q: Why plural route paths?**  
HTTP paths often represent collections on the wire. Code still uses singular for the entity.

**Q: Is this just “naming conventions”?**  
It is a **small language** with strict meaning: singular = type, plural = list. The goal is less debate, more consistency.

**Q: Does this replace DDD?**  
No. It complements it with a concrete, enforceable naming layer.

---

## Contributing
- Open issues with concrete examples and a short rationale.
- Keep rules small and testable.
- Use plain language in proposals.

---

## Roadmap
- v0.2: CLI prototype (`lint`, `explain`)
- v0.3: ESLint plugin (TS/JS)
- v0.4: SQL linter rules
- v0.5: VS Code extension
- v1.0: Stable spec + reference tests

---

## License
MIT

---

### One-line reminder
**Name what the thing *is*. Singular for types. Plural for runtime lists.**
