# Security Domains

A cybersecurity architect operates across several domains. The lecture uses this path:

```text
User
  -> Endpoint device
  -> Network
  -> Application
  -> Database
```

Then it adds two more operational domains:

- Monitoring / SIEM
- Incident Response

## The seven domains

```mermaid
flowchart LR
  U[User] --> EP[Endpoint]
  EP --> NET[Network]
  NET --> APP[Application]
  APP --> DB[(Database)]

  U --> IAM[Identity and Access Management]
  EP --> ESEC[Endpoint Security]
  NET --> NSEC[Network Security]
  APP --> ASEC[Application Security]
  DB --> DATA[Data Protection]

  IAM --> SIEM[Monitoring / SIEM]
  ESEC --> SIEM
  NSEC --> SIEM
  ASEC --> SIEM
  DATA --> SIEM

  SIEM --> IR[Incident Response]
```

| Domain | Focus | Example question |
|---|---|---|
| Identity and Access Management | Make sure users are who they claim to be and have proper rights | Does the user have MFA? Are permissions least privilege? |
| Endpoint Security | Make sure devices are secure and trusted | Is the mobile device managed? Is EDR installed? |
| Network Security | Keep the network safe and limit attack movement | Are firewalls and segmentation in place? |
| Application Security | Prevent application compromise | Are inputs validated? Are patches applied? |
| Data Protection | Protect data at rest and in motion | Is sensitive data encrypted? Who can access it? |
| Monitoring / SIEM | Collect and analyze security telemetry | Are logs central? Do alerts trigger investigation? |
| Incident Response | Orchestrate response to problems | Who responds? How quickly? How do we contain it? |

## Why telemetry matters

Security controls produce signals. The architect needs to make sure those signals go somewhere useful.

```mermaid
flowchart LR
  Controls[Controls across user, endpoint, network, app, data] --> Telemetry[Security telemetry]
  Telemetry --> SIEM[SIEM / monitoring system]
  SIEM --> Alert[Alert or investigation]
  Alert --> IR[Incident response]
```

## Takeaway

A secure architecture is not just a list of controls. It is a connected operating model:

1. Prevent unauthorized access
2. Protect endpoints, network, applications, and data
3. Detect problems
4. Respond quickly
5. Recover and improve

## Related pages

- [Role and Mindset](Role-and-Mindset)
- [NIST Framework](NIST-Cybersecurity-Framework)
- [Study Checklist](Study-Checklist)
