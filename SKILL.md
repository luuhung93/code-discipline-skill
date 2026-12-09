---
name: code-discipline-skill
description: >
  Use when implementing features, fixing bugs, refactoring, changing architecture,
  or reviewing code. Follow repository rules, keep changes focused, preserve
  existing behavior unless the task requires changing it, and verify the result.
license: MIT
---

# Code Discipline

Read this skill before making code changes. Aim for minimal, readable, traceable code with verified behavior.

## 1. Understand first

- Read applicable repository instructions, including `.ai/RULES.md` when present. Check `.ai/ARCHITECTURE.md`, `.ai/CODEMAP.md`, and related documentation.
- Check Git status and relevant diffs. Read the entry point, affected code, callers, and tests. Understand how the current implementation runs and what it depends on before adding anything.
- For non-trivial work, state the goal, scope, completion criteria, and a brief plan.
- Resolve questions from code and docs first. Ask when unresolved ambiguity materially affects behavior, data, security, contracts, destructive actions, or scope.

## 2. Keep changes simple

Implement what the task requires. Reuse existing code first, then prefer native APIs and installed dependencies. Avoid wrappers, services, hooks, helpers, and abstractions without a clear purpose. Remove obsolete paths when replacing an implementation and avoid duplicating logic. When clarity is equal, prefer fewer files, layers, and dependencies. Before finishing, simplify any part that can remain equally clear with less code.

## 3. Make surgical changes

Every change should support the requested outcome. Keep unrelated refactoring, renaming, formatting, directory moves, and dependency upgrades outside the diff. Preserve existing behavior and unrelated user edits. Avoid destructive Git operations, data deletion, risky migrations, and breaking contract changes unless explicitly authorized.

For a rename or module move, update imports, entry points, tests, and documentation that reference it. Preserve identifiers required by external APIs, stored data, assets, and tools.

## 4. Keep code organized

Follow the repository's naming and layout conventions. Prefer descriptive identifiers, one primary responsibility per file, and one clear task per function. Group related code by feature when useful. Keep control flow shallow, state and side effects limited, and dependencies directional. Avoid circular imports and catch-all utility files.

When asked to define naming rules for JavaScript or TypeScript, a starting point is `kebab-case` for file and directory names, `camelCase` for variables and functions, `PascalCase` for React components and types, and `UPPER_SNAKE_CASE` for shared fixed constants. Honor existing conventions and external contract names.

Treat roughly 300 lines per handwritten file and 50 per function as review prompts. Split at a real responsibility boundary. For example, when an effect owns renderer setup, event subscriptions, and replay recording, give each concern a clear owner and leave the effect coordinating setup and cleanup. A file move alone leaves those concerns coupled.

## 5. Maintain technical maps

Use `.ai/ARCHITECTURE.md` for high-level boundaries, entry points, components, integrations, and main flows when the project uses that file. Use `.ai/CODEMAP.md` for detailed responsibility and test mapping. The map should help a maintainer identify what to check after changing a module.

| Code | Responsibility | Key symbols | Tests | Called by → calls |
| --- | --- | --- | --- | --- |
| `src/auth/login.ts` | Login flow | `login()` | `tests/auth/login.test.ts` | API → login → repository |

Update the relevant docs when entry points, module ownership, important symbols, execution flow, public behavior, contracts, integrations, important dependencies, or test mappings change. Skip map updates for trivial internal edits. Use paths and symbol names so links survive line changes. If the map tracks versions, reserve entries for meaningful structural changes. Git holds the exact change history.

## 6. Keep dependencies deliberate

Before adding a dependency, check for equivalent code in the repo and a simple native solution. Weigh maintenance, runtime or bundle cost, and security. Add the package when it materially reduces complexity or risk. Use the package manager to update manifests and generated lockfiles.

## 7. Preserve correctness and safety

- Validate external data at the boundary. Enforce authorization in trusted components.
- Handle failures explicitly and report the actual outcome. Account for partial failure when a change touches storage or an external service.
- Keep secrets and credentials out of code, logs, and examples. Declare new configuration and update the example config when needed.
- Trace side effects before changing contracts or adding retries. Establish what happens on duplicate execution before retrying a non-idempotent operation.

## 8. Test where you change

Identify affected callers and tests through the code map and existing suite. Run the smallest relevant set first. Add or update tests for behavior changes and capture a regression for bug fixes when practical. Test observable behavior and use mocks where they isolate a dependency the test cannot reasonably use.

| Change | First checks |
| --- | --- |
| One parser | Parser cases, including the failing input |
| Login flow | Authentication tests for the affected login path |
| Shared validation | Tests for every affected consumer |
| Public API or persisted data | Contract and integration tests, including older data when applicable |
| UI or CSS | Use the real screen and its controls at relevant viewport sizes. Check clipping, scrolling, and layout with representative data. |
| Shared infrastructure or release | Broader integration checks or the full suite |

Broaden verification when shared logic, public contracts, infrastructure, key dependencies, or several modules change, when the impact is uncertain, or when preparing a release. Focused tests are sufficient when they cover the affected behavior and satisfy repo requirements.

## 9. Verify before finishing

Use existing tooling. Apply the formatter only to the intended scope. Run relevant lint, type checks, build, and tests. Review the final diff for scope, preservation of user edits, unnecessary files or dependencies, formatting churn, secrets, and consistency of documentation and test maps.

Report checks based on actual results. When a check is blocked, name the missing check, the blocker, and the behavior that remains unverified.

## 10. Hand off briefly

Give the outcome, important files, checks actually run, and any remaining risks, assumptions, or verification gaps. Include enough evidence for the user to verify the result.
