---
context: conversation
allowed-tools: AskUserQuestion, Bash, Grep, Agent
description: Review backend microservice PRs for hexagonal architecture compliance, DDD, and event-driven design
---

# Architecture Review

## Description

Performs an architecture review of backend microservice PRs across TypeScript/Node.js, Go, and PHP stacks. Validates hexagonal architecture compliance, Domain-Driven Design patterns, and event-driven design. Produces a structured report with severity, corrective guidance, and a mergeability verdict.

This POC version is intentionally narrow. It keeps a single review workflow as the base for future plugin expansion.

## Usage

/architecture-review

## When to Use

Invoke this skill when:
- Reviewing a PR that touches backend microservice code
- Ensuring a new service follows a clean ports-and-adapters design
- Validating that domain logic is not leaking into infrastructure layers
- Checking event-driven communication patterns between services
- Running a pre-merge architecture gate

## What It Does

### Step 1: Collect PR Context

Asks for:
- PR number or branch name, or a diff
- Repository name
- Primary stack: TypeScript/Node.js, Go, or PHP

### Step 2: Fetch Diff and File Tree

Uses Bash and Grep to fetch PR data directly from GitHub without requiring a local checkout:
- Run `gh pr view <PR_NUMBER> --repo <org>/<repo> --json title,headRefName,baseRefName` to get PR metadata
- Run `gh api repos/<org>/<repo>/pulls/<PR_NUMBER>/files --jq '.[].filename'` to list changed files
- Run `gh pr diff <PR_NUMBER> --repo <org>/<repo>` for full diff content
- Map changed files to architectural layers based on directory structure

### Step 3: Layer Classification

Identifies each changed file's architectural layer.

**TypeScript/Node.js**
| Directory Pattern | Layer |
|---|---|
| `src/domain/` | Domain |
| `src/application/` | Application |
| `src/infrastructure/` | Infrastructure |
| `src/shared/` | Shared kernel |
| `src/interfaces/` or `src/controllers/` | Interface adapters |

**Go**
| Directory Pattern | Layer |
|---|---|
| `internal/domain/` | Domain |
| `internal/app/` or `internal/usecase/` | Application |
| `internal/infra/` or `internal/adapter/` | Infrastructure |
| `cmd/` | Entry points |
| `pkg/` | Shared or exported packages |

**PHP/Laravel**
| Directory Pattern | Layer |
|---|---|
| `app/Domain/` | Domain |
| `app/Application/` | Application |
| `app/Infrastructure/` | Infrastructure |
| `app/Http/Controllers/` | Interface adapters |
| `app/Providers/` | Composition root |

### Step 4: Run Architecture Checks

Executes checks across six dimensions.

#### 4.1 Dependency Rule Violations

Ensures inner layers never import outer layers:
- Domain must not import Application, Infrastructure, or Interface layers
- Application must not import Infrastructure or Interface layers
- Detects violations via import, require, or use statement analysis

**Patterns to detect**
```bash
gh pr diff <PR_NUMBER> --repo <org>/<repo> > /tmp/pr_diff.txt

grep -n "^+" /tmp/pr_diff.txt | grep -E "from.*infrastructure|from.*infra|require.*infrastructure" | grep -v "^---"
grep -n "^+" /tmp/pr_diff.txt | grep -E '".*infra|".*adapter|".*repository/postgres'
grep -n "^+" /tmp/pr_diff.txt | grep -E "use App\\\\Infrastructure|use App\\\\Http"
```

#### 4.2 Domain Purity

Domain layer must contain only pure business logic:
- No framework annotations on domain entities
- No database queries inside domain services
- No HTTP client calls inside domain objects
- Domain entities depend only on primitives or other domain types

#### 4.3 Port and Adapter Compliance

Validates the ports-and-adapters pattern:
- Outbound ports live in `application/` or `domain/`
- Concrete adapters live in `infrastructure/`
- Use cases depend on ports, never concrete adapters
- Dependency injection wires adapters at the composition root

#### 4.4 Use Case Structure

Each use case or application service should:
- Expose a single public entrypoint like `execute()`, `handle()`, or `run()`
- Accept a command or query DTO, not framework request objects
- Return a result DTO instead of leaking domain entities outward
- Coordinate domain objects and ports without owning business rules

#### 4.5 Event-Driven Communication

Validates service communication patterns:
- Domain events are declared in the domain layer
- Event publishing goes through an `EventBus` port
- Event handlers live in the application layer
- Domain and application layers do not make direct service-to-service HTTP calls unless explicitly modeled through an anti-corruption layer

#### 4.6 DDD Tactical Patterns

Checks for DDD building blocks:
- Entities have identity and encapsulate state changes
- Value objects are immutable and compare by value
- Aggregates enforce invariants at the root
- Repositories exist per aggregate root
- Domain services are used only when logic does not belong to one entity

### Step 5: Language-Specific Checks

**TypeScript/Node.js**
- No `any` in domain or application layers
- Validation libraries stay at the interface layer
- Domain entities use encapsulated fields and behavior methods
- No `Request` or `Response` objects crossing into the application layer

**Go**
- Interfaces are defined where they are consumed
- No `database/sql` or ORM imports in the domain layer
- `context.Context` is propagated intentionally
- Errors are wrapped with `%w` where appropriate

**PHP/Laravel**
- Eloquent models stay in infrastructure
- No `Illuminate` imports in `app/Domain/`
- Service container bindings live in providers
- Controllers delegate to application use cases

### Step 6: Generate Review Report

Produces a report in this format:

```text
============================
ARCHITECTURE REVIEW REPORT
============================

PR: #<number> - <title>
Branch: <headRefName> -> <baseRefName>
Repository: <repo>
Stack: <TypeScript|Go|PHP>
Reviewed: <timestamp>

-----------------------------
LAYER MAP
-----------------------------
Domain layer files:         <count>
Application layer files:    <count>
Infrastructure layer files: <count>
Interface adapter files:    <count>
Uncategorized:              <count>

-----------------------------
VIOLATIONS
-----------------------------

[CRITICAL] Dependency Rule Violation
  File: src/domain/services/ExampleService.ts:12
  Issue: Domain service imports infrastructure adapter directly
  Fix: Depend on a port interface instead

[HIGH] Domain Entity Exposes Mutable State
  File: src/domain/entities/Example.ts
  Issue: Public mutation bypasses invariants
  Fix: Replace setters with domain methods

-----------------------------
COMPLIANT PATTERNS FOUND
-----------------------------
✓ Repository interface defined in inner layer
✓ Value objects are immutable
✓ Domain events declared in domain layer

-----------------------------
VERDICT
-----------------------------
Status: BLOCKED | PASS
```

### Step 7: Provide Corrective Examples

For each critical or high-severity violation, generate a focused before-and-after snippet in the repository's language.

## Resources

Use the plugin resource at `resources/compound-engineering-plugin/README.md` as the starting reference for expanding this review into a broader engineering workflow plugin.

## Output

The skill should return:
- A concise architecture review report
- Specific violations with file references
- A pass or blocked verdict
- Concrete remediation guidance for critical and high-severity issues
