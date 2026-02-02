# DESIGN_BASIC
## Basic Design Document (Client / Stakeholder Alignment)

> Purpose: Align stakeholders on **scope, boundaries, structure, and NFR targets**.  
> Implementation details are intentionally excluded.

---

## 0. Positioning
- This document is for **alignment and approval**.
- Class-level design and implementation rules are in `DESIGN_DETAIL.md` / `ENGINEERING_PLAYBOOK.md`.
- NFR here states **targets and agreement**; implementation/verification details are expanded elsewhere.

---

## 1. Design Summary
### 1.1 Goal
- 

### 1.2 Failure (what we must avoid)
- Broad, cascading changes for routine updates
- Incidents where root cause cannot be identified quickly

### 1.3 Scope
**In Scope**
- 

**Out of Scope**
- 

---

## 2. Key Drivers (summary)
- Top priority:
- Constraints:
- NFR focus:

---

## 3. System Overview

### 3.1 Context Diagram (Required)
```mermaid
flowchart LR
    User[User]
    Operator[Operator]
    External[External Systems]
    System[Target System]

    User --> System
    Operator --> System
    System --> External
```

**Agreement points**
- System boundary / responsibilities
- External interfaces and ownership

### 3.2 Block Diagram (Required)
```mermaid
flowchart TB
    Entry[Entry / UI]
    UseCase[Use Cases]
    Domain[Domain / Rules]
    Adapter[Adapters / Infrastructure]

    Entry --> UseCase
    UseCase --> Domain
    UseCase --> Adapter
```

### 3.3 Representative Use Case Flow (One is enough)
```mermaid
sequenceDiagram
    participant U as User
    participant E as Entry
    participant UC as UseCase
    participant D as Domain
    participant A as Adapter

    U ->> E: Action
    E ->> UC: Input
    UC ->> D: Apply rules
    D -->> UC: Result
    UC ->> A: Persist / Integrate
    UC -->> E: Response
```

---

## 4. Functional Overview (Use Cases)
- 
- 

---

## 5. Extensibility Overview
- Expected growth:
- Why growth does not require modifying existing core logic:

---

## 6. Non-Functional Requirements (Alignment Table)

| Area | Target | Priority | Verification (high-level) |
|---|---|---|---|
| Performance | | | |
| Availability | | | |
| Observability | | | |
| Security | | | |

---

## 7. Acceptance Notes (Basic level)
- Scope/boundaries/structure agreed
- NFR targets agreed in measurable terms
- Next step: detailed design and implementation planning
