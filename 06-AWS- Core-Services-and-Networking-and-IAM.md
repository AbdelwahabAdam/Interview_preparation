
# Chapter 6 — AWS

# Part 1 — Core Services, Networking & IAM

---

# Section 1

# Cloud Computing

---

## Q251

### What is Cloud Computing?

### Excellent Interview Answer

Cloud computing is the on-demand delivery of computing resources such as servers, storage, databases, networking, and software over the internet.

Instead of purchasing physical hardware, organizations rent resources from cloud providers and pay only for what they use.

Major cloud providers:

- AWS
- Microsoft Azure
- Google Cloud Platform (GCP)
- DigitalOcean

---

## Q252

Why do companies use cloud platforms?

Advantages:

- High availability
- Scalability
- Pay-as-you-go pricing
- Global infrastructure
- Disaster recovery
- Managed services
- Faster deployment

---

# Section 2

# AWS Overview

---

## Q253

What is AWS?

### Excellent Interview Answer

Amazon Web Services (AWS) is Amazon's cloud computing platform.

It provides more than 200 cloud services including:

- Compute
- Storage
- Networking
- Databases
- Security
- Machine Learning
- Monitoring
- Serverless Computing

---

## Q254

What are AWS Regions?

Excellent Interview Answer

A Region is a geographic area where AWS operates data centers.

Examples:

- eu-central-1 (Frankfurt)
- us-east-1 (N. Virginia)
- eu-west-1 (Ireland)

Choosing a region affects:

- Latency
- Pricing
- Service availability
- Compliance

---

## Q255

What are Availability Zones?

Excellent Interview Answer

Each AWS Region contains multiple Availability Zones (AZs).

An Availability Zone is one or more physically separate data centers with independent power, networking, and cooling.

Example:

```
Region

↓

AZ-A

AZ-B

AZ-C
```

Deploying resources across multiple AZs improves availability and fault tolerance.

---

# Section 3

# EC2

---

## Q256

What is Amazon EC2?

### Excellent Interview Answer

Amazon Elastic Compute Cloud (EC2) provides virtual machines in the cloud.

You can choose:

- Operating system
- CPU
- Memory
- Storage
- Network configuration

EC2 is commonly used to host:

- Web servers
- APIs
- Databases
- CI/CD servers
- Kubernetes nodes

---

## Q257

What is an AMI?

Excellent Interview Answer

An Amazon Machine Image (AMI) is a template used to launch EC2 instances.

It includes:

- Operating system
- Installed software (optional)
- Configuration
- Boot settings

Organizations often create custom AMIs with pre-installed software.

---

## Q258

What is an Instance Type?

Instance types define the hardware allocated to an EC2 instance.

Examples:

- t3.micro
- t3.small
- m7i.large
- c7g.large
- r7g.large

Different families are optimized for:

- General purpose
- Compute
- Memory
- Storage

Choose based on workload requirements.

---

# Section 4

# Storage

---

## Q259

What is Amazon EBS?

Excellent Interview Answer

Amazon Elastic Block Store (EBS) provides persistent block storage for EC2 instances.

Characteristics:

- Data persists after reboot.
- Can be snapshotted.
- Performance depends on volume type.
- Typically attached to one EC2 instance at a time within the same Availability Zone.

---

## Q260

What is Amazon S3?

Excellent Interview Answer

Amazon Simple Storage Service (S3) is object storage.

Common uses:

- File storage
- Backups
- Static websites
- Terraform state
- Logs
- Images

Unlike EBS, S3 stores objects rather than block devices.

---

### S3 vs EBS

| S3 | EBS |
|----|-----|
| Object Storage | Block Storage |
| Accessible via API | Attached to EC2 |
| Highly durable | Used as VM disk |
| Good for backups | Good for OS and databases |

---

# Section 5

# Networking

---

## Q261

What is a VPC?

### Excellent Interview Answer

A Virtual Private Cloud (VPC) is an isolated virtual network inside AWS.

Within a VPC you create:

- Subnets
- Route Tables
- Internet Gateways
- NAT Gateways
- Security Groups
- Network ACLs

A VPC provides network isolation and control.

---

## Q262

What is a Subnet?

Excellent Interview Answer

A subnet divides a VPC into smaller networks.

Types:

Public Subnet

- Has a route to the Internet Gateway.
- Used for load balancers or public-facing servers.

Private Subnet

- No direct internet access.
- Used for databases and internal services.

---

## Q263

What is an Internet Gateway?

Excellent Interview Answer

An Internet Gateway (IGW) connects a VPC to the public internet.

Without an IGW, resources in the VPC cannot communicate directly with the internet.

---

## Q264

What is a NAT Gateway?

Excellent Interview Answer

