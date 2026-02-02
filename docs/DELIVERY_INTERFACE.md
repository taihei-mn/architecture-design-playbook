# DELIVERY_INTERFACE
## Interface Between Technical Leadership and Delivery Management

> This document defines the **interface between technical decision-making and delivery management**.
> It does not prescribe management methodology or tooling.
> Its purpose is to prevent ambiguity and conflict by making responsibilities and agreements explicit.

---

## 0. Positioning

- This document focuses on **interfaces**, not processes.
- It applies regardless of job title or organizational structure.
- It complements:
  - `DESIGN_SPEC.md` (design decisions)
  - `TECH_LEAD_GUIDE.md` (technical leadership)
  - `ENGINEERING_PLAYBOOK.md` (implementation discipline)

---

## 1. Responsibility boundaries

### 1.1 Technical leadership responsibilities
Technical leadership owns decisions related to:

- Architecture and system boundaries
- Technical risk identification and assessment
- Design integrity and consistency
- Non-functional requirement (NFR) feasibility and implementation approach
- Technical impact of design changes

### 1.2 Delivery management responsibilities
Delivery management owns decisions related to:

- Scope definition and prioritization
- Schedule and milestone commitments
- Resource allocation
- External commitments and communication
- Release timing decisions

### 1.3 Joint responsibility
The following areas require explicit agreement:

- Trade-offs between scope, schedule, and technical risk
- Handling of known technical debt
- Reprioritization due to risk or external changes
- Acceptance of non-functional trade-offs

---

## 2. Information exchange interface

### 2.1 Inputs from technical leadership
Technical leadership provides delivery management with:

- Identified technical risks and their impact
- Feasibility assessments for requested changes
- NFR compliance status and concerns
- Design change implications

### 2.2 Inputs from delivery management
Delivery management provides technical leadership with:

- Priority changes and scope adjustments
- Deadline constraints and external commitments
- Resource availability changes
- Release constraints and expectations

---

## 3. Design change and escalation triggers

Design or delivery escalation is required when:

- System boundaries or responsibilities must change
- Public APIs or external contracts are affected
- NFR targets are at risk or cannot be met
- External dependencies become unstable or unpredictable
- Workarounds introduce structural or long-term impact

In such cases:
- The change must be documented in `DESIGN_SPEC.md`
- The impact must be communicated before implementation proceeds

---

## 4. Decision records and traceability

- Architectural and design decisions are recorded in `DESIGN_SPEC.md`
- Trade-off decisions are summarized with rationale
- Delivery-impacting decisions reference corresponding design notes

The goal is to enable answering:
> “Why was this decision made?”  
> “What alternatives were considered?”

---

## 5. Alignment checkpoints

Recommended alignment points:

- Start of major phase or milestone
- Before accepting scope changes
- When technical risk status changes
- Before final release decisions

These checkpoints focus on **decision alignment**, not status reporting.

---

## 6. Conflict resolution principles

When conflicts arise:

1. Reframe the issue as a trade-off, not a disagreement
2. Reference documented drivers and constraints
3. Clarify which party owns the final decision
4. Record the outcome and rationale

Avoid:
- Implicit decisions made through silence
- Technical risks hidden to preserve schedule optics
- Delivery commitments made without technical validation

---

## 7. Done definition for interface integrity

The interface is functioning correctly when:

- Responsibilities are not ambiguous
- Technical risks are visible and acknowledged
- Trade-offs are explicitly agreed and documented
- Delivery decisions can be explained with technical context
- Design and delivery remain aligned over time
