# Enterprise Active Directory Lab

### Understanding Enterprise Active Directory from Administration to Attack Detection

---

<p align="center">

# Haris Trust

### *Guarding Digital Trust.*

**Enterprise Identity Security Portfolio**

</p>

---

## Repository Information

| Category | Details |
|----------|---------|
| Level | Beginner → Intermediate |
| Reading Time | 30–45 Minutes |
| Hands-on Lab | Yes |
| Enterprise Focus | Yes |
| Interview Preparation | Yes |

---

## Introduction

Microsoft Active Directory (AD) is the identity backbone of countless enterprise environments. It provides centralized authentication, authorization, and identity management for users, computers, servers, and applications across an organization.

Whether you're pursuing a career in Identity & Access Management (IAM), Security Operations (SOC), Blue Team, Incident Response, or System Administration, understanding Active Directory is essential. It is one of the most frequently targeted technologies during enterprise cyberattacks because compromising identity often leads to full control of an organization's infrastructure.

This repository teaches Active Directory from first principles, explains how it operates inside real enterprise environments, demonstrates how attackers abuse common misconfigurations, and explores the defensive strategies security teams use to protect enterprise identities. By the end, you'll understand not only how Active Directory works, but why it remains one of the most critical technologies in modern cybersecurity.

---

# Learning Objectives

After completing this repository, you should be able to:

- Explain what Active Directory is
- Understand how enterprise authentication works
- Identify core AD components
- Understand organizational units and delegation
- Explain Group Policy basics
- Understand authentication using Kerberos
- Explain LDAP
- Understand privilege levels
- Recognize common AD attack paths
- Describe enterprise security best practices
- Discuss Active Directory confidently during interviews

---

# Why This Matters

Nearly every large organization relies on Active Directory.

Examples include:

- Healthcare
- Banking
- Government
- Manufacturing
- Retail
- Universities
- Cloud hybrid environments

Enterprise IAM teams manage:

- User accounts
- Service accounts
- Computer accounts
- Group memberships
- Password policies
- Privileged accounts
- Access reviews
- Joiner-Mover-Leaver lifecycle

Without Active Directory, enterprise identity management becomes significantly more difficult.

---

# Core Concepts

## What is Active Directory?

Active Directory is Microsoft's directory service.

Think of it as the organization's identity database.

It stores:

- Users
- Computers
- Groups
- Printers
- Servers
- Security policies
- Organizational structure

Instead of every application managing users independently, applications trust Active Directory for authentication.

---

## Domain

A Domain is a security boundary.

Example:

```
company.com
```

Inside the domain exist:

- Employees
- Servers
- Workstations
- Security Groups
- Organizational Units

All identities belong to the domain.

---

## Domain Controller (DC)

A Domain Controller is the server responsible for:

- Authenticating users
- Storing Active Directory database
- Enforcing policies
- Replicating changes
- Processing logons

Without Domain Controllers, enterprise authentication stops functioning.

Large enterprises usually deploy multiple Domain Controllers for redundancy.

---

## Forest

A Forest is the highest-level Active Directory container.

It can contain multiple domains.

Example:

```
Forest

├── company.com
├── europe.company.com
└── asia.company.com
```

The Forest shares:

- Schema
- Global Catalog
- Trust relationships

---

## Organizational Units (OU)

Organizational Units organize resources.

Example:

```
Company

├── HR
├── Finance
├── IT
├── Sales
└── Contractors
```

Benefits:

- Easier administration
- Policy inheritance
- Delegated administration
- Better organization

---

## Users

Every employee receives:

- Username
- Password
- SID
- Group memberships
- Permissions

Example:

```
haris.trust
```

---

## Groups

Groups simplify permission management.

Instead of assigning permissions individually:

```
Finance Team

↓

Finance Security Group

↓

Folder Permissions
```

This follows Role-Based Access Control (RBAC).

---

## Computers

Every domain-joined computer also has an identity.

Examples:

- Workstations
- Servers
- Laptops

Each computer authenticates to the domain.

---

## Group Policy (GPO)

Group Policy automatically configures systems.

Examples:

- Password policy
- Screen lock
- Firewall
- USB restrictions
- Software deployment
- Windows Update
- Security settings

Large enterprises may manage thousands of devices using GPO.

---

## Authentication

Active Directory primarily uses:

- Kerberos
- LDAP
- NTLM (legacy)

Modern enterprises prefer Kerberos.

---

## Kerberos

Kerberos provides secure authentication.

Simplified process:

```
User

↓

Domain Controller

↓

Ticket Granting Ticket (TGT)

↓

Service Ticket

↓

Application Access
```

