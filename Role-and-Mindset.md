# Role and Mindset of a Cybersecurity Architect

The architect’s role starts with **stakeholders**.

Stakeholders are people who have a vested interest in getting the solution right. They provide inputs such as:

- What type of solution is needed
- Size and scope
- Budget or price range
- Business purpose
- Constraints and expectations

The architect turns those inputs into a **blueprint** or **reference architecture**.

## Building analogy

```mermaid
flowchart LR
  S[Stakeholders] --> A[Building architect]
  A --> BP[Blueprint]
  BP --> C[Contractors]
  C --> B[Building]
  A --> SEC[Security features]
  SEC --> C
```

### Security features in a building

The architect may add mitigations such as:

- Locks on doors
- Security cameras
- Alarm systems
- Smoke detectors
- Firewalls between units

In this context, a **firewall** is a physical barrier that slows the spread of fire.

| Building security | Purpose |
|---|---|
| Door locks | Prevent unauthorized entry |
| Cameras | Monitoring and deterrence |
| Alarms | Alert people to problems |
| Smoke detectors | Detect fire early |
| Fire barriers | Slow spread of fire |

## IT analogy

```mermaid
flowchart LR
  S[Stakeholders] --> A[IT architect]
  A --> RA[Reference architecture / overview diagrams]
  RA --> IA[IT architecture]
  IA --> E[Engineers]
  E --> SYS[Working system]
```

A simple IT architecture might look like this:

```mermaid
flowchart LR
  U[User] --> W[Workstation / Mobile device]
  W --> N[Network]
  N --> WS[Web server]
  WS --> AS[App server]
  AS --> DB[(Database)]
```

## Security architect mindset

A normal IT architect asks:

> **How will the system work?**

A cybersecurity architect first understands how the system works, then asks:

> **How will the system fail?**

```mermaid
flowchart TD
  U[User credentials] -->|Stolen?| MFA[MFA]
  W[Endpoint] -->|Virus / jailbreak?| MDM[MDM / EDR / AV]
  N[Network] -->|Attack spread?| FW[Network firewalls]
  D[Database] -->|Data exposure?| ENC[Encryption]
```

| Failure case | Possible mitigation |
|---|---|
| User password stolen | Multi-factor authentication |
| Workstation infected with a virus | Antivirus / endpoint detection and response |
| Mobile device jailbroken | Mobile device management |
| Attack moves across the network | Network firewalls and segmentation |
| Database exposed or compromised | Data encryption and access control |

## Key takeaway

Think of the architect as using a **whiteboard**, while engineers use a **keyboard**.

- Architect: big picture, high-level design, failure thinking
- Engineers: implementation details
- Security architect: ensures security is **baked in**, not bolted on

## Related pages

- [Foundations](Foundations)
- [Tools of the Trade](Tools-of-the-Trade)
- [Security Domains](Security-Domains)
