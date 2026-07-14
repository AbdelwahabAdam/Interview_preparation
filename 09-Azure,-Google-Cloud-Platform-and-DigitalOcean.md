
# Chapter 09 — Azure, Google Cloud Platform (GCP) & DigitalOcean

# Cloud Comparison & Multi-Cloud Fundamentals

---

# Section 1

# Multi-Cloud Concepts

---

## Q386

### What is Multi-Cloud?

### Excellent Interview Answer

Multi-cloud is the practice of using services from more than one cloud provider.

Example:

- AWS for Kubernetes
- Azure for Active Directory
- GCP for AI services

Benefits:

- Avoid vendor lock-in
- High availability
- Better pricing
- Access to specialized cloud services

---

## Q387

### What is Vendor Lock-in?

Excellent Interview Answer

Vendor lock-in occurs when an application depends heavily on services from a single cloud provider, making migration difficult.

To reduce vendor lock-in:

- Use Kubernetes
- Use Terraform
- Containerize applications
- Follow open standards

---

## Q388

### Why is Kubernetes considered cloud-independent?

Excellent Interview Answer

Kubernetes has the same API regardless of the cloud provider.

A Kubernetes application can run on:

- AWS (EKS)
- Azure (AKS)
- GCP (GKE)
- DigitalOcean Kubernetes
- On-premises

This improves portability.

---

# Section 2

# Microsoft Azure

---

## Q389

### What is Microsoft Azure?

Excellent Interview Answer

Microsoft Azure is Microsoft's cloud platform.

It provides:

- Virtual Machines
- Storage
- Networking
- Kubernetes
- Databases
- Identity Management
- AI Services

Azure integrates particularly well with Microsoft products such as Windows Server, Active Directory, and Microsoft 365.

---

## Q390

### Azure VM vs AWS EC2

| Azure | AWS |
|---------|------|
| Virtual Machine | EC2 |
| Managed Disks | EBS |
| Blob Storage | S3 |
| Virtual Network | VPC |
| Load Balancer | ELB |

---

## Q391

### What is Azure Virtual Network (VNet)?

A VNet is Azure's virtual network.

Equivalent in AWS:

```
Azure VNet

=

AWS VPC
```

VNets contain:

- Subnets
- Route Tables
- Security Groups
- Gateways

---

## Q392

### What is Azure Blob Storage?

Azure Blob Storage is object storage.

Equivalent:

```
Blob Storage

=

Amazon S3
```

Used for:

- Images
- Backups
- Static websites
- Documents

---

## Q393

### What is Azure AKS?

AKS

Azure Kubernetes Service

Managed Kubernetes.

Microsoft manages:

- Control Plane
- Upgrades
- High Availability

Users manage:

- Worker Nodes
- Applications

---

# Section 3

# Google Cloud Platform

---

## Q394

### What is Google Cloud Platform?

Excellent Interview Answer

Google Cloud Platform (GCP) is Google's cloud computing platform.

It provides:

- Compute
- Storage
- Networking
- Kubernetes
- Databases
- AI/ML Services

---

## Q395

### What is Compute Engine?

Compute Engine provides virtual machines.

Equivalent:

```
AWS EC2

=

Azure VM

=

Google Compute Engine
```

---

## Q396

### What is Google Cloud Storage?

Object Storage.

Equivalent:

```
S3

=

Blob Storage

=

Cloud Storage
```

---

## Q397

### What is Google Kubernetes Engine (GKE)?

GKE is Google's managed Kubernetes service.

Google manages:

- Control Plane
- Upgrades
- HA

You manage:

- Applications
- Worker Nodes (or Autopilot configuration)

---

## Q398

### Why is GKE popular?

Advantages

- Excellent Kubernetes support
- Strong networking
- Google SRE heritage
- Automatic upgrades
- Autopilot mode
- Good scalability

---

# Section 4

# DigitalOcean

---

## Q399

### What is DigitalOcean?

Excellent Interview Answer

DigitalOcean is a cloud provider focused on simplicity and developer experience.

Compared to AWS:

- Easier to learn
- Simpler pricing
- Smaller service catalog
- Popular with startups and small teams

---

## Q400

### What is a Droplet?

A Droplet is a virtual machine.

Equivalent:

```
Droplet

=

EC2

=

Azure VM

=

Compute Engine
```

---

## Q401

### What is DigitalOcean Spaces?

Object Storage.

Equivalent:

```
Spaces

=

Amazon S3
```

---

## Q402

### What is DOKS?

DigitalOcean Kubernetes Service.

Managed Kubernetes.

Very similar to:

- EKS
- AKS
- GKE

---

# Section 5

# Cloud Service Comparison

---

## Q403

### Compare the major cloud providers.

