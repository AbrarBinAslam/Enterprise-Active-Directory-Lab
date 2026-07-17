<div align="center">

# Enterprise Active Directory Lab

### Understanding Enterprise Active Directory from Administration to Attack Detection

A practical, enterprise-focused guide to Active Directory architecture, authentication, administration, and attack detection.

![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-blue)
![Focus](https://img.shields.io/badge/Focus-Enterprise%20Identity%20Security-informational)
![Hands--on](https://img.shields.io/badge/Hands--on%20Labs-Yes-success)
![Interview Prep](https://img.shields.io/badge/Interview%20Preparation-Yes-success)
![Updated](https://img.shields.io/badge/Updated-July%202026-lightgrey)

</div>

---

## Navigation

[Introduction](#introduction) ·
[Learning Objectives](#learning-objectives) ·
[Skills Covered](#skills-covered) ·
[Repository Structure](#repository-structure) ·
[Learning Roadmap](#learning-roadmap) ·
[Labs](#labs) ·
[Documentation](#documentation) ·
[Interview Preparation](#interview-preparation) ·
[References](#references) ·
[Related Repositories](#related-repositories) ·
[Author](#author)

---

## Introduction

Microsoft Active Directory (AD) is the identity backbone of countless enterprise environments. It provides centralized authentication, authorization, and identity management for users, computers, servers, and applications across an organization.

Whether you're pursuing a career in Identity & Access Management (IAM), Security Operations (SOC), Blue Team, Incident Response, or System Administration, understanding Active Directory is essential. It is one of the most frequently targeted technologies during enterprise cyberattacks, because compromising identity often leads to full control of an organization's infrastructure.

This repository teaches Active Directory from first principles, explains how it operates inside real enterprise environments, demonstrates how attackers abuse common misconfigurations, and explores the defensive strategies security teams use to protect enterprise identities.

### Why This Matters

Nearly every large organization relies on Active Directory — healthcare, banking, government, manufacturing, retail, universities, and cloud-hybrid environments all depend on it as their identity backbone.

Enterprise IAM teams use it to manage user accounts, service accounts, computer accounts, group memberships, password policies, privileged accounts, access reviews, and the full Joiner-Mover-Leaver (JML) lifecycle. Without Active Directory, enterprise identity management becomes significantly more difficult to operate at scale.

### Core Concepts

**What is Active Directory?**

Active Directory is Microsoft's directory service — effectively the organization's identity database. It stores users, computers, groups, printers, servers, security policies, and organizational structure. Instead of every application managing users independently, applications trust Active Directory for authentication.

**Domain**

A Domain is a security boundary (e.g., `company.com`). Employees, servers, workstations, security groups, and organizational units all belong to the domain.

**Domain Controller (DC)**

The server responsible for authenticating users, storing the AD database, enforcing policies, replicating changes, and processing logons. Without Domain Controllers, enterprise authentication stops functioning — large enterprises deploy multiple DCs for redundancy.

**Forest**

The highest-level AD container, capable of holding multiple domains:

```
Forest
├── company.com
├── europe.company.com
└── asia.company.com
```

A Forest shares a common schema, Global Catalog, and trust relationships across its domains.

**Organizational Units (OU)**

OUs organize resources for easier administration, policy inheritance, and delegated administration:

```
Company
├── HR
├── Finance
├── IT
├── Sales
└── Contractors
```

**Users, Groups, and Computers**

Every employee receives a username, password, Security Identifier (SID), group memberships, and permissions. Groups simplify permission management by following Role-Based Access Control (RBAC) — a user is added to a security group, and the group is assigned folder or resource permissions, rather than assigning permissions per user. Every domain-joined computer (workstation, server, laptop) also has its own identity and authenticates to the domain.

**Group Policy (GPO)**

Group Policy automatically configures systems at scale — password policy, screen lock, firewall rules, USB restrictions, software deployment, Windows Update, and security settings. Large enterprises may manage thousands of devices through GPO alone.

**Authentication: Kerberos, LDAP, and NTLM**

Active Directory primarily uses **Kerberos** for modern authentication, with **LDAP** for directory queries and **NTLM** retained only for legacy compatibility.

```mermaid
flowchart LR
    A[User Logon] --> B[Domain Controller]
    B --> C[Ticket Granting Ticket - TGT]
    C --> D[Service Ticket]
    D --> E[Application Access]
```

Kerberos avoids repeatedly transmitting passwords across the network by exchanging tickets instead. **LDAP** (Lightweight Directory Access Protocol) is what applications use to search users, validate identities, retrieve group membership, and query directory information — most enterprise applications integrate with AD through LDAP.

### Enterprise Perspective

Active Directory supports HR onboarding, employee offboarding, password resets, MFA integration, identity governance, Privileged Access Management, file permissions, email authentication, VPN authentication, remote desktop access, and certificate services. It is the backbone of enterprise identity — nearly every other identity or security tool in an organization ultimately trusts or synchronizes with it.

---

## Learning Objectives

After completing this repository, you should be able to:

- Explain what Active Directory is and why it remains central to enterprise identity.
- Understand how enterprise authentication works end to end.
- Identify core AD components: domains, forests, domain controllers, and OUs.
- Understand organizational units and administrative delegation.
- Explain Group Policy fundamentals.
- Understand authentication using Kerberos.
- Explain LDAP and its role in application integration.
- Understand privilege levels and tiered administration.
- Recognize common AD attack paths.
- Describe enterprise security best practices for AD.
- Discuss Active Directory confidently during interviews.

---

## Skills Covered

| Domain | Skills |
|---|---|
| AD Architecture | Domains, forests, domain controllers, OUs, schema, Global Catalog |
| Identity Objects | Users, computers, groups, service accounts, SIDs |
| Authentication Protocols | Kerberos ticketing (TGT/service tickets), LDAP, NTLM (legacy) |
| Policy & Administration | Group Policy Objects (GPO), delegation, tiered administration |
| Attack Techniques | Password spraying, Kerberoasting, Pass-the-Hash, Golden/Silver Ticket, LDAP enumeration, privilege escalation |
| Defense & Governance | Least Privilege, MFA, LAPS, PAM, secure delegation, administrative workstations |
| Enterprise Tooling Awareness | Microsoft Sentinel, Splunk, QRadar, Sumo Logic, Exabeam, Microsoft Entra ID, SailPoint, CyberArk |
| Professional Readiness | Hands-on domain build, interview-style Q&A across skill levels |

---

## Repository Structure

Single-file repository — all content, documentation, and the lab live in this README.

---

## Learning Roadmap

This repository is the second stage of the Haris Trust Enterprise Identity Security Portfolio, building directly on the attack concepts introduced in Identity Attack Lab.

```mermaid
flowchart TD
    A[Identity Attack Lab — Complete] --> B[Enterprise Active Directory Lab — Current]
    B --> C[Microsoft Entra ID Security Lab — Next]
    C --> D[Identity Governance and Administration]
    D --> E[Privileged Access Management Lab]
    E --> F[Zero Trust Architecture]
```

Full descriptions and status for each stage are listed in [Related Repositories](#related-repositories).

---

## Labs

### Lab 1 — Build and Administer an Active Directory Domain

**Objective**

Explore Active Directory administration hands-on using a Windows Server lab environment.

**Tasks**

1. Install Active Directory Domain Services (AD DS).
2. Promote a server to Domain Controller.
3. Create a new domain.
4. Create Organizational Units.
5. Create users.
6. Create groups.
7. Add users to groups.
8. Join a Windows client to the domain.
9. Apply a password policy.
10. Configure a Group Policy Object.
11. Test authentication from the joined client.
12. Review Event Viewer logs for the authentication events generated.

**Expected Outcome**

A working understanding of the complete lifecycle of identity creation and management inside Active Directory — from provisioning a domain through to reviewing the authentication events it produces, which is the same lifecycle referenced throughout the [Documentation](#documentation) section below.

---

## Documentation

### Detection & Defense

**Common Attacks**

Attackers commonly target Active Directory through:

- Password spraying
- Kerberoasting
- Pass-the-Hash
- Golden Ticket
- Silver Ticket
- LDAP enumeration
- Privilege escalation
- Misconfigured Group Policy
- Weak or excessive delegation
- Stale privileged accounts

> For a detailed breakdown of password spraying, Kerberoasting, Pass-the-Hash, and Golden/Silver Ticket mechanics, see the companion repository [Identity Attack Lab](#related-repositories).

**Defensive Controls**

Organizations should implement Least Privilege, Multi-Factor Authentication, Tiered Administration, Privileged Access Management, strong password policy, LAPS (Local Administrator Password Solution), continuous monitoring, regular auditing, secure delegation, and dedicated administrative workstations.

**Monitoring**

```mermaid
flowchart LR
    A[Authentication / Directory Event] --> B{Anomalous?}
    B -->|Yes| C[SIEM Correlation]
    C --> D[Alert and Investigation]
    D --> E[Response: Disable, Reset, or Isolate]
    B -->|No| F[Standard Access Granted]
```

Security teams monitor account lockouts, failed logins, new administrator accounts, group membership changes, service account misuse, password resets, GPO modifications, privilege escalation attempts, and Kerberos authentication failures. Enterprise SIEM platforms — Microsoft Sentinel, Splunk, QRadar, Sumo Logic, and Exabeam — correlate these directory and authentication events into prioritized incidents.

### From the Field

In enterprise environments, Active Directory is rarely managed in isolation. Identity teams commonly work alongside Microsoft Entra ID, SailPoint, CyberArk, Delinea, ServiceNow, Microsoft Defender, Sentinel, Exchange, SCCM, and Intune.

A typical Joiner-Mover-Leaver (JML) process involves creating identities in Active Directory, assigning groups based on job role, synchronizing identities to Microsoft Entra ID, provisioning application access through IAM platforms, and enforcing security policies using Group Policy and privileged access controls. Understanding these integrations is critical for modern Identity Security professionals.

### Key Takeaways

- Active Directory is the backbone of enterprise identity.
- Every user, computer, and group has an identity.
- Authentication is primarily handled using Kerberos.
- LDAP enables directory queries and application integration.
- Group Policy enforces security at scale.
- Least Privilege reduces attack surface.
- Attackers frequently target Active Directory to gain privileged access.
- Defenders rely on monitoring, auditing, and strong identity governance to secure enterprise environments.

---

## Interview Preparation

### Beginner

- What is Active Directory? *(see [What is Active Directory?](#core-concepts))*
- What is a Domain Controller? *(see [Core Concepts](#core-concepts))*
- What is the difference between a Domain and a Forest? *(see [Core Concepts](#core-concepts))*
- What is LDAP?
- What are Organizational Units?

### Intermediate

- Explain Kerberos authentication end to end. *(see [Core Concepts](#core-concepts))*
- What is a Group Policy Object, and how is it applied?
- What is the difference between a Security Group and a Distribution Group?
- What is a service account, and why is it a common attack target? *(see [Common Attacks](#detection--defense))*
- Explain password spraying. *(see [Common Attacks](#detection--defense))*

### Enterprise

- Why is Least Privilege important in an AD environment? *(see [Defensive Controls](#detection--defense))*
- What logs would you monitor after a suspected AD compromise? *(see [Monitoring](#detection--defense))*
- How does tiered administration reduce the blast radius of a compromised credential?
- How does Active Directory integrate with Microsoft Entra ID in a hybrid identity model? *(see [From the Field](#documentation))*
- How would you detect Kerberoasting or a Golden Ticket attack in a SIEM?

---

## References

- Microsoft Learn
- Windows Server Documentation
- MITRE ATT&CK
- Microsoft Security Baselines
- Microsoft Active Directory Documentation

---

## Related Repositories

| Repository | Description | Status |
|---|---|---|
| Identity Attack Lab | Identity attack fundamentals and enterprise defense | Complete |
| Enterprise Active Directory Lab | Active Directory architecture, administration, and attack detection (this repository) | Current |
| Microsoft Entra ID Security Lab | Cloud identity, Conditional Access, hybrid identity security | Next |
| Identity Governance and Administration | JML, access reviews, SoD, entitlement management | Planned |
| Privileged Access Management Lab | PAM architecture, JIT/JEA, credential vaulting | Planned |
| Zero Trust Architecture | Zero Trust principles applied across identity, device, and network | Planned |

---

## Author

<div align="center">

**Haris Trust**
*Guarding Digital Trust.*

Enterprise Identity Security Portfolio

</div>

