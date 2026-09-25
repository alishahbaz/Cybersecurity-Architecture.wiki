# Foundations

This page covers the concepts the lecture refers to from earlier videos:

- **Essential security principles**
- **CIA Triad**

The transcript does not list the exact “five principles and one never-do” from the earlier video, so this page keeps the concepts at the level the lecture references them.

## CIA Triad

The CIA Triad is a simple checklist for evaluating whether a cybersecurity architecture is sound.

```mermaid
flowchart LR
  A[Architecture] --> C{CIA checklist}
  C --> C1[Confidentiality]
  C --> I1[Integrity]
  C --> A1[Availability]
```

| Principle | Simple question | Example |
|---|---|---|
| Confidentiality | Is data protected from unauthorized viewing? | Encryption, access control |
| Integrity | Is data and system behavior trustworthy? | Validation, hashing, change control |
| Availability | Can authorized users access what they need? | Redundancy, capacity, recovery |

## How it is used in this lecture

A cybersecurity architect uses:

1. Security principles
2. The CIA Triad
3. Frameworks such as NIST CSF
4. Architecture diagrams

to review and improve the design.

## Related pages

- [Role and Mindset](Role-and-Mindset)
- [Tools of the Trade](Tools-of-the-Trade)
- [NIST Framework](NIST-Cybersecurity-Framework)
- [Security Domains](Security-Domains)