A NAT Gateway allows resources in a private subnet to initiate outbound internet connections while preventing unsolicited inbound connections from the internet.

Typical use case:

Private EC2 instances download package updates without being directly reachable from the internet.

---

# Section 6

# Security

---

## Q265

What is a Security Group?

### Excellent Interview Answer

A Security Group is a virtual firewall attached to AWS resources such as EC2 instances.

Characteristics:

- Stateful
- Controls inbound and outbound traffic
- Rules are allow-only

Example:

Allow:

- HTTP (80)
- HTTPS (443)
- SSH (22) from trusted IP ranges

---

## Q266

What is a Network ACL?

Excellent Interview Answer

A Network ACL (NACL) is a subnet-level firewall.

Unlike Security Groups:

- Stateless
- Supports allow and deny rules
- Applies to all resources within the subnet

---

### Security Group vs Network ACL

| Security Group | Network ACL |
|---------------|-------------|
| Stateful | Stateless |
| Instance level | Subnet level |
| Allow rules only | Allow and deny rules |
| Most commonly used | Additional network layer |

---

# Section 7

# IAM

---

## Q267

What is IAM?

### Excellent Interview Answer

Identity and Access Management (IAM) controls authentication and authorization in AWS.

IAM allows you to manage:

- Users
- Groups
- Roles
- Policies

The goal is to grant only the permissions required for each identity.

---

## Q268

What is an IAM User?

An IAM User represents an individual identity with long-term credentials.

Best practice:

Avoid using IAM users for applications running on AWS resources.

---

## Q269

What is an IAM Role?

Excellent Interview Answer

An IAM Role provides temporary credentials to AWS services.

Examples:

- EC2 accessing S3
- Lambda accessing DynamoDB
- Jenkins accessing ECR

Roles are preferred because they avoid storing long-term access keys.

---

## Q270

What is an IAM Policy?

Excellent Interview Answer

A Policy is a JSON document that defines permissions.

Example:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "*"
}
```

Policies are attached to users, groups, or roles.

---

## Q271

What is the Principle of Least Privilege?

Excellent Interview Answer

Grant only the minimum permissions necessary to perform a task.

Example:

If an application only needs to read objects from one S3 bucket, it should not have permission to delete buckets or manage IAM resources.

---

# Palm Project Questions

---

## Q272

How did you use AWS in your Palm project?

### Model Answer

> I used Terraform to provision AWS infrastructure, including an EC2 instance, IAM resources, and an S3 bucket. Ansible then configured the EC2 instance by installing Docker, K3s, Jenkins, Prometheus, Grafana, Alertmanager, NGINX Ingress Controller, and cert-manager. The application was deployed to the K3s cluster using Helm.

---

## Q273

Why did you use an IAM Role instead of AWS access keys on the server?

### Model Answer

> IAM Roles provide temporary credentials that are automatically rotated by AWS. This is more secure than storing long-term access keys on an EC2 instance and follows AWS security best practices.

---

## Q274

Why would you store Terraform state in S3?

### Model Answer

> S3 provides durable, centralized storage for the Terraform state file. Combined with DynamoDB for state locking, it enables safe team collaboration and prevents concurrent modifications.

---

# Common AI Follow-up Questions

### Why use multiple Availability Zones?

To improve fault tolerance and high availability. If one Availability Zone becomes unavailable, workloads in another Availability Zone can continue serving traffic.

---

### Why is S3 different from EBS?

S3 is object storage accessed through APIs, while EBS is block storage attached to EC2 instances as virtual disks.

---

### Why are IAM Roles preferred over IAM Users for applications?

Roles provide temporary credentials and eliminate the need to store long-term access keys, reducing security risks.

---

### What is the purpose of a VPC?

A VPC provides an isolated virtual network where you control IP addressing, routing, internet access, and security boundaries.

---

# Essential AWS Architecture

```
Internet
    ↓
Internet Gateway
    ↓
VPC
 ├── Public Subnet
 │     ├── Load Balancer
 │     └── Bastion Host (optional)
 │
 └── Private Subnet
       ├── EC2 / K3s Nodes
       ├── Jenkins
       └── Database
             ↓
         EBS Storage

S3
    ↓
Backups / Terraform State

IAM
    ↓
Authentication & Authorization
```


# Chapter 6 — AWS

# Part 2 — Advanced AWS, High Availability & Production Scenarios

---

# Section 8

# Elastic Load Balancing (ELB)

---

## Q275

### What is a Load Balancer?

### Excellent Interview Answer

A Load Balancer distributes incoming traffic across multiple servers.

Benefits:

- High Availability
- Scalability
- Fault Tolerance
- Health Checks
- SSL Termination

Instead of:

```
Users

↓

