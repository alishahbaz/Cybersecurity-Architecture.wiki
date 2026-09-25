# 🏠 Cybersecurity Architecture Wiki

This wiki explains the **role, mindset, tools, and domains** of a cybersecurity architect.

## One-minute version

- A cybersecurity architect starts with **stakeholders** and business needs.
- The architect creates a **blueprint / reference architecture**, not the final code or plumbing.
- Engineers and contractors implement the design.
- A normal IT architect asks: **“How does the system work?”**
- A cybersecurity architect also asks: **“How will the system fail?”**
- Security should be designed in early, not bolted on later.

## Main flow

```mermaid
flowchart LR
  S[Stakeholders] --> A[Architect]
  A --> BP[Blueprint / Reference Architecture]
  BP --> E[Engineers / Contractors]
  E --> SYS[Working system]
  A -->|Thinks about failure cases| SEC[Security controls]
  SEC --> BP
```

If your wiki does not render Mermaid, use this simple text diagram:

```text
Stakeholders
    |
    v
Architect
    |
    v
Blueprint / Reference Architecture
    |
    v
Engineers / Contractors
    |
    v
Working system
```

## Explore the wiki

- [README](README) — full overview
- [Foundations](Foundations) — security principles and CIA Triad
- [Role and Mindset](Role-and-Mindset)
- [Tools of the Trade](Tools-of-the-Trade)
- [NIST Framework](NIST-Cybersecurity-Framework)
- [Security Domains](Security-Domains)
- [Study Checklist](Study-Checklist)