Passwords are not repeatedly transmitted across the network.

---

## LDAP

LDAP stands for:

Lightweight Directory Access Protocol.

Applications use LDAP to:

- Search users
- Validate identities
- Retrieve group membership
- Query directory information

Many enterprise applications integrate using LDAP.

---

# Enterprise Perspective

Active Directory supports:

- HR onboarding
- Employee offboarding
- Password resets
- MFA integration
- Identity governance
- Privileged Access Management
- File permissions
- Email authentication
- VPN authentication
- Remote desktop access
- Certificate services

It is the backbone of enterprise identity.

---

# Detection & Defense

## Common Attacks

Attackers commonly target:

- Password spraying
- Kerberoasting
- Pass-the-Hash
- Golden Ticket
- Silver Ticket
- LDAP enumeration
- Privilege escalation
- Misconfigured Group Policy
- Weak delegation
- Stale privileged accounts

---

## Defensive Controls

Organizations should implement:

- Least Privilege
- Multi-Factor Authentication
- Tiered Administration
- Privileged Access Management
- Strong password policy
- LAPS
- Continuous monitoring
- Regular auditing
- Secure delegation
- Administrative workstations

---

## Monitoring

Security teams monitor:

- Account lockouts
- Failed logins
- New administrator accounts
- Group membership changes
- Service account misuse
- Password resets
- GPO modifications
- Privilege escalation
- Kerberos failures

Useful SIEM platforms include:

- Microsoft Sentinel
- Splunk
- QRadar
- Sumo Logic
- Exabeam

---

# Hands-on Lab

## Objective

Explore Active Directory administration using a Windows Server lab.

Suggested Tasks:

1. Install Active Directory Domain Services (AD DS)
2. Promote a server to Domain Controller
3. Create a new domain
4. Create Organizational Units
5. Create users
6. Create groups
7. Add users to groups
8. Join a Windows client to the domain
9. Apply a password policy
10. Configure a Group Policy Object
11. Test authentication
12. Review Event Viewer logs

Expected Outcome:

Understand the complete lifecycle of identity creation and management inside Active Directory.

---

# Interview Questions

### What is Active Directory?

### What is a Domain Controller?

### Difference between Domain and Forest?

### What is LDAP?

### Explain Kerberos.

### What is a Group Policy?

### What are Organizational Units?

### Difference between Security Group and Distribution Group?

### What is a Service Account?

### Why is Least Privilege important?

### Explain password spraying.

### What logs would you monitor after a suspected compromise?

---

# From the Field

In enterprise environments, Active Directory is rarely managed in isolation.

Identity teams commonly work with:

- Microsoft Entra ID
- SailPoint
- CyberArk
- Delinea
- ServiceNow
- Microsoft Defender
- Sentinel
- Exchange
- SCCM
- Intune

A typical Joiner-Mover-Leaver (JML) process involves creating identities in Active Directory, assigning groups based on job role, synchronizing identities to Microsoft Entra ID, provisioning application access through IAM platforms, and enforcing security policies using Group Policy and privileged access controls.

Understanding these integrations is critical for modern Identity Security professionals.

---

# Key Takeaways

- Active Directory is the backbone of enterprise identity.
- Every user, computer, and group has an identity.
- Authentication is primarily handled using Kerberos.
- LDAP enables directory queries and application integration.
- Group Policy enforces security at scale.
- Least Privilege reduces attack surface.
- Attackers frequently target Active Directory to gain privileged access.
- Defenders rely on monitoring, auditing, and strong identity governance to secure enterprise environments.

---

# References

Microsoft Learn

Windows Server Documentation

MITRE ATT&CK

Microsoft Security Baselines

Microsoft Active Directory Documentation

---

# Next Repository

➡️ Repository #3

Microsoft-Entra-ID-Lab

Learn how modern cloud identity extends beyond traditional Active Directory, covering Microsoft Entra ID, Conditional Access, Identity Protection, Hybrid Identity, MFA, SSO, and Zero Trust.

---

## Revision List (Version 1.1+)

Future improvements:

- Add enterprise architecture diagrams
- Add Active Directory object hierarchy diagram
- Add Kerberos authentication flow diagram
- Add LDAP query examples
- Add PowerShell administration examples
- Add Event ID reference table
- Add attack-to-detection mapping
- Add MITRE ATT&CK mappings
- Add Sigma detection examples
- Add Microsoft Sentinel KQL queries
- Add Splunk SPL searches
- Add AD lab screenshots
- Add BloodHound introduction
- Add delegation examples
- Add trust relationship diagrams
- Add hybrid identity architecture
  
