# Chapter 08 — Cloud Security, IAM, Secrets Management & DevSecOps

# Part 1 — Security Fundamentals

---

# Section 1

# Security Principles

---

## Q359

### What are the three pillars of Information Security?

### Excellent Interview Answer

The CIA Triad:

**Confidentiality**

Only authorized users can access data.

Examples:

- Encryption
- IAM
- Secrets Management

---

**Integrity**

Data cannot be modified without authorization.

Examples:

- Hashing
- Digital Signatures
- Checksums

---

**Availability**

Systems remain accessible.

Examples:

- Load Balancers
- Auto Scaling
- Kubernetes
- Backups

---

## Q360

### What is Defense in Depth?

Excellent Interview Answer

Defense in Depth means applying multiple security layers instead of relying on a single control.

Example:

```
Internet

↓

Firewall

↓

Load Balancer

↓

Security Group

↓

Kubernetes Network Policy

↓

Application Authentication

↓

Database Permissions
```

If one layer fails, others still provide protection.

---

## Q361

### What is Zero Trust?

Excellent Interview Answer

Zero Trust follows the principle:

> Never trust, always verify.

Every request must be authenticated and authorized regardless of whether it originates inside or outside the network.

---

# Section 2

# Authentication vs Authorization

---

## Q362

### Authentication vs Authorization

Authentication

```
Who are you?
```

Authorization

```
What are you allowed to do?
```

Example:

Login with GitHub

↓

Authenticated

↓

Allowed to deploy

↓

Authorized

---

## Q363

### What is Multi-Factor Authentication (MFA)?

Excellent Interview Answer

MFA requires two or more authentication factors.

Examples:

- Password
- Mobile App
- Hardware Token
- Fingerprint

MFA significantly reduces the risk of account compromise.

---

# Section 3

# IAM Best Practices

---

## Q364

### What is the Principle of Least Privilege?

Excellent Interview Answer

Every user, application, or service should receive only the permissions necessary to perform its tasks.

Example:

A monitoring service that only reads metrics should not be able to terminate EC2 instances.

---

## Q365

### Why use IAM Roles instead of Access Keys?

Excellent Interview Answer

IAM Roles provide temporary credentials that are automatically rotated.

Benefits:

- No long-lived secrets
- Reduced credential leakage
- Better auditing
- Easier management

---

## Q366

### What is Role-Based Access Control (RBAC)?

Excellent Interview Answer

RBAC grants permissions based on roles rather than individual users.

Example:

```
Developer

↓

Read Logs

Deploy

No IAM Access

-------------------

Administrator

↓

Full Access
```

RBAC simplifies permission management.

---

# Section 4

# Secrets Management

---

## Q367

### What is a Secret?

A secret is sensitive information used by applications.

Examples:

- Database passwords
- API keys
- SSH private keys
- TLS certificates
- OAuth tokens

---

## Q368

### Why shouldn't secrets be stored in Git?

Excellent Interview Answer

Git repositories are frequently cloned, backed up, and shared.

If secrets are committed:

- They remain in history.
- They can be leaked publicly.
- Rotating them becomes necessary.

Always use dedicated secret management solutions.

---

## Q369

### Where should secrets be stored?

Examples:

- AWS Secrets Manager
- HashiCorp Vault
- Kubernetes Secrets
- Azure Key Vault
- Google Secret Manager

---

## Q370

### What is HashiCorp Vault?

Excellent Interview Answer

Vault securely stores and manages secrets.

Features:

- Encryption
- Dynamic secrets
- Secret rotation
- Access policies
- Audit logging

---

## Q371

### What are Kubernetes Secrets?

Excellent Interview Answer

Kubernetes Secrets store sensitive data used by Pods.

Examples:

- Passwords
- API tokens
- Certificates

Secrets are mounted as environment variables or files.

For production, enable encryption at rest and apply RBAC.

---

# Section 5

# Encryption

---

## Q372

### Encryption at Rest vs Encryption in Transit

Encryption at Rest

Protects stored data.

Examples:

- EBS
- S3
- Databases

---

Encryption in Transit

Protects data moving across networks.

Examples:

- HTTPS
- TLS
- SSH

---

## Q373

### What is TLS?

TLS encrypts communication between clients and servers.

Example:

```
Browser

↓

HTTPS

↓

NGINX

↓

Backend
```

This protects against eavesdropping and tampering.

---

## Q374

### What is a Certificate Authority (CA)?

A Certificate Authority issues and signs digital certificates.

Examples:

- Let's Encrypt
- DigiCert

Certificates allow clients to verify server identity.

---

# Section 6

# Container Security

---

## Q375

### How do you secure Docker images?

Excellent Interview Answer

Best practices:

- Use minimal base images
- Avoid running as root
- Remove unnecessary packages
- Scan images for vulnerabilities
- Pin image versions
- Keep dependencies updated

---

## Q376

### Why shouldn't containers run as root?

Running as root increases the impact of a container escape vulnerability.

Instead, create and use a non-root user inside the container.

---

## Q377

### How do you scan container images?

Common tools:

- Trivy
- Grype
- Docker Scout
- Clair

These identify known vulnerabilities before deployment.

---

# Section 7

# Kubernetes Security

---

## Q378

### How do you secure Kubernetes?

Excellent Interview Answer

- Enable RBAC
- Use Network Policies
- Limit Service Account permissions
- Use Pod Security Standards
- Scan container images
- Encrypt Secrets
- Enable audit logs
- Restrict API server access
- Apply resource limits

---

## Q379

### What is a Network Policy?

A Network Policy controls which Pods can communicate.

Without a policy, Pods may communicate freely.

Network Policies implement micro-segmentation within the cluster.

---

## Q380

### Why use Service Accounts?

Service Accounts provide identities for Pods.

Applications authenticate to the Kubernetes API using Service Accounts rather than user credentials.

---

# Section 8

# DevSecOps

---

## Q381

### What is DevSecOps?

Excellent Interview Answer

DevSecOps integrates security into every stage of the software delivery lifecycle.

Instead of security being a final step, it is automated within CI/CD.

---

## Q382

### Security checks in a CI/CD pipeline

Examples:

- Static code analysis
- Dependency scanning
- Secret scanning
- Container image scanning
- Infrastructure as Code scanning
- Policy validation

---

## Q383

### What tools are used in DevSecOps?

Examples:

- Trivy
- SonarQube
- Checkov
- tfsec
- Snyk
- Dependabot

---

# Palm Project Questions

---

## Q384

### How would you improve the security of your Palm project?

### Model Answer

> I would store all application secrets in a dedicated secret management solution instead of plain environment files, enforce least-privilege IAM policies, enable image vulnerability scanning in the CI/CD pipeline, run containers as non-root users, encrypt data in transit using TLS, and regularly update dependencies and base images.

---

## Q385

### How do you manage secrets in Kubernetes?

### Model Answer

> Kubernetes Secrets can provide sensitive configuration to Pods. For production, I would encrypt Secrets at rest, restrict access through RBAC, and preferably integrate with an external secrets manager such as AWS Secrets Manager or HashiCorp Vault.

---

# Common AI Follow-up Questions

### Why is storing passwords in Git dangerous?

Because Git preserves history, making leaked credentials difficult to remove completely. Exposure may require immediate credential rotation.

---

### Why use Vault instead of environment variables?

Vault centralizes secret management, supports rotation and auditing, and reduces the risk of accidental exposure.

---

### What is the difference between authentication and authorization?

Authentication verifies identity, while authorization determines what actions that identity is permitted to perform.

---

### What is the principle of least privilege?

Grant only the permissions required for a specific task and nothing more.

---

# Production Security Architecture

```
Users
    │
    ▼
MFA Authentication
    │
    ▼
IAM / RBAC
    │
    ▼
Load Balancer (TLS)
    │
    ▼
Kubernetes
    │
    ├── Network Policies
    ├── Service Accounts
    ├── Secrets
    └── Non-root Containers
           │
           ▼
Applications
           │
           ▼
Database (Encrypted)

CI/CD
    │
    ├── Secret Scanning
    ├── IaC Scanning
    ├── Image Scanning
    └── Deployment
```
