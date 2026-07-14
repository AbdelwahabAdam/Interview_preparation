# Chapter 3 — Terraform (Infrastructure as Code)

---

# Section 1

# Infrastructure as Code (IaC)

---

## Q109

### What is Infrastructure as Code (IaC)?

### Excellent Interview Answer

Infrastructure as Code (IaC) is the practice of provisioning and managing infrastructure using machine-readable configuration files instead of manually creating resources through a cloud provider's web console.

With IaC, infrastructure becomes:

- Version controlled
- Repeatable
- Automated
- Auditable
- Consistent across environments

Instead of manually creating an EC2 instance, VPC, and Security Group through the AWS Console, Terraform defines these resources in code and creates them automatically.

---

### Why is IaC important?

Without IaC:

- Manual errors are common.
- Infrastructure drifts over time.
- Reproducing environments is difficult.
- Disaster recovery is slow.

With IaC:

- Infrastructure is reproducible.
- Changes are reviewed using Git.
- Teams collaborate more effectively.
- Deployments become consistent and predictable.

---

### Common IaC Tools

- Terraform
- AWS CloudFormation
- Pulumi
- Azure Bicep
- Ansible (configuration management, not pure provisioning)

---

## Q110

What is Terraform?

### Excellent Interview Answer

Terraform is an open-source Infrastructure as Code tool developed by HashiCorp.

It allows engineers to define cloud and on-premises infrastructure using a declarative language called HCL (HashiCorp Configuration Language).

Terraform compares the desired infrastructure with the current infrastructure and determines the actions required to reconcile them.

---

Example

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.small"
}
```

Running:

```bash
terraform apply
```

creates the EC2 instance.

---

### Why Terraform instead of manually using AWS?

Terraform provides:

- Automation
- Version control
- Reproducibility
- Multi-cloud support
- Dependency management
- Execution plans before changes

---

## Q111

Is Terraform imperative or declarative?

### Excellent Interview Answer

Terraform is **declarative**.

You specify the desired end state, and Terraform determines how to reach it.

Example:

You declare:

> "I want one EC2 instance."

Terraform determines:

- Whether it already exists
- Whether it should be created
- Whether it should be modified
- Whether nothing needs to be done

---

## Q112

Explain Terraform Architecture.

Excellent Interview Answer

Terraform consists of:

```
Terraform CLI

        │

        ▼

Terraform Core

        │

        ▼

Provider Plugins

        │

        ▼

Cloud APIs
```

### Terraform Core

Responsible for:

- Reading configuration
- Creating dependency graph
- Comparing state
- Planning execution
- Managing state

---

### Providers

Providers allow Terraform to communicate with external systems.

Examples:

- AWS
- Azure
- Google Cloud
- Kubernetes
- Docker
- GitHub
- DigitalOcean

Example

```hcl
provider "aws" {
  region = "eu-central-1"
}
```

---

## Q113

What is a Provider?

### Excellent Interview Answer

A Provider is a plugin that allows Terraform to manage a specific platform.

Examples:

- AWS Provider
- AzureRM Provider
- Google Provider
- Kubernetes Provider
- Docker Provider

Without a provider, Terraform cannot communicate with external APIs.

---

## Q114

What is a Resource?

### Excellent Interview Answer

A Resource represents a piece of infrastructure managed by Terraform.

Examples:

- EC2 Instance
- S3 Bucket
- IAM Role
- Security Group
- VPC

Example:

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "company-logs"
}
```

---

## Q115

What is a Data Source?

### Excellent Interview Answer

A Data Source allows Terraform to read existing infrastructure without creating it.

