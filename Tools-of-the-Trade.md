# Tools of the Trade

Architects use diagrams as a common language. These diagrams help stakeholders, engineers, and security architects understand the system at different levels of detail.

## 1. Business context diagram

A business context diagram shows high-level relationships between business entities.

Example from the lecture:

```mermaid
flowchart LR
  B[Builder] --> M[Marketing team]
  M --> Buyer[Buyer]
  B --> T[Tradesmen]
  T --> Building[Building]
  Buyer --> Building
```

This is a **line-of-business view**. It does not show technical details.

## 2. System context diagram

A system context diagram breaks the business view into supporting systems.

Example:

```mermaid
flowchart TD
  GUI[Graphical user interface] --> PM[Project management system]
  GUI --> FIN[Finance system]
  GUI --> BL[Blueprints]
  GUI --> PER[Permitting system]
  PM --> BL
  PM --> PER
  FIN --> PM
```

This shows how an IT environment might support the business model.

## 3. Architecture overview diagram

An architecture overview diagram goes deeper into major technical components.

Example:

```mermaid
flowchart TD
  PM[Project management] --> S[Scheduler]
  S --> DB[(Project database)]
  S --> AL[Alerts for over budget or behind schedule]
  DB --> S
```

Each diagram is a **further decomposition**:

```text
Business context
    |
    v
System context
    |
    v
Architecture overview
```

## Why diagrams matter

- They are the architect’s common language.
- Engineers can understand what needs to be built.
- Security architects can see where controls should be placed.
- Stakeholders can understand the big picture.

## Security architecture practice

The security architect should:

1. Understand the normal architecture.
2. Think about failure cases.
3. Apply security principles.
4. Apply the CIA Triad.
5. Apply frameworks such as NIST CSF.
6. Place mitigations across the architecture.

## Best practice: involve security early

```mermaid
flowchart LR
  R[Requirements] --> RA[Risk analysis]
  RA --> SP[Security policy]
  SP --> SA[Secure architecture]
  SA --> IM[Implementation]
  IM --> OPS[Operations and monitoring]
```

```text
Best practice:
Requirements -> Risk analysis -> Security policy -> Secure architecture -> Implementation

Weaker practice:
Architecture done -> “Make it secure”
```

## Related pages

- [Foundations](Foundations)
- [NIST Framework](NIST-Cybersecurity-Framework)
- [Security Domains](Security-Domains)
- [Study Checklist](Study-Checklist)