One Server
```

We use:

```
Users

↓

Load Balancer

↓

EC2-1

EC2-2

EC2-3
```

If one server fails,

traffic automatically goes to healthy servers.

---

## Q276

Types of AWS Load Balancers

### Application Load Balancer (ALB)

Layer 7 (HTTP/HTTPS)

Supports:

- Host-based routing
- Path-based routing
- SSL termination
- WebSockets

Example

```
example.com/api

↓

Backend

example.com

↓

Frontend
```

---

### Network Load Balancer (NLB)

Layer 4 (TCP/UDP)

Used for:

- Very high performance
- Low latency
- Millions of connections

---

### Gateway Load Balancer

Used with network appliances such as firewalls.

---

## Q277

When would you choose ALB instead of NLB?

### Model Answer

Use ALB for web applications because it understands HTTP and HTTPS traffic and supports advanced routing.

Use NLB when you need extremely high throughput or TCP/UDP traffic.

---

# Section 9

# Auto Scaling

---

## Q278

### What is Auto Scaling?

### Excellent Interview Answer

Auto Scaling automatically adjusts the number of EC2 instances based on demand.

Example

Morning

```
2 EC2
```

Evening Traffic

```
8 EC2
```

Night

```
2 EC2
```

Benefits

- Cost optimization
- High availability
- Automatic scaling
- Fault recovery

---

## Q279

What metrics can trigger Auto Scaling?

Examples:

- CPU utilization
- Memory (with CloudWatch Agent)
- Network traffic
- Request count
- Custom CloudWatch metrics

---

## Q280

Auto Scaling Lifecycle

```
CloudWatch Alarm

↓

Scale Out Policy

↓

Launch New EC2

↓

Health Check

↓

Join Load Balancer

↓

Serve Traffic
```

---

# Section 10

# Route 53

---

## Q281

What is Route 53?

### Excellent Interview Answer

Amazon Route 53 is AWS's managed DNS service.

It translates domain names into IP addresses.

Example

```
api.company.com

↓

18.xx.xx.xx
```

---

## Q282

Routing Policies

Examples

- Simple
- Weighted
- Latency
- Failover
- Geolocation

---

## Q283

What is Failover Routing?

If the primary server fails,

Route 53 automatically directs traffic to a healthy backup.

---

# Section 11

# CloudWatch

---

## Q284

What is CloudWatch?

### Excellent Interview Answer

CloudWatch is AWS's monitoring service.

It collects:

- Metrics
- Logs
- Events
- Alarms

Examples

- CPU
- Disk
- Network
- Memory (via CloudWatch Agent)
- Application logs

---

## Q285

What are CloudWatch Alarms?

Alarms monitor metrics.

Example

```
CPU > 80%

↓

Send Notification

↓

Scale Out
```

---

## Q286

CloudWatch vs Prometheus

| CloudWatch | Prometheus |
|------------|------------|
| AWS managed | Open source |
| AWS metrics | Kubernetes & application metrics |
| Integrated with AWS | Flexible exporters |
| Good for AWS resources | Excellent for cloud-native workloads |

---

# Section 12

# CloudTrail

---

## Q287

What is CloudTrail?

### Excellent Interview Answer

CloudTrail records AWS API activity.

It answers questions like:

- Who deleted an EC2 instance?
- Who changed an IAM policy?
- When was an S3 bucket modified?

Useful for:

- Auditing
- Security
- Compliance
- Incident investigation

---

# Section 13

# ECR

---

## Q288

What is Amazon ECR?

### Excellent Interview Answer

Amazon Elastic Container Registry is a managed Docker image registry.

Workflow

```
Docker Build

↓

Docker Push

↓

ECR

↓

Kubernetes Pulls Image
```

---

## Q289

Why use ECR instead of Docker Hub?

Advantages

- IAM integration
- Private repositories
- Faster access from AWS
- Better security
- Lifecycle policies
- Native AWS authentication

---

# Section 14

# ECS vs EKS

---

## Q290

Difference between ECS and EKS

### Excellent Interview Answer

ECS

AWS-native container orchestration.

Simpler.

Less Kubernetes knowledge required.

---

EKS

Managed Kubernetes.

Standard Kubernetes APIs.

Portable between clouds.

---

Question

Why would you choose EKS?

Because it provides a managed Kubernetes control plane while preserving compatibility with the Kubernetes ecosystem.

---

# Section 15

# Secrets Manager

---

## Q291

What is AWS Secrets Manager?

### Excellent Interview Answer

Secrets Manager securely stores:

- Database passwords
- API keys
- Tokens
- Certificates

Advantages

- Encryption
- Automatic rotation (supported integrations)
- IAM integration
- Auditability

---

Question

Why not store passwords in environment variables?

Environment variables can be exposed through logs, debugging tools, or process inspection. A dedicated secret management service provides stronger protection and centralized access control.

---

# Section 16

# Systems Manager (SSM)

---

## Q292

What is AWS Systems Manager?

### Excellent Interview Answer

Systems Manager helps manage EC2 instances without requiring SSH access.

Capabilities

- Run commands
- Patch management
- Session Manager
- Inventory
- Parameter Store

---

Question

Why use Session Manager?

No inbound SSH port required.

Improved security.

Centralized auditing.

---

# Section 17

# High Availability

---

## Q293

How would you design a Highly Available application?

### Excellent Interview Answer

```
Route53