Example:

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true

  owners = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/*"]
  }
}
```

Terraform retrieves the latest Ubuntu AMI instead of hardcoding its ID.

---

### Resource vs Data Source

| Resource | Data Source |
|-----------|-------------|
| Creates or manages infrastructure | Reads existing infrastructure |
| Changes state | Read-only |

---

## Q116

What is HCL?

### Excellent Interview Answer

HCL (HashiCorp Configuration Language) is Terraform's declarative language.

It is designed to be:

- Human-readable
- Easy to write
- Machine-readable

Example:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.small"
}
```

---

## Q117

Explain the Terraform Workflow.

### Excellent Interview Answer

The typical workflow is:

```
Write Code

↓

terraform init

↓

terraform validate

↓

terraform fmt

↓

terraform plan

↓

terraform apply

↓

terraform destroy (optional)
```

Each command has a specific purpose.

---

## Q118

What does `terraform init` do?

### Excellent Interview Answer

`terraform init` initializes a Terraform working directory.

It:

- Downloads required providers
- Downloads modules
- Creates the `.terraform` directory
- Initializes the backend

It does **not** create infrastructure.

---

## Q119

What does `terraform validate` do?

Checks whether the Terraform configuration is syntactically and structurally valid.

It does **not** contact the cloud provider.

---

## Q120

What does `terraform fmt` do?

Formats Terraform files according to the standard HCL style.

Useful for:

- Readability
- Team consistency
- CI pipelines

---

## Q121

What does `terraform plan` do?

### Excellent Interview Answer

`terraform plan` compares:

- Desired state (configuration files)
- Current state (Terraform state + provider)

It produces an execution plan showing:

- Resources to create
- Resources to update
- Resources to destroy

No infrastructure changes are made.

---

## Q122

What does `terraform apply` do?

Applies the execution plan and creates, modifies, or deletes infrastructure.

Before applying, Terraform displays the planned changes for confirmation (unless auto-approve is used).

---

## Q123

What does `terraform destroy` do?

Destroys all infrastructure managed by the current Terraform configuration.

Example:

```bash
terraform destroy
```

This removes managed resources but does not affect infrastructure outside Terraform's state.

---

# Palm Project Question

## Q124

Explain how you used Terraform in your Palm project.

### Model Answer

> I used Terraform to provision the base infrastructure on AWS. My configuration created an EC2 instance, an S3 bucket for storage, IAM resources, and networking-related components. Terraform allowed me to recreate the environment consistently and store the infrastructure definition in Git. After provisioning, Ansible configured the EC2 instance by installing Docker, K3s, Helm, Jenkins, Prometheus, Grafana, Alertmanager, NGINX Ingress, and cert-manager before deploying the application.

---

# Common AI Follow-up Questions

### Why is Terraform declarative?

Because you define the desired infrastructure, and Terraform calculates the actions required to achieve that state rather than executing imperative step-by-step instructions.

---

### Why is `terraform plan` important?

It provides a preview of infrastructure changes before they are applied, helping prevent accidental modifications or deletions.

---

### Can Terraform manage existing infrastructure?

Yes. It can read existing infrastructure through **data sources**, and it can also manage existing resources by importing them into the Terraform state.

---

### Why use Terraform instead of CloudFormation?

Terraform is cloud-agnostic and supports multiple providers, allowing a single workflow across AWS, Azure, GCP, Kubernetes, DigitalOcean, GitHub, and many other platforms. CloudFormation is specific to AWS.

---

# Quick Command Review

```bash
terraform init
terraform validate
terraform fmt
terraform plan
terraform apply
terraform destroy
terraform output
terraform show
terraform version
```



# Chapter 3 — Terraform

# Part 2 — State, Variables, Modules & Best Practices

---

# Section 2

# Variables

---

## Q125

### What are Variables?

### Excellent Interview Answer

Variables allow Terraform configurations to be reusable and configurable.

Instead of hardcoding values such as the AWS region or EC2 instance type, variables make these values dynamic.

Example:

```hcl
variable "instance_type" {
  type    = string
  default = "t3.small"
}

resource "aws_instance" "web" {
  instance_type = var.instance_type
}
```

Now the instance type can be changed without modifying the resource block.

---

### Why use variables?

- Reusable code
- Environment-specific values
- Cleaner configuration
- Easier maintenance

---

## Q126

How can variables receive values?

Terraform supports several methods, including:

1. Default values
2. `terraform.tfvars`
3. `*.auto.tfvars`
4. Environment variables (`TF_VAR_*`)
5. Command-line flags (`-var`)
6. CI/CD pipeline variables

---

Example

```bash
terraform apply \
-var="instance_type=t3.large"
```

---

# Section 3

# Outputs

---

## Q127

What are Outputs?

Excellent Interview Answer

Outputs expose values after Terraform completes.

Example:

```hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

After `terraform apply`:

```
public_ip = 18.xx.xx.xx
```

Outputs are useful for:

- Passing values to other modules
- CI/CD pipelines
- Displaying important information

---

Command

```bash
terraform output
```

---

# Section 4

# Locals

---

## Q128

What are Locals?

Excellent Interview Answer

Locals define reusable expressions within a Terraform configuration.

Instead of repeating the same value multiple times, define it once.

Example:

```hcl
locals {
  project_name = "palm"
}

resource "aws_s3_bucket" "logs" {
  bucket = "${local.project_name}-logs"
}
```

---

Variable vs Local

| Variable | Local |
|-----------|-------|
| Input from user | Internal calculated value |
| Configurable | Not configurable externally |

---

# Section 5

# Expressions & Functions

---

## Q129

What are Terraform Functions?

Excellent Interview Answer

Functions manipulate values within Terraform.

Examples:

```hcl
upper()

lower()

length()

join()

split()

lookup()

file()

jsonencode()

timestamp()
```

Example

```hcl
upper(var.environment)
```

Returns:

```
PRODUCTION
```

---

# Section 6

# Dependency Graph

---

## Q130

How does Terraform know the order of resource creation?

Excellent Interview Answer

Terraform automatically builds a dependency graph.

Example:

```hcl
resource "aws_security_group" "web" {}

resource "aws_instance" "web" {
  vpc_security_group_ids = [
    aws_security_group.web.id
  ]
}
```

Terraform detects that the EC2 instance depends on the Security Group and creates the Security Group first.

---

Question

Can dependencies be explicit?

Yes.

Using:

```hcl
depends_on = [
  aws_security_group.web
]
```

---

## Q131

When should you use `depends_on`?

Excellent Interview Answer

Only when Terraform cannot infer the dependency automatically.

Example:

```hcl
depends_on = [
  aws_iam_role_policy_attachment.ec2
]
```

Avoid unnecessary `depends_on` because Terraform already detects most dependencies through references.

---

# Section 7

# Terraform State

This is one of the most important interview topics.

---

## Q132

What is the Terraform State file?

Excellent Interview Answer

Terraform stores the current state of managed infrastructure in the **state file**, typically named:

```
terraform.tfstate
```

The state file maps Terraform resources to real infrastructure.

Terraform uses it to determine:

- What already exists
- What needs to change
- What should be deleted

Without the state file, Terraform cannot accurately manage infrastructure.

---

## Q133

Why is the state file important?

It allows Terraform to:

- Detect drift
- Track resource IDs
- Improve performance
- Build execution plans

---

## Q134

Is the state file sensitive?

Yes.

It may contain:

- Resource IDs
- Public IPs
- Database endpoints
- IAM ARNs
- Potentially secrets (depending on configuration)

Never commit the state file to Git.

---

## Q135

What is Infrastructure Drift?

Excellent Interview Answer

Infrastructure drift occurs when someone manually changes infrastructure outside Terraform.

Example:

Terraform created:

```
t3.small
```

An engineer manually changes it in AWS to:

```
t3.large
```

Terraform now detects a difference between:

Desired state

↓

Actual infrastructure

During the next `terraform plan`.

---

# Section 8

# Remote State

---

## Q136

Why use Remote State?

Excellent Interview Answer

Storing the state locally is risky because:

- Team members cannot share it.
- It can be lost if a laptop fails.
- Concurrent changes may corrupt it.

Instead, teams store state remotely.

Common backends:

- AWS S3
- Azure Storage
- Google Cloud Storage
- Terraform Cloud

---

Question

How do teams prevent simultaneous changes?

State locking.

---

## Q137

What is State Locking?

Excellent Interview Answer

State locking prevents multiple users from modifying the same infrastructure simultaneously.

Example:

Developer A

↓

State Locked

↓

Developer B

↓

Must wait

Without locking, the state file could become corrupted.

---

AWS Example

S3

+

DynamoDB

Used together.

S3 stores the state.

DynamoDB manages the lock.

---

# Section 9

# Backends

---

## Q138

What is a Backend?

Excellent Interview Answer

A backend defines where Terraform stores its state.

Example

```hcl
terraform {

  backend "s3" {

    bucket = "terraform-state"

    key = "prod/terraform.tfstate"

    region = "eu-central-1"

  }

}
```

---

Local Backend

State stored locally.

Remote Backend

State stored remotely.

Production systems almost always use remote backends.

---

# Section 10

# Workspaces

---

## Q139

What are Workspaces?

Excellent Interview Answer

Workspaces allow multiple state files from the same Terraform configuration.

Example

```
dev

staging

production
```

Each workspace maintains its own state.

---

Commands

```bash
terraform workspace list

terraform workspace new prod

terraform workspace select prod
```

---

Question

Should workspaces replace separate repositories?

Usually no.

Large organizations often keep production in separate repositories for stronger isolation.

---

# Section 11

# Modules

---

## Q140

What is a Module?

Excellent Interview Answer

A Module is a reusable collection of Terraform resources.

Instead of duplicating infrastructure code,

create it once.

Reuse everywhere.

---

Example

```
modules/

ec2/

vpc/

rds/
```

---

Question

Benefits

- Reusability
- Consistency
- Easier maintenance
- Cleaner code
- Team collaboration

---

Example

```hcl
module "network" {

  source = "./modules/vpc"

}
```

---

## Q141

Root Module vs Child Module

Root Module

Main configuration.

Child Module

Imported module.

---

# Section 12

# Count vs for_each

---

## Q142

Difference

`count`

`for_each`

Excellent Interview Answer

`count`

Uses numeric indexes.

Example

```hcl
count = 3
```

Resources

```
server[0]

server[1]

server[2]
```

---

`for_each`

Uses keys.

Example

```hcl
for_each = toset([
  "dev",
  "prod"
])
```

Resources

```
dev

prod
```

`for_each` is generally preferred for collections with stable identifiers because it avoids index shifting when elements are added or removed.

---

# Section 13

# Lifecycle Rules

---

## Q143

What is the Lifecycle block?

Excellent Interview Answer

The lifecycle block customizes how Terraform manages resources.

Example

```hcl
lifecycle {

  prevent_destroy = true

}
```

Useful options

- prevent_destroy
- create_before_destroy
- ignore_changes

---

Example

```hcl
ignore_changes = [
  tags
]
```

Terraform ignores external changes to tags.

---

# Section 14

# Import

---

## Q144

Can Terraform manage existing infrastructure?

Yes.

Import the resource into Terraform state.

Example

```bash
terraform import aws_instance.web i-0123456789
```

After importing,

write the corresponding Terraform configuration to match the existing resource.

---

# Palm Project Question

## Q145

Why would you use a remote backend in your Palm project?

### Model Answer

> A remote backend allows multiple engineers or CI/CD pipelines to safely manage the same infrastructure. Storing the state in Amazon S3 with DynamoDB state locking prevents concurrent modifications, protects against local data loss, and keeps infrastructure management consistent across the team.

---

# Common AI Follow-up Questions

### Why should the state file never be committed to Git?

Because it can contain sensitive infrastructure information and creates conflicts when multiple people modify it. Production teams store it in a secure remote backend.

---

### Why are modules important?

Modules reduce duplication, improve consistency, and make infrastructure easier to maintain. For example, a reusable VPC module can be used across development, staging, and production.

---

### When would you use `count` instead of `for_each`?

Use `count` when creating a fixed number of identical resources. Use `for_each` when each resource has a unique identity or configuration.

---

### What happens if someone manually changes an AWS resource?

Terraform detects the difference during `terraform plan` and proposes changes to bring the infrastructure back to the desired state, unless those changes are intentionally ignored with lifecycle rules.

---

# Essential Terraform Commands

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
terraform show
terraform output
terraform state list
terraform state show <resource>
terraform import
terraform workspace list
terraform workspace select <name>
```


# Chapter 3 — Terraform

# Part 3 — Advanced Terraform & Production Scenarios

---

# Section 15

# Provisioners

> **Interview Note:** Provisioners are supported, but HashiCorp recommends avoiding them whenever possible because they make infrastructure less predictable. Prefer cloud-init, user data, configuration management (Ansible), or image baking.

---

## Q146

### What are Provisioners?

### Excellent Interview Answer

Provisioners execute scripts or commands during resource creation or destruction.

Examples:

- Install software
- Copy files
- Execute shell commands

However, they should only be used as a last resort.

---

### Types of Provisioners

- local-exec
- remote-exec
- file

---

## Q147

What is `local-exec`?

Excellent Interview Answer

`local-exec` runs a command on the machine where Terraform is executed.

Example:

```hcl
provisioner "local-exec" {
  command = "echo EC2 Created"
}
```

The command runs on your laptop or CI runner, **not** on the EC2 instance.

---

## Q148

What is `remote-exec`?

Excellent Interview Answer

`remote-exec` connects to the remote machine (typically over SSH or WinRM) and executes commands there.

Example:

```hcl
provisioner "remote-exec" {

  inline = [
    "sudo apt update",
    "sudo apt install -y nginx"
  ]

}
```

---

Interview Question

Would you install software using `remote-exec`?

Model Answer

> In production I prefer cloud-init (user data), immutable images (such as Packer-built AMIs), or Ansible after provisioning. These approaches are more repeatable and easier to maintain than Terraform provisioners.

---

# Section 16

# Null Resource

---

## Q149

What is a `null_resource`?

Excellent Interview Answer

A `null_resource` represents no actual infrastructure.

It is commonly used to execute actions such as scripts or automation when dependencies change.

Example:

```hcl
resource "null_resource" "deploy" {

  triggers = {
    version = var.app_version
  }

}
```

When `app_version` changes,

Terraform recreates the `null_resource`.

---

# Section 17

# Dynamic Blocks

---

## Q150

What are Dynamic Blocks?

Excellent Interview Answer

Dynamic blocks allow Terraform to generate nested configuration blocks programmatically.

Useful when the number of nested blocks is not known in advance.

Example:

```hcl
dynamic "ingress" {
  for_each = var.rules

  content {
    from_port = ingress.value.from
    to_port   = ingress.value.to
    protocol  = "tcp"
  }
}
```

This avoids duplicating similar configuration.

---

# Section 18

# Conditional Expressions

---

## Q151

How do conditionals work?

Example:

```hcl
instance_type = var.production ?
"t3.large" :
"t3.micro"
```

If production is true,

Terraform selects

```
t3.large
```

Otherwise

```
t3.micro
```

---

# Section 19

# Resource Replacement

---

## Q152

What happens if a resource requires replacement?

Excellent Interview Answer

Some configuration changes cannot be applied in place.

Terraform plans to:

1. Destroy the old resource.
2. Create a new resource.

Unless lifecycle rules such as `create_before_destroy` are configured.

---

## Q153

What does `create_before_destroy` do?

Example:

```hcl
lifecycle {
  create_before_destroy = true
}
```

Terraform creates the replacement resource first, then destroys the old one.

This helps minimize downtime.

---

# Section 20

# Replacing Resources

---

## Q154

How do you force Terraform to recreate a resource?

Modern approach:

```bash
terraform apply -replace=aws_instance.web
```

This tells Terraform to replace the specified resource during the apply operation.

---

# Section 21

# Multi-Provider

---

## Q155

Can Terraform manage multiple cloud providers?

Excellent Interview Answer

Yes.

Terraform is provider-agnostic.

Example:

```hcl
provider "aws" {
  region = "eu-central-1"
}

provider "azurerm" {
  features {}
}
```

Terraform can provision resources across AWS, Azure, GCP, Kubernetes, GitHub, DigitalOcean, and many other platforms in the same project when appropriate.

---

# Section 22

# Terraform and CI/CD

---

## Q156

How is Terraform used in CI/CD?

Excellent Interview Answer

Typical pipeline:

```
Git Push

↓

CI Pipeline

↓

terraform fmt -check

↓

terraform validate

↓

terraform plan

↓

Manual Approval (Production)

↓

terraform apply
```

Best practices:

- Run plans automatically.
- Require approvals before production applies.
- Store state remotely.
- Use service accounts or IAM roles instead of personal credentials.

---

## Q157

Should `terraform apply` run automatically on every commit?

Excellent Interview Answer

Usually:

- Development: can be automated depending on team practices.
- Production: typically requires an approval step after reviewing the plan.

This reduces the risk of unintended infrastructure changes.

---

# Section 23

# State Troubleshooting

---

## Q158

Terraform says a resource already exists.

What do you do?

Excellent Interview Answer

Possible causes:

- Resource created manually.
- Resource exists but is not in Terraform state.

Solutions:

- Import the resource into state:

```bash
terraform import ...
```

- Or remove and recreate it if appropriate.

---

## Q159

Terraform wants to recreate everything.

Possible causes:

- Wrong state file.
- Backend misconfiguration.
- Changed resource identifiers.
- Workspace mismatch.

Always review the execution plan before applying.

---

# Section 24

# Common Production Scenarios

---

## Q160

Your `terraform apply` fails halfway through.

What happens?

Excellent Interview Answer

Terraform records successfully created resources in the state.

After fixing the issue,

running `terraform apply` again continues reconciling toward the desired state instead of recreating everything.

---

## Q161

What if someone deletes an EC2 instance manually?

Excellent Interview Answer

During the next `terraform plan`,

Terraform detects that the managed resource is missing and proposes recreating it to match the desired configuration.

---

## Q162

How do you protect critical resources from accidental deletion?

Use:

```hcl
lifecycle {
  prevent_destroy = true
}
```

This causes Terraform to fail rather than destroy the resource.

---

# Section 25

# Best Practices

---

## Q163

Terraform Production Best Practices

Excellent Interview Answer

- Store state remotely.
- Enable state locking.
- Never commit state files to Git.
- Use modules.
- Use variables instead of hardcoding values.
- Keep environments isolated.
- Review every execution plan.
- Use least-privilege IAM permissions.
- Keep Terraform versions consistent across the team.
- Separate infrastructure code from application code when appropriate.

---

# Palm Project Questions

---

## Q164

Why did you use Terraform before Ansible?

### Model Answer

> Terraform is responsible for provisioning infrastructure such as EC2 instances, IAM resources, networking, and storage. Once the infrastructure exists, Ansible connects to those servers to configure the operating system, install software, and deploy applications. Terraform creates the servers; Ansible configures them.

---

## Q165

Could Terraform install Docker and Kubernetes instead of Ansible?

### Excellent Answer

Technically yes, using provisioners or cloud-init.

However, configuration management is better handled by Ansible because it is idempotent, easier to maintain, and designed specifically for software configuration. Terraform should focus on provisioning infrastructure.

---

## Q166

Describe your Terraform workflow in the Palm project.

### Model Answer

> I wrote Terraform configuration to provision AWS infrastructure, including the EC2 instance, S3 bucket, IAM resources, and networking. After running `terraform init`, `terraform validate`, and `terraform plan`, I applied the configuration. Once the infrastructure was available, I executed Ansible to install K3s, Docker, Helm, Jenkins, Prometheus, Grafana, Alertmanager, NGINX Ingress, and cert-manager, then deployed the application with Helm.

---

# Common AI Follow-up Questions

### Why is Terraform declarative instead of imperative?

Because engineers define the desired infrastructure, and Terraform determines the sequence of operations required to reach that state.

---

### Why shouldn't Terraform be used as a configuration management tool?

Terraform excels at provisioning infrastructure, while tools like Ansible specialize in configuring operating systems and applications. Separating these responsibilities improves maintainability and follows each tool's strengths.

---

### Why is a remote backend important in a team?

It enables collaboration, prevents state conflicts through locking, protects the state from local machine failures, and provides a single source of truth.

---

### What is the biggest mistake teams make with Terraform?

Common mistakes include:

- Committing state files to Git.
- Skipping `terraform plan`.
- Granting excessive IAM permissions.
- Hardcoding values instead of using variables.
- Not using modules for reusable infrastructure.

---

# Terraform Rapid Review

Remember this flow:

```
Write HCL
    ↓
terraform init
    ↓
terraform validate
    ↓
terraform fmt
    ↓
terraform plan
    ↓
Review Changes
    ↓
terraform apply
    ↓
Infrastructure Created
    ↓
terraform destroy (when needed)
```
