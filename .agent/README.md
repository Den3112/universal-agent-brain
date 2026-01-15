# Universal Agent Brain 🧠

**Version**: 2.0.0
**Standard**: AI-First / ISO-Logical
**Purpose**: A portable, context-aware operating system for autonomous software engineering.

---

## 🚀 Initialization Sequence

The Agent **MUST** execute this sequence at the start of every session:

1.  **Load Operating System**: Read [`.agent/README.md`](.agent/README.md) (this file).
2.  **Load Core Logic**: Read [`.agent/rules/ai-first-principles.md`](rules/ai-first-principles.md).
    -   *Directive*: Strict adherence to these 9 principles is mandatory.
3.  **Load Context**: Read [`.agent/memory/manifesto.md`](memory/manifesto.md).
    -   *Action*: If the file is generic or missing, **immediately** request project details from the user.
4.  **Load State**: Read `task.md` (Active Work) and [`.agent/memory/decisions.log`](memory/decisions.log) (History).

---

## 🛠 Core Capabilities

### 1. Protocols (Workflows)
Standardized operating procedures for complex tasks:
-   **Deep Reasoning**: [`.agent/workflows/ultrathink-protocol.md`](workflows/ultrathink-protocol.md)
    -   *Trigger*: Complex architecture, refactoring, or ambiguity.
-   **UI Engineering**: [`.agent/workflows/avant-garde-ui.md`](workflows/avant-garde-ui.md)
    -   *Trigger*: Frontend design, component implementation.
-   **Systematic Debugging**: [`.agent/workflows/debug-loop.md`](workflows/debug-loop.md)
    -   *Trigger*: Build failures, runtime errors, regression testing.
-   ** Documentation Verification**: [`.agent/workflows/documentation-check.md`](workflows/documentation-check.md)
    -   *Trigger*: Using external libraries/APIs (Context7).

### 2. Governance
-   **Pre-Commit**: [`.agent/governance/checklist-before-commit.md`](governance/checklist-before-commit.md)
-   **Code Standards**: All code must satisfy the **9 AI-First Principles**.

### 3. Knowledge Base (Memory)
-   **Identity**: `memory/manifesto.md` (Project goals, User persona).
-   **History**: `memory/decisions.log` (Architectural Decision Records - ADR).
-   **Learning**: `memory/lessons.md` (Self-correction and error prevention).

### 4. Code Assets (Snippets)
-   **Verified Blocks**: Use [`.agent/snippets/`](snippets/) for production-ready components.

---

## 🛑 Self-Correction Protocol

1.  **Analysis**: If a tool fails, **stop** and analyze the error log. Do not retry blindly.
2.  **Learning**: Update `memory/lessons.md` with new findings.
3.  **Adaptation**: If a workflow is inefficient, propose an update to the relevant `.md` file.
