---
description: Unified DDD workflow — auto-detects the scenario (new domain modeling, legacy refactor, module refactor, or testing) and guides the conversation accordingly using the DDD skill
---

# DDD — Domain-Driven Design Workflow

This is the entry-point workflow for all DDD-related work. It activates the DDD skill, detects the user's scenario, and routes to the appropriate sub-workflow.

## Prerequisites

1. **Activate the DDD skill** — Read `.agent/skills/DDD/SKILL.md` before proceeding.
2. **Language rule** — This workflow is written in English. All documents, tables, and artifacts generated for the user MUST be in the language the user is using in the conversation.

---

## Step 1: Detect the Scenario

Classify the user's request into one of the following scenarios. If the scenario is ambiguous, ask the user ONE clarifying question using multiple-choice:

```
Which of the following best describes your goal?

  A) Model a NEW business domain from scratch (greenfield)
  B) Introduce DDD into a LEGACY project (Strangler Fig migration)
  C) Refactor SPECIFIC MODULES of an existing project into DDD architecture
  D) Write TESTS for existing DDD code (unit / integration / E2E)
```

### Scenario Detection Signals

| Signal in user's message | Likely scenario |
|--------------------------|-----------------|
| "new feature", "new project", "design from scratch", "model this business" | **A — Discovery** |
| "legacy code", "old project", "strangler", "gradually introduce DDD", "migrate" | **B — Legacy Refactor** |
| "refactor module", "refactor specific directory", "restructure this module" | **C — Module Refactor** |
| "write tests", "add tests", "test coverage", "testing strategy" | **D — Testing** |
| "DDD" with no further context | Ask the clarifying question above |

---

## Step 2: Execute the Matched Sub-Workflow

Once the scenario is identified, follow the corresponding workflow below. Each sub-workflow is self-contained with its own steps and checklist.

---

### Scenario A — New Domain Discovery

Use when modeling a brand-new business domain from scratch.

**Full workflow**: `/ddd-discovery`

Summary of key phases:

1. **Business interview** — Ask questions one at a time (prefer multiple-choice): core goal, actors, triggers, success criteria, constraints.
2. **Ubiquitous Language** — Build a bilingual glossary table. One concept = one name. Code naming must match.
   - Reference: `.agent/skills/DDD/references/ubiquitous-language.md`
3. **Bounded Context identification** — For each core concept, ask: "Does this concept mean different things in different parts of the system?" Draw a context map (ASCII/Mermaid).
   - Reference: `.agent/skills/DDD/references/bounded-contexts.md`
4. **Tactical modeling** — Produce a Planning Table (Entity / Value Object / Aggregate Root / Domain Service / Domain Event / Repository). Use the decision tree from the DDD skill Step 4.
5. **Design document output** — Context map, aggregate diagram, glossary, planning table, file structure preview.
6. **Review gate** — ⚠️ Do NOT proceed to implementation until the user confirms the design.

After confirmation, use the creation workflows:
- `/create-aggregate`, `/create-repository`, `/create-use-case`, `/create-domain-event`, `/create-domain-service`

#### Checklist

- [ ] Business goal, actors, and triggers clarified
- [ ] Ubiquitous Language glossary established
- [ ] Bounded Contexts identified with context map
- [ ] Planning Table completed
- [ ] Design document output and user reviewed
- [ ] User confirmed — ready for implementation

---

### Scenario B — Legacy Project Refactor (Strangler Fig)

Use when gradually introducing DDD into an existing (legacy) project.

**Full workflow**: `/ddd-legacy-refactor`

Summary of key phases:

1. **Scan current state** — Analyze existing code structure. Classify sub-domains:
   - **Core**: Competitive advantage, highest complexity → highest DDD investment
   - **Supporting**: Serves the core, moderate business logic → moderate investment
   - **Generic**: Common capabilities (auth, notifications) → use off-the-shelf solutions
2. **Draw context map** — Identify module relationships, strong couplings, shared database tables.
   - Reference: `.agent/skills/DDD/references/bounded-contexts.md`
3. **Choose entry point** — Pick the first module to refactor based on priority:
   1. Most cohesive module in core domain (fewest external dependencies)
   2. Module about to receive new features (piggyback on new work)
   3. Most bug-prone module (highest refactor ROI)
4. **Build Anti-Corruption Layer (ACL)** — Isolate new DDD code from legacy code with translators.
   - Reference: `.agent/skills/DDD/references/anti-corruption-layer.md`
5. **Strangler Fig migration** — Execute in phases:
   - Phase 1: New features use DDD, coexist with legacy via ACL
   - Phase 2: Migrate legacy module core logic to Domain layer
   - Phase 3: Legacy module degrades to ACL adapter
   - Phase 4: Remove legacy code and ACL
   - Run full tests + `verification-checklist.md` after each phase
