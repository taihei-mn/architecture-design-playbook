# ARCHITECTURE_GUIDE
## Rationale and Operating Principles for the Documentation Set

## 0. Purpose
This document captures the **rationale, decision criteria, and operating principles** behind the documentation set.

- It is **project-agnostic** (no project-specific details).
- It explains **why the templates are structured the way they are**.
- It is the stable reference for future maintenance.

> `DESIGN_SPEC.md` records **what was decided for a project**.  
> `ARCHITECTURE_GUIDE.md` explains **why we decide that way**.

---

## 1. Position on architecture/design
### 1.1 What “design” is
Design is not “finding the one correct solution.”  
Design is **placing constraints** to reduce the cost of future change.

### 1.2 What “failure” looks like
Architecture/design fails when:
- Changes require broad edits across unrelated parts.
- During change, it is unclear *where to modify* and *who owns the change*.
- Decisions cannot be explained or reconstructed later.

This documentation set exists to prevent those failure modes.

---

## 2. Why Architecture Drivers are first
### 2.1 Definition
**Architecture Drivers** are the small set of constraints that most strongly determine the architecture.

- Not the full requirements list
- Not a list of principles
- The *few axes* that decide trade-offs

### 2.2 Why place them at the top
Most architectural questions reduce to:
- Why abstract here?
- Why hard-code there?
- Why prioritize performance over simplicity?

A stable answer is:
> “Because this driver is prioritized.”

Drivers written first:
- reduce design drift,
- prevent over/under-engineering,
- accelerate stakeholder alignment.

### 2.3 What to include / exclude
Include:
- 1–3 top drivers
- hard technical constraints
- must-have non-functional drivers
- explicit “won’t do” items

Exclude:
- code-level rules (these belong in the playbook)
- full class breakdown (belongs in detail design)

---

## 3. Why decisions live in a single source of truth
Separating “basic” vs “detail” as phases often causes:
- broken traceability (“why is this like that?”),
- arguments about document ownership,
- mismatch between checklist and outputs.

Instead:
- Maintain a **single decision source** (`DESIGN_SPEC.md`).
- Produce **audience-specific derivatives**:
  - `DESIGN_BASIC.md` for alignment
  - `DESIGN_DETAIL.md` for implementation

---

## 4. Boundary design (SRP) interpretation
Boundaries are defined by **change reason**:
- who changes it,
- why it changes,
- whether changes happen together.

Avoid splitting purely by functions/methods if the change reason is shared.  
Avoid premature splitting driven by speculation.

---

## 5. Dependency and abstraction as investment decisions
Abstraction has cost:
- increases cognitive overhead,
- can reduce readability,
- can slow delivery.

Operating rule:
- Prefer concrete implementations until there are **two real implementations** or a **clear driver** demands abstraction earlier.

---

## 6. Why naming rules are part of engineering discipline
Names communicate responsibility and boundaries.
Ambiguous naming results in ambiguous design.
Therefore naming is enforced via:
- `ENGINEERING_PLAYBOOK.md` rules,
- PR template checks.

---

## 7. Test strategy rationale
- Prefer fast, stable tests near the core logic.
- Keep E2E minimal and focused on critical journeys.
- Use contract tests at boundaries to stabilize integration points.

---

## 8. How to use this documentation set
- **Personal/solo**: write `DESIGN_SPEC` early and rough, refine as needed.
- **Team**: review against `DESIGN_SPEC`; enforce via the playbook.
- **Client-facing**: submit `DESIGN_BASIC`; share excerpts of `DESIGN_SPEC` only when needed.

---

## Case Study

The following document shows how the principles described
in this guide are applied to a real, publicly available output.

- [Portfolio Site Design](PORTFOLIO_SITE_AS_CASE_STUDY.md)

---

## 9. Update policy
- This guide changes rarely.
- Update only when the operating method changes.
- Do not put project-specific content here.
