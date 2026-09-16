# John Salkowicz

I work in data protection and security, with experience across data governance, identity, permissions, access control, and customer-facing security work.

A lot of my background has been around the same core problem: finding sensitive data, understanding who can reach it, and reducing unnecessary access without disrupting the business.

This GitHub is where I document the hands-on work I am doing to deepen that experience across Microsoft and cloud security platforms.

## Current focus

Right now I am spending most of my time on:

- **Microsoft Purview** — information protection, sensitivity labels, DLP, Data Security Posture Management, classification, and investigation workflows
- **Microsoft Azure** — Entra ID, RBAC, Storage security, Shared Key, SAS, encryption, logging, and access validation
- **Google Cloud** — IAM, KMS, BigQuery, audit logging, data access controls, and separation of duties

The common thread across all three is:

**Data Protection + Identity + Cloud Security**

## Hands-on projects

### Microsoft Azure Storage Security

[Microsoft Azure Storage Security Labs](https://github.com/jsalkowicz/microsoft-azure-storage-security)

This project is a hands-on Azure lab series built with synthetic data. I am using it to validate how storage security controls behave in practice rather than just reading through the configuration options.

The work includes:

- Microsoft Entra ID
- Azure RBAC
- container-level least privilege
- Storage account security
- Shared Key and key rotation
- Shared Access Signatures
- encryption in transit and at rest
- logging and evidence collection

One of the first tests was intentionally simple:

```text
Northstar Claims Reader
├── claims          -> ALLOWED
└── humanresources  -> DENIED
```

The point was to prove that the role assignment and scope actually produced the expected access result.

### Microsoft Purview

I am also building hands-on experience with Microsoft Purview around:

- sensitivity labels
- information protection
- data loss prevention
- Data Security Posture Management
- sensitive data discovery and classification
- investigating risky data activity
- understanding how Purview fits with identity and access controls

My goal is to understand Purview as part of a broader data-protection program, not as a standalone console.

### Google Cloud

I am continuing to build on my Google Cloud security work, including:

- IAM
- Cloud KMS
- encryption and key management
- BigQuery
- audit logging
- data access controls
- separation of duties

## Background

My background includes:

- Varonis
- data governance and protection
- identity engineering
- Microsoft 365
- Microsoft Entra ID
- CyberArk
- Windows and Unix identity hygiene
- NetApp, Isilon, and Nutanix
- ServiceNow
- SQL
- data classification
- permissions and access remediation

I also hold the **CISSP** certification.

## How I approach the labs

I try to keep the work here close to how I would approach a real security problem:

```text
Understand the data
        ↓
Understand the identity
        ↓
Understand the access path
        ↓
Apply the control
        ↓
Test the expected behavior
        ↓
Capture evidence
```

A control being configured is not enough. I want to be able to show that it actually worked.

The repositories here use synthetic data and training environments. I document the work I actually perform, including testing, troubleshooting, and the evidence behind the result.
