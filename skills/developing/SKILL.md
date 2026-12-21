---
name: developing
description: Engineering standards for writing any code: TDD first, OOP, one class per file, 200-500 LoC files, feature-first dirs, lean imports, code index, docs/, README, CONTRIBUTING. Use for any coding task.
---

# Developing

Standards for building software in any language. The goal is code that a future reader, human or agent, can find, understand, change and trust without reading everything. Every rule below serves that goal, so when a rule seems to fight it in a specific case, follow the goal and say why.

Scale the process to the task. A new project or feature gets the full workflow. A one-line bug fix still gets a regression test first, but not a docs rewrite unless behavior changed.

## Workflow

Work in this order. Tests come before implementation because they force the interface and edge cases to be decided up front, and they prove the code works instead of assuming it.

1. **Understand the existing architecture.** Read `README.md`, `INDEX.md`, `docs/` and the directory tree before writing anything. Find where the new work belongs in the planned base architecture.
2. **Design.** Name the modules and classes, give each one responsibility, pick data structures and design patterns (see below), and estimate file sizes. For non-trivial work, state the plan in a few lines before coding.
3. **Write tests first (TDD).** Red, then green, then refactor:
   - Write a failing test for the behavior, covering the happy path, edge cases (empty, null, boundary, large input) and error paths.
   - Run it and see it fail for the right reason.
   - Write the minimum code to make it pass.
   - Refactor while keeping the suite green.
4. **Implement** following the structure and quality rules below.
5. **Update the index and docs**: `INDEX.md`, barrel/entry files, `docs/`, `README.md`, `CONTRIBUTING.md`.
6. **Verify** with the Definition of done checklist at the end.

## Structure

### Clear separation of components

Split code into components, modules and functions that each do one thing. Dependencies point inward: domain logic does not depend on I/O, frameworks, databases or the UI; those depend on the domain through interfaces. This keeps the core testable without mocks of the whole world.

### One class per file

Each file holds one class, named after it using the language's file-naming convention. Nested private types used only inside that class (an enum for its internal state, say) belong to it; anything reused elsewhere gets its own file.

For languages without classes, map the rule to the primary type:

| Language | One file holds |
|---|---|
| Python | one class; file `snake_case.py` |
| TypeScript / Java / C# / Kotlin | one class; file named after the class |
| Rust | one primary `struct`/`enum` and its `impl` blocks; each `trait` in its own file |
| Go | one primary type and its methods; file `snake_case.go` |

### File length: 200-500 lines

Design files to land in this range.

- **500 is the ceiling.** When a file approaches ~400 lines, plan the split by responsibility: extract a collaborator class, a strategy, or a value object. Never split arbitrarily (`part1`, `part2`).
- **200 is a design hint, not a quota.** A genuinely small class can be shorter; never pad it or merge unrelated classes to reach 200. But if most files are 20-50 lines, the design is probably over-fragmented into thin abstractions; consider whether some belong together as one cohesive class.
- Test files follow the same ceiling; split by behavior group when they grow.

### Feature-first directories

Keep the base architecture that was planned for the project (layers, packages, workspace layout). Inside it, group sub-features by feature, not by technical type, so everything about one feature lives together:

```
src/
  core/                # shared domain primitives, interfaces, errors
  features/
    billing/
      invoice.py
      invoice_repository.py
      invoice_service.py
      __init__.py
    auth/
      ...
  infrastructure/      # db, http, external adapters (if the base architecture has it)
tests/
  features/billing/test_invoice_service.py
```

Use the language's idiomatic layout as the outer shell:

- **Python**: `src/<package>/`, `tests/`, `pyproject.toml`
- **TypeScript**: `src/`, tests as `*.test.ts` beside the code or in `tests/`, per the project's choice
- **Rust**: `src/` with modules per feature (`src/billing/mod.rs` or `src/billing.rs`), unit tests in `#[cfg(test)]` modules, integration tests in `tests/`; workspace crates for large systems
- **Go**: `cmd/<app>/`, `internal/<feature>/`, `pkg/` only for truly public packages, tests as `*_test.go`

If the user or the project has specified a structure, that structure wins over these defaults.

## Code quality

### Naming

Follow the language's conventions exactly (PEP 8, Rust API guidelines, Effective Go, the TS/Java style in use). Beyond case style, names must say what the thing means:

- Classes and types are nouns that name a role: `InvoiceRepository`, `RetryPolicy`.
- Functions are verbs that say what they do: `calculate_total`, `fetchUser`.
- Booleans read as questions: `is_valid`, `has_expired`, `canRetry`.
- Avoid vague names (`Manager`, `Helper`, `Util`, `data`, `handle`, `tmp`) and unexplained abbreviations. If a good name is hard to find, the unit probably has more than one responsibility.

### OOP first

Use object-oriented design as the default:

- Encapsulate state; expose behavior, not fields.
- Prefer composition over inheritance; inherit only for a real is-a relationship.
- Depend on interfaces/traits/protocols, inject concrete implementations.
- Apply SOLID, especially single responsibility and dependency inversion.

Pure stateless logic can stay as functions when a class would add nothing; put such functions in a clearly named module.

### Fit data structures and patterns to the problem

Choose from the access pattern and the problem, not to show off. If no pattern fits, write a plain class.

| Need | Data structure |
|---|---|
| Lookup by key | hash map |
| Ordered keys, range queries | sorted map / B-tree |
| Uniqueness, membership | set |
| FIFO / work queue | deque / queue |
| Always take min/max next | heap / priority queue |
| Immutable record | frozen dataclass, record, struct with no setters |

