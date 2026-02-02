# TECH_LEAD_GUIDE
## Practical Guidance for Technical Leadership (Design → Implementation → Review)

> This document focuses on **technical leadership under various constraints**.  
> It is independent of job title, employment type, or organizational structure.

---

## 0. Positioning and scope

### 0.1 What this document is
- Guidance for leading **technical decisions and engineering quality**
- A companion to:
  - `DESIGN_SPEC.md` (design decisions)
  - `DESIGN_DETAIL.md` (implementation-ready design)
  - `ENGINEERING_PLAYBOOK.md` (daily rules)

### 0.2 What this document is not
- People management (1:1s, performance reviews, HR)
- Formal project management or staffing ownership
- Technology evangelism or pursuit of “perfect architecture”

---

## 1. Technical leadership responsibilities

A technical leader is responsible for:

1) **Decision integrity**
- Keep architectural and design decisions explicit and traceable.
- Ensure the team can answer “why is it built like this?” by referencing `DESIGN_SPEC.md`.

2) **Boundary integrity**
- Protect responsibilities and dependency directions.
- Prevent accidental coupling and erosion of defined boundaries.

3) **Quality and delivery discipline**
- Establish review discipline that avoids repeated design debates.
- Maintain predictable delivery through rules, tests, and contracts.

4) **Technical risk management**
- Identify and reduce technical risks early (performance, integration, observability, security).
- Validate uncertain assumptions with small, time-boxed experiments when necessary.

---

## 2. Operating model: deciding vs delegating

### 2.1 Decide vs delegate guideline

A sustainable default:

**Decide**
- Architecture drivers and boundary rules
- Extension points and public contracts
- Non-functional targets and verification approach

**Delegate**
- Internal implementation details within module boundaries
- Local refactors that do not affect public APIs
- Improvements that follow established rules

If work stays within boundaries and follows the playbook, it should be safe to delegate.

### 2.2 Avoiding over-control

Anti-patterns:
- The technical leader approves every micro-decision
- Reviews focus on personal coding style
- Design knowledge lives only in conversations

Countermeasures:
- Encode rules in `ENGINEERING_PLAYBOOK.md`
- Use PR templates consistently
- Escalate only boundary- or contract-level changes

---

## 3. Decision workflow

### 3.1 When design updates are required

Design documentation must be updated when changes affect:
- responsibilities or boundaries (SRP)
- dependency direction (DIP)
- extension points (OCP)
- public APIs or cross-module contracts
- external behavior (timeouts, retries, idempotency, error mapping)
- non-functional targets or verification methods

### 3.2 Minimal workflow

1) Record a short decision note in `DESIGN_SPEC.md`
2) Confirm alignment with impacted stakeholders
3) Implement according to the updated decision
4) Verify through tests, measurements, and observability

Rule of thumb:
- If a PR requires a long explanation, the design likely needs updating first.

---

## 4. Review discipline

### 4.1 Review priority order

1) Boundaries and dependencies  
2) Contracts and failure handling  
3) Non-functional impact  
4) Test coverage at the correct layer  
5) Naming and structure  
6) Code style and micro-optimizations  

### 4.2 What reviewers should avoid
- Rewriting code into personal preferences
- Introducing speculative abstractions
- Expanding scope during review

### 4.3 Practical review questions
- Is this consistent with architecture drivers?
- Did it introduce a new change reason into an existing component?
- Are extension points degrading into conditional logic?
- Are contract changes reflected in `DESIGN_DETAIL.md`?
- Does this affect agreed non-functional targets?

---

## 5. Meetings and artifacts

### 5.1 Lightweight cadence
- Regular, short alignment sessions for architecture and risk
- PR-based review using templates and rules
- Time-boxed experiments for unknowns

### 5.2 Artifacts that matter
- `DESIGN_SPEC.md` as the decision log
- `DESIGN_DETAIL.md` for public APIs, contracts, and failure modes
- `ENGINEERING_PLAYBOOK.md` for day-to-day discipline

---

## 6. Handling common conflict cases

### Case A: Pressure for quick workarounds
- Decide whether boundaries or contracts are violated.
- Either update design explicitly with constraints, or reject and propose a safer alternative.

### Case B: Calls for early abstraction
- Confirm at least two real implementations or a driver that requires abstraction.
- Otherwise, keep the implementation concrete and document growth expectations.

### Case C: Claims of over-engineering
- Map complexity back to architecture drivers.
- Remove complexity that does not serve an explicit driver.

---

## 7. Leading without formal authority

In environments where formal authority is limited:

- Clarify technical ownership early.
- Communicate decisions in terms of outcomes and risk reduction.
- Use shared artifacts (design docs, contracts, playbook) as alignment tools.
- Leave behind documentation that allows the system to be understood and evolved.

---

## 8. Done definition for technical leadership

Technical leadership is effective when:
- design decisions are discoverable and consistent
- reviews rarely reopen architecture debates
- the system remains change-friendly over time
- major risks are identified and addressed early
- stakeholders understand system boundaries and acceptance criteria