↓

ALB

↓

Auto Scaling Group

↓

EC2

EC2

↓

RDS Multi-AZ

↓

S3 Backups
```

Characteristics

- Multiple Availability Zones
- Load balancing
- Automatic scaling
- Database redundancy
- Automated backups

---

# Section 18

# Disaster Recovery

---

## Q294

What is Disaster Recovery?

Excellent Interview Answer

Disaster Recovery is the ability to restore services after failures.

Typical strategies:

- Backups
- Multi-AZ deployment
- Cross-region replication
- Infrastructure as Code
- Automated recovery

---

# Section 19

# Cost Optimization

---

## Q295

How do you reduce AWS costs?

Excellent Interview Answer

- Right-size EC2 instances.
- Use Auto Scaling.
- Delete unused resources.
- Use lifecycle policies for S3.
- Stop development environments when not in use.
- Monitor costs with AWS Cost Explorer and Budgets.
- Consider Reserved Instances or Savings Plans for predictable workloads.

---

# Section 20

# Production Troubleshooting

---

## Q296

Users cannot access your application.

What do you check?

### Model Answer

I would verify:

1. Route 53 DNS resolution
2. Load Balancer health checks
3. Security Group rules
4. Network ACLs
5. EC2 instance status
6. Application logs
7. Kubernetes Pods (if applicable)
8. Ingress configuration
9. TLS certificates

---

## Q297

An EC2 instance is running but the website is unavailable.

Possible causes:

- Application crashed
- Web server not running
- Security Group blocking traffic
- Incorrect target group health checks
- Ingress or reverse proxy misconfiguration
- DNS issue

---

## Q298

Why would you choose multiple Availability Zones instead of a single large EC2 instance?

### Model Answer

Multiple Availability Zones improve fault tolerance. If one data center becomes unavailable, traffic continues to healthy instances in other Availability Zones. A single large instance represents a single point of failure.

---

# Palm Project Questions

---

## Q299

How would you improve the Palm project for production on AWS?

### Model Answer

> I would deploy multiple K3s or Kubernetes worker nodes across multiple Availability Zones behind an Application Load Balancer. I would store container images in Amazon ECR, keep Terraform state in S3 with DynamoDB locking, manage secrets using AWS Secrets Manager, enable CloudWatch and Prometheus for monitoring, and automate deployments with Jenkins and Helm.

---

## Q300

Why did you choose EC2 instead of ECS?

### Model Answer

> My goal was to demonstrate end-to-end infrastructure management using Terraform, Ansible, K3s, Helm, Jenkins, and Kubernetes. Managing the cluster myself showcased broader DevOps skills. For teams that prefer a managed container service, Amazon EKS or ECS would reduce operational overhead.

---

# Common AI Follow-up Questions

### Why use an ALB with Kubernetes?

An ALB provides external access, health checks, SSL termination, and Layer 7 routing before traffic reaches Kubernetes services or an Ingress controller.

---

### Why is CloudTrail important?

CloudTrail records AWS API activity, making it possible to audit changes, investigate incidents, and satisfy compliance requirements.

---

### Why use ECR?

ECR integrates with IAM, securely stores container images, and works seamlessly with AWS compute services.

---

### How would you secure an AWS environment?

- Apply least-privilege IAM policies.
- Use IAM Roles instead of long-term access keys.
- Store secrets in Secrets Manager.
- Enable CloudTrail for auditing.
- Encrypt data at rest and in transit.
- Restrict network access with Security Groups and private subnets.
- Keep systems patched and monitored.

---

# AWS Production Architecture

```
Users
    ↓
Route 53
    ↓
Application Load Balancer
    ↓
Auto Scaling Group
    ↓
EC2 / Kubernetes Nodes
    ↓
Application
    ↓
RDS
    ↓
EBS

Container Images
    ↓
Amazon ECR

Monitoring
    ↓
CloudWatch
Prometheus
Grafana

Secrets
    ↓
Secrets Manager

Infrastructure
    ↓
Terraform

Configuration
    ↓
Ansible
```
