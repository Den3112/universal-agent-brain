# AI-First Engineering Principles

**Objective**: Optimize codebase for Large Language Model (LLM) reasoning, regeneration, and maintenance.
**Priority**: Predictability > Aesthetics.
**Standard**: Code must be deterministic, explicit, and robust.

---

## 1. Structural Predictability
-   **Standard Layout**: Maintain a consistent directory structure across the project.
-   **Feature grouping**: Colocate related files (styles, logic, tests) by feature, not by technical layer.
-   **Composition**: Utilize framework-native composition patterns (Layouts, Providers). Avoid custom architectural meta-frameworks.

## 2. Low-Coupling Architecture
-   **Flat Hierarchy**: Avoid excessive directory nesting.
-   **Independence**: Ensure modules can be regenerated individually without complex dependency chains.
-   **Explicit Logic**: Avoid metaprogramming, dynamic imports, or "magic" behavior that obscures control flow.

## 3. Modular Functionality
-   **Linear Control Flow**: Minimize branching and cyclomatic complexity.
-   **Context-Fit**: Functions should fit comfortably within a standard token window.
-   **No Hidden State**: Avoid global variables. Pass dependencies explicitly via arguments.

## 4. Semantic Clarity
-   **Descriptive Naming**: Variable names must explain their purpose (e.g., `isUserAuthenticated` vs `auth`).
-   **Strategic Commenting**: Comment *why*, not *what*. Document invariants and edge cases.

## 5. Observability
-   **Structured Logging**: Implement detailed logging at system boundaries and critical paths.
-   **Explicit Errors**: Fail fast and loudly. Provide actionable error messages.

## 6. Regenerability
-   **Idempotency**: Scripts and subroutines should be safe to run multiple times.
-   **Declarative Config**: Prefer JSON/YAML configuration over code-based settings.

## 7. Platform Alignment
-   **Native APIs**: Leverage platform standards (Web APIs, Framework Utils) directly.
-   **No Wrappers**: Avoid creating "convenience" wrappers around standard libraries unless functionally required.

## 8. Refactoring Protocol
-   **Full-File Rewrite**: When modifying logic, prefer rewriting the implementation block to ensure coherence.
-   **Consistency**: Adhere strictly to established patterns in `snippets/` and `governance/`.

## 9. Quality Assurance
-   **Determinism**: Code behavior must be reproducible.
-   **observable Testing**: Tests should verify outcomes, not internal state.