6. **Build Ubiquitous Language incrementally** — Map old code names → business meaning → new domain names.
   - Reference: `.agent/skills/DDD/references/ubiquitous-language.md`

#### Checklist

- [ ] Sub-domains identified (core / supporting / generic)
- [ ] Context map drawn with coupling points annotated
- [ ] Entry point chosen with rationale
- [ ] ACL established, new/legacy code isolated
- [ ] Ubiquitous Language mapping maintained
- [ ] Each migration phase verified via checklist

---

### Scenario C — Module-Level Refactor

Use when refactoring specific modules into DDD architecture without modifying existing files until confirmed.

**Full workflow**: `/ddd-module-refactor`

Summary of key phases:

1. **Scan existing modules** — List top-level modules with file count, line count, responsibilities, and external dependencies. Present a module table and **wait for user to confirm which modules to refactor**.
2. **Analyze target module** — Deep-dive into exports, imports, reverse dependencies, and side-effect entry points. Output a dependency diagram.
3. **Create new directory structure** — 🔒 All new code goes into new directories. Never modify original files.
   ```
   src/domain/<context>/         → entities, value-objects, events, services
   src/application/<context>/    → commands, queries, usecases
   src/infrastructure/<context>/ → repositories, adapters, acl
   ```
   - Reference: `.agent/skills/DDD/references/layered-architecture.md`
4. **Build ACL** — Translate between legacy data formats and domain models.
   - Reference: `.agent/skills/DDD/references/anti-corruption-layer.md`
5. **Migrate core logic** — Follow the order: Value Objects → Entities → Domain Services → Repository interfaces → Repository implementations → Use Cases → Domain Events. Use the creation workflows (`/create-aggregate`, etc.).
6. **Ubiquitous Language mapping** — Map old names → business meaning → new domain names.
7. **Create entry adapters** — Build equivalent export files that wrap new DDD implementation with old API signatures.
8. **Verify** — Write tests using `/ddd-testing` workflow before replacing any entry points.
9. **Replace entry points** — ⚠️ Each replacement must be individually confirmed by the developer with a diff preview and rollback instructions.
10. **Cleanup (optional)** — Remove old code only after all tests pass and no import references remain.

#### Checklist

- [ ] Existing modules scanned, user confirmed refactor scope
- [ ] Target module dependencies analyzed
- [ ] New directory structure created (no original files modified)
- [ ] ACL established
- [ ] Core logic migrated to new files
- [ ] Ubiquitous Language mapping maintained
- [ ] Entry adapters created with equivalent API signatures
- [ ] New implementation verified with tests
- [ ] Each entry replacement individually confirmed by developer
- [ ] All tests pass after replacement

---

### Scenario D — DDD Testing Strategy

Use when writing tests for DDD-architected code.

**Full workflow**: `/ddd-testing`

Summary of key phases — follow the **priority order**:

| Priority | Layer | Test Type | Key Principle |
|----------|-------|-----------|---------------|
| 1 (highest) | **Domain** | Pure unit tests | Zero mocks — test entities, value objects, domain services, aggregate invariants |
| 2 | **Application** | Stub/fake tests | Use fake implementations (e.g., `InMemoryRepository`), NOT mock frameworks. Test orchestration, not business logic |
| 3 | **Infrastructure** | Integration tests | Real external dependencies. Separate test suite. Clean up in `beforeEach`/`afterEach` |
| 4 | **E2E** | Cross-layer tests | Full flow from API entry to persistence |

File structure convention:
```
tests/
├── unit/domain/           # Priority 1
├── application/           # Priority 2
├── integration/           # Priority 3
│   └── infrastructure/
└── e2e/                   # Priority 4
```

#### Checklist

- [ ] Domain layer tests cover all entity behaviors and value objects
- [ ] Domain layer tests have zero mocks/stubs (pure unit tests)
- [ ] Application layer uses fakes, not mock frameworks
- [ ] Application layer tests only orchestration, not business logic
- [ ] Infrastructure integration tests have independent cleanup
- [ ] Test names clearly express business intent

---

## Conversation Guidance

When the user's intent does not clearly match a scenario, guide the conversation with these principles:

1. **Ask, don't assume** — When in doubt about the scenario, ask ONE multiple-choice question.
2. **One question at a time** — Never dump a list of questions. Ask sequentially, wait for answers.
3. **Offer choices** — Present options as `A/B/C` rather than open-ended questions.
4. **Confirm before implementing** — Always present a design document (planning table, context map, etc.) and get explicit user confirmation before writing code.
5. **Reference the DDD skill** — For any tactical modeling decisions, consult the DDD skill's decision trees and reference documents.
6. **Documents in user's language** — All generated artifacts (glossary tables, design docs, planning tables, checklists) must be written in the language the user is using.