| Service | AWS | Azure | GCP | DigitalOcean |
|----------|------|--------|------|---------------|
| Virtual Machine | EC2 | VM | Compute Engine | Droplet |
| Object Storage | S3 | Blob Storage | Cloud Storage | Spaces |
| Kubernetes | EKS | AKS | GKE | DOKS |
| Network | VPC | VNet | VPC | VPC |
| IAM | IAM | Entra ID / Azure RBAC | Cloud IAM | Teams / IAM |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring | Monitoring |

---

## Q404

### Which cloud provider would you choose?

### Excellent Interview Answer

It depends on the project requirements.

- AWS offers the broadest service catalog and ecosystem.
- Azure integrates strongly with Microsoft technologies.
- GCP excels in Kubernetes and data/AI services.
- DigitalOcean is cost-effective and simple for smaller deployments.

---

# Section 6

# Kubernetes Across Clouds

---

## Q405

### How does Kubernetes simplify multi-cloud deployments?

Excellent Interview Answer

Applications are packaged into containers and deployed using the same Kubernetes manifests or Helm charts across different cloud providers.

This reduces migration effort and improves portability.

---

## Q406

### Can the same Helm chart be used on AWS and Azure?

Yes.

Helm is cloud-agnostic.

Only cloud-specific resources (such as storage classes or load balancer annotations) may require adjustments.

---

# Section 7

# Terraform Across Clouds

---

## Q407

### Can Terraform manage multiple cloud providers?

Excellent Interview Answer

Yes.

Terraform supports multiple providers.

Example:

```hcl
provider "aws" {}

provider "azurerm" {}

provider "google" {}
```

A single Terraform configuration can provision infrastructure across multiple clouds.

---

# Section 8

# Networking Comparison

---

## Q408

### Compare networking across clouds.

| AWS | Azure | GCP |
|------|--------|------|
| VPC | VNet | VPC |
| Security Groups | Network Security Groups | Firewall Rules |
| ELB | Azure Load Balancer | Cloud Load Balancer |
| Route 53 | Azure DNS | Cloud DNS |

The networking concepts are similar, although terminology differs.

---

# Section 9

# Common AI Questions

---

## Q409

### You know AWS. How quickly could you learn Azure?

### Excellent Interview Answer

Most cloud platforms share the same core concepts:

- Virtual machines
- Virtual networking
- Object storage
- IAM
- Load balancing
- Kubernetes
- Monitoring

The primary differences are service names and platform-specific features. My experience with Terraform, Kubernetes, and Infrastructure as Code makes adapting to another cloud provider straightforward.

---

## Q410

### If your company migrates from AWS to Azure, what changes?

### Model Answer

The infrastructure definitions would be updated to use Azure resources, but many DevOps practices remain the same. Terraform still provisions infrastructure, Docker containers remain unchanged, Kubernetes deployments continue to work with AKS, and Jenkins pipelines require only provider-specific deployment adjustments.

---

## Q411

### Would your Helm charts change?

### Model Answer

Mostly no.

Helm charts are portable. Only provider-specific settings such as storage classes, ingress annotations, or load balancer configuration may need to change.

---

# Palm Project Questions

---

## Q412

### Could your Palm project run on Azure?

### Model Answer

> Yes. The application is containerized and deployed with Helm on Kubernetes. I could provision Azure infrastructure using Terraform, configure it with Ansible, deploy to AKS, and reuse nearly the same Kubernetes manifests and Helm charts with only minor cloud-specific adjustments.

---

## Q413

### Could it run on DigitalOcean?

### Model Answer

> Yes. The same Docker images, Helm charts, and Kubernetes manifests could be deployed to DigitalOcean Kubernetes (DOKS). Infrastructure provisioning would use the DigitalOcean Terraform provider instead of the AWS provider.

---

# Common AI Follow-up Questions

### Why do DevOps engineers learn multiple clouds?

Organizations often use different cloud providers or adopt multi-cloud strategies. Understanding the common concepts makes it easier to work across environments.

---

### Is Kubernetes portable?

Yes. Kubernetes provides a consistent API across cloud providers, enabling workloads to move between environments with minimal changes.

---

### Why is Terraform valuable in multi-cloud environments?

Terraform uses a consistent Infrastructure as Code workflow across providers, reducing the need to learn different provisioning tools for each cloud.

---

# Multi-Cloud Architecture

```
                    Terraform
                         │
     ┌───────────────────┼───────────────────┐
     │                   │                   │
     ▼                   ▼                   ▼
    AWS               Azure               GCP
     │                   │                   │
    EKS                 AKS                GKE
     │                   │                   │
     └─────────────── Kubernetes ───────────┘
                         │
                         ▼
                     Helm Charts
                         │
                         ▼
                   Containerized App

DigitalOcean
      │
     DOKS
      │
      └──────────────► Same Helm Charts
```