| Problem | Pattern |
|---|---|
| Interchangeable algorithms or policies | Strategy |
| Object creation varies by config/type | Factory |
| Complex step-by-step construction | Builder |
| Persistence behind an interface | Repository |
| Wrap an external API or library | Adapter |
| Notify many listeners, decoupled | Observer / event bus |
| Behavior changes with lifecycle state | State |
| Queue, undo, or log operations | Command |
| Add behavior without changing a class | Decorator |

Keep time and memory complexity in mind; avoid O(n^2) where n can grow.

### Robust and effective functions

- Validate input at boundaries and fail fast with specific, descriptive errors.
- Never swallow errors silently; handle them or propagate them with context.
- Handle edge cases explicitly: empty, null/None, zero, boundaries, very large input, concurrent access when relevant.
- Release resources deterministically (context managers, RAII, `defer`, `try/finally`).
- Prefer pure functions and immutability; keep side effects at the edges.
- Keep functions short and at one level of abstraction; around 40 lines is a signal to extract.
- Do no obvious wasted work (repeated queries in loops, needless copies), but don't micro-optimize without a measurement.

### Comments

Concise and easy to understand:

- Explain *why* (intent, constraints, trade-offs), not *what* the code already says.
- Give each public class and function a short docstring: a one-line summary, plus params, returns and errors when they aren't obvious.
- No commented-out code; version control keeps history.
- A `TODO` carries enough context to act on.

### Imports

- Import only what is used, and import specific names rather than whole packages or wildcards.
- Prefer the standard library. Before adding a dependency, check its size, maintenance and whether a few lines of your own code would do; choose small, focused packages.
- No circular imports; if one appears, the module boundaries are wrong.
- Group and order imports per the language convention (std, third-party, local).

### Readability and maintainability

Code is read far more than written. Prefer the obvious solution over the clever one, keep consistent style (run the language's formatter and linter), avoid deep nesting with early returns, and remove dead code.

## Index files

Make source code easy to find, at two levels:

1. **Language entry files** expose each package's public API from one place: `__init__.py`, `index.ts`, `mod.rs` / `lib.rs`, a Go package's exported names. Keep them to re-exports only, no logic.
2. **`INDEX.md` at the repo root**, a code map grouped by feature:

```markdown
# Code Index

## billing
| File | Class / module | Responsibility |
|---|---|---|
| src/features/billing/invoice.py | Invoice | Invoice entity and totals |
| src/features/billing/invoice_service.py | InvoiceService | Create, issue, void invoices |
```

Update `INDEX.md` in the same change whenever a file is added, renamed, moved or deleted, so it never goes stale.

## Documentation

### docs/

Explain how things work, in detail but concisely. One file per topic, for example:

- `docs/architecture.md`: layers, modules, dependency direction
- `docs/features/<feature>.md`: what the feature does, how it works, key classes, edge cases
- `docs/configuration.md`, `docs/data-flow.md`, and decision records when useful

For each topic: purpose first, then how it works, then details. Use short paragraphs and lists. Where there is a real flow, sequence or structure, add a Mermaid diagram (it renders on GitHub and most viewers); skip diagrams where there is nothing to draw.

```mermaid
flowchart LR
  Client --> API --> InvoiceService --> InvoiceRepository --> DB[(Database)]
```

### README.md

Concise and top-down. Include only the sections that apply, in this order:

```markdown
# <Name>

<1-2 sentences: what this repo/app/service is and who it's for.>

## Features
- <feature>: <one line>

## Usage
1. <step>
2. <step>

## Prerequisites
- <runtime, tools, versions>

## Installation
1. <step>
2. <step>

## Documentation
Details in [docs/](docs/); code map in [INDEX.md](INDEX.md).

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md).

## License
<License> - see [LICENSE](LICENSE).
```

Add other procedure sections (configuration, deployment, troubleshooting) as step-by-step lists when needed; move anything long into `docs/` and link it.

### CONTRIBUTING.md

```markdown
# Contributing

## Development setup
1. <clone, install, env>

## Workflow
1. Branch from `main`: `feat/<name>`, `fix/<name>`.
2. Write a failing test first, then implement (TDD).
3. Run tests, formatter and linter before pushing.

## Code standards
- One class per file; files 200-500 lines, never over 500.
- Feature-first directories inside the base architecture.
- Naming per <language> conventions; names describe meaning.
- Concise comments that explain why; minimal imports.
- Update INDEX.md and docs/ with every structural change.

## Commands
| Task | Command |
|---|---|
| Test | <cmd> |
| Lint / format | <cmd> |

## Commits and pull requests
- Conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`.
- PR describes what and why, links issues, and passes CI.
```

## Working in an existing codebase

- Follow the structure and conventions the project already has; apply these standards to new and touched code.
- Don't mass-refactor unrelated files in the same change. If existing code badly violates these rules, note it and propose a separate refactor.
- Before a fix, write a test that reproduces the bug.

## Definition of done

- [ ] Tests were written first and the full suite passes.
- [ ] Each file holds one class, and no source file exceeds 500 lines. Check with, for example:
  `find src -type f \( -name '*.py' -o -name '*.ts' -o -name '*.rs' -o -name '*.go' \) -exec wc -l {} + | awk '$1 > 500'`
- [ ] Files sit in the feature-first structure within the base architecture.
- [ ] Names follow language conventions and describe meaning.
- [ ] No unused imports or unnecessary dependencies; formatter and linter are clean.
- [ ] Errors and edge cases are handled; nothing is swallowed silently.
- [ ] Entry files and `INDEX.md` are updated.
- [ ] `docs/`, `README.md` and `CONTRIBUTING.md` reflect the change.
