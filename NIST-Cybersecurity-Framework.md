# NIST Cybersecurity Framework

The **NIST Cybersecurity Framework** is a structured checklist that helps architects design and evaluate secure systems.

The lecture compares it to **building codes**. A building architect follows codes; a cybersecurity architect uses frameworks to make sure important security activities are covered.

## Core functions

```mermaid
flowchart LR
  ID[Identify] --> PR[Protect]
  PR --> DE[Detect]
  DE --> RE[Respond]
  RE --> RC[Recover]
  RC -.->|lessons learned| ID
```

| Function | What it means | Examples |
|---|---|---|
| Identify | Know what users, data, assets, and risks exist | Asset inventory, user roles, data classification |
| Protect | Put safeguards in place | Encryption, access control, MFA, segmentation |
| Detect | Find problems and suspicious activity | Monitoring, alerts, SIEM, log analysis |
| Respond | Act when a problem is detected | Incident response, containment, communication |
| Recover | Restore normal operations | Backup restore, recovery procedures, lessons learned |

## How to use it as an architect

Use the framework as a design checklist:

```text
For each major system component:
1. What users, data, and assets are involved? -> Identify
2. What protects them? -> Protect
3. How will we notice a problem? -> Detect
4. What happens when a problem is found? -> Respond
5. How do we restore normal operation? -> Recover
```

## Mapping NIST CSF to a simple IT architecture

```mermaid
flowchart LR
  U[User] --> EP[Endpoint]
  EP --> NET[Network]
  NET --> APP[Application]
  APP --> DB[(Database)]

  U --> ID1[Identify users and data]
  U --> PR1[MFA and access control]
  EP --> PR2[MDM / EDR / AV]
  NET --> PR3[Firewalls / segmentation]
  DB --> PR4[Encryption / access control]

  ID1 --> DE1[Detect with SIEM and monitoring]
  PR1 --> DE1
  PR2 --> DE1
  PR3 --> DE1
  PR4 --> DE1

  DE1 --> RE1[Respond to incidents]
  RE1 --> RC1[Recover systems]
```

## Important note

A framework is not a replacement for architecture. It helps ensure the architecture covers:

- Confidentiality
- Integrity
- Availability
- Operational security
- Recovery and response

## Related pages

- [Foundations](Foundations)
- [Tools of the Trade](Tools-of-the-Trade)
- [Security Domains](Security-Domains)
