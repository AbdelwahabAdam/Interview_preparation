
# Chapter 5 — Jenkins & CI/CD

# Part 1 — CI/CD Fundamentals and Jenkins Architecture

---

# Section 1

# CI/CD

---

## Q209

### What is CI/CD?

### Excellent Interview Answer

CI/CD stands for **Continuous Integration** and **Continuous Delivery/Deployment**.

It is a set of practices that automate building, testing, and deploying software.

Instead of manually deploying applications, every code change passes through an automated pipeline.

Typical stages include:

- Source Control
- Build
- Test
- Package
- Security Scan
- Push Artifact
- Deploy
- Verify

---

## Q210

### What is Continuous Integration (CI)?

Excellent Interview Answer

Continuous Integration is the practice of frequently merging code changes into a shared repository.

Every commit automatically triggers:

- Code checkout
- Dependency installation
- Unit tests
- Static analysis
- Build

The goal is to detect problems early.

---

## Q211

### What is Continuous Delivery?

Excellent Interview Answer

Continuous Delivery means every successful build is ready for deployment.

The deployment to production still requires a manual approval.

Pipeline:

```
Git Push

↓

Build

↓

Test

↓

Package

↓

Ready for Production

↓

Manual Approval

↓

Deploy
```

---

## Q212

### What is Continuous Deployment?

Excellent Interview Answer

Continuous Deployment automatically deploys every successful build to production without manual approval.

Pipeline:

```
Git Push

↓

Build

↓

Test

↓

Deploy

↓

Production
```

---

### Delivery vs Deployment

| Continuous Delivery | Continuous Deployment |
|----------------------|------------------------|
| Manual approval before production | Fully automatic deployment |
| More common in enterprises | Common in mature DevOps organizations |

---

# Section 2

# Jenkins

---

## Q213

### What is Jenkins?

Excellent Interview Answer

Jenkins is an open-source automation server used to implement CI/CD pipelines.

It automates:

- Building applications
- Running tests
- Building Docker images
- Publishing artifacts
- Deploying applications
- Executing infrastructure automation

---

## Q214

Why is Jenkins popular?

Advantages

- Open source
- Huge plugin ecosystem
- Pipeline as Code
- Integrates with GitHub, GitLab, Docker, Kubernetes, Terraform, Ansible
- Highly customizable

---

# Section 3

# Jenkins Architecture

---

## Q215

Explain Jenkins Architecture.

### Excellent Interview Answer

```
Developer

↓

Git Push

↓

GitHub

↓

Webhook

↓

Jenkins Controller

↓

Pipeline

↓

Agents

↓

Build

↓

Deploy
```

---

### Components

Controller

Coordinates jobs, scheduling, credentials, plugins, and pipeline execution.

Agents

Execute builds and deployment tasks.

Repositories

Store source code.

Artifacts

Docker images or build outputs.

---

## Q216

What is a Jenkins Controller?

The Controller:

- Schedules builds
- Stores job configurations
- Manages plugins
- Coordinates agents
- Stores credentials

---

## Q217

What is a Jenkins Agent?

Excellent Interview Answer

Agents execute pipeline steps.

Large organizations use multiple agents to:

- Parallelize builds
- Support different operating systems
- Isolate workloads
- Scale CI infrastructure

---

Question

Why not run everything on the controller?

Because:

- Better scalability
- Better security
- Fault isolation
- Improved performance

---

# Section 4

# Pipelines

---

## Q218

What is a Jenkins Pipeline?

Excellent Interview Answer

A Pipeline defines the CI/CD workflow as code.

Typical stages include:

- Checkout
- Build
- Test
- Package
- Deploy

Pipelines are stored in source control using a `Jenkinsfile`.

---

## Q219

Declarative vs Scripted Pipeline

Declarative

Simpler syntax

Recommended for most projects

Scripted

More flexible

Uses Groovy programming

---

### Example

```groovy
pipeline {

    agent any

    stages {

        stage('Build') {

            steps {

                echo 'Building'

            }

        }

    }

}
```

---

# Section 5

# Jenkinsfile

---

## Q220

What is a Jenkinsfile?

Excellent Interview Answer

A Jenkinsfile defines the entire pipeline in code.

Benefits:

- Version controlled
- Reproducible
- Reviewable
- Consistent across environments

Stored in the application's Git repository.

---

## Q221

Typical Pipeline Stages

```
Checkout

↓

Build

↓

Test

↓

Docker Build

↓

Docker Push

↓

Deploy

↓

Verify
```

---

# Section 6

# Webhooks

---

## Q222

What is a Webhook?

Excellent Interview Answer

A Webhook allows GitHub (or another Git provider) to notify Jenkins immediately after a push.

Instead of polling every few minutes,

GitHub sends an HTTP request to Jenkins.

```
Git Push

↓

GitHub

↓

Webhook

↓

Jenkins

↓

Pipeline Starts
```

---

Benefits

- Faster builds
- Lower server load
- Real-time automation

---

# Section 7

# Credentials

---

## Q223

How should credentials be stored in Jenkins?

Excellent Interview Answer

Credentials should be stored in the Jenkins Credentials Store.

Examples:

- SSH Keys
- GitHub Tokens
- Docker Registry Credentials
- Cloud Credentials
- API Keys

Never hardcode credentials inside a Jenkinsfile.

---

# Section 8

# Environment Variables

---

## Q224

How are environment variables used?

Example:

```groovy
environment {

    REGISTRY = "docker.io"

}
```

Variables can be referenced throughout the pipeline.

---

# Section 9

# Parallel Stages

---

## Q225

Why use Parallel Stages?

Excellent Interview Answer

Parallel execution reduces pipeline duration.

Example

```
Build

↓

Unit Tests

Integration Tests

Security Scan

↓

Deploy
```

All three tasks run simultaneously.

---

# Section 10

# Post Actions

---

## Q226

What are Post Actions?

Post actions run after the pipeline finishes.

Examples:

- Archive artifacts
- Send notifications
- Cleanup
- Publish reports

Example

```groovy
post {

    success {

        echo "Deployment succeeded"

    }

    failure {

        echo "Deployment failed"

    }

}
```

---

# Palm Project Questions

---

## Q227

Describe your Jenkins pipeline.

### Model Answer

> My Jenkins pipeline begins when a GitHub push triggers a webhook. Jenkins checks out the latest code, builds Docker images for the frontend and backend, pushes those images to the container registry, updates the Helm deployment, and deploys the application to the K3s cluster. After deployment, Kubernetes performs rolling updates, while Prometheus and Grafana monitor the application's health.

---

## Q228

Why did you choose Jenkins?

### Model Answer

> Jenkins integrates well with Docker, Kubernetes, Terraform, Ansible, and GitHub. It supports Pipeline as Code using a Jenkinsfile, has a mature plugin ecosystem, and is flexible enough to automate the complete deployment workflow.

---

## Q229

Why store the pipeline in Git?

### Model Answer

> Keeping the Jenkinsfile in Git provides version control, peer review, reproducibility, and ensures the pipeline evolves alongside the application code.

---

# Common AI Follow-up Questions

### Why are webhooks better than polling?

Webhooks trigger builds immediately after a Git event, reducing latency and unnecessary requests compared to periodic polling.

---

### Why are agents used?

Agents distribute workloads, enable parallel execution, isolate builds, and allow different environments for different jobs.

---

### What is the purpose of a Jenkinsfile?

It defines the CI/CD pipeline as code, making it version-controlled, reproducible, and easier to maintain.

---

### What is the difference between CI and CD?

CI focuses on integrating and validating code changes through automated builds and tests. CD extends this by preparing or automatically deploying validated builds to target environments.

---

# Essential Jenkins Concepts

```
Developer
    ↓
Git Push
    ↓
Webhook
    ↓
Jenkins Controller
    ↓
Pipeline
    ↓
Agent
    ↓
Build
    ↓
Docker Image
    ↓
Registry
    ↓
Deploy
    ↓
Kubernetes
```




# Chapter 5 — Jenkins & CI/CD

# Part 2 — Advanced Pipelines, Docker, Kubernetes & Production CI/CD

---

# Section 11

# Building Docker Images

---

## Q230

### How do you build a Docker image in Jenkins?

### Excellent Interview Answer

Jenkins typically executes Docker commands as part of a pipeline.

Example:

```groovy
stage('Build Docker Image') {
    steps {
        sh 'docker build -t palm-backend:${BUILD_NUMBER} ./backend'
    }
}
```

After building, the image is tagged and prepared for publishing.

---

## Q231

How do you push Docker images to a registry?

Example:

```groovy
stage('Push Image') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub',
            usernameVariable: 'USER',
            passwordVariable: 'PASS'
        )]) {
            sh '''
                echo $PASS | docker login -u $USER --password-stdin
                docker push palm-backend:${BUILD_NUMBER}
            '''
        }
    }
}
```

Best practice: use Jenkins Credentials rather than hardcoding usernames or passwords.

---

# Section 12

# Multi-stage Pipelines

---

## Q232

What is a Multi-stage Pipeline?

### Excellent Interview Answer

A multi-stage pipeline divides the software delivery process into logical stages.

Typical production pipeline:

```
Checkout
    ↓
Install Dependencies
    ↓
Lint
    ↓
Unit Tests
    ↓
Build
    ↓
Docker Build
    ↓
Security Scan
    ↓
Push Image
    ↓
Deploy
    ↓
Smoke Tests
```

Each stage has a clear responsibility and can fail independently.

---

# Section 13

# Pipeline Parameters

---

## Q233

What are Pipeline Parameters?

Excellent Interview Answer

Parameters allow users to customize pipeline execution.

Examples:

- Environment (dev, staging, production)
- Image tag
- Branch name
- Deployment strategy

Example:

```groovy
parameters {
    choice(
        name: 'ENV',
        choices: ['dev', 'staging', 'prod']
    )
}
```

---

# Section 14

# Shared Libraries

---

## Q234

What are Jenkins Shared Libraries?

Excellent Interview Answer

Shared Libraries allow common pipeline logic to be reused across multiple Jenkinsfiles.

Instead of copying deployment logic into many projects, organizations centralize it.

Benefits:

- Less duplication
- Easier maintenance
- Standardized pipelines

---

# Section 15

# Credentials Binding

---

## Q235

How do you securely use credentials?

Excellent Interview Answer

Jenkins Credentials Binding injects secrets into the pipeline only while needed.

Example:

```groovy
withCredentials([
    string(
        credentialsId: 'aws-token',
        variable: 'TOKEN'
    )
]) {
    sh 'echo Using secure credential'
}
```

Secrets should never be echoed to logs.

---

# Section 16

# Blue Ocean

---

## Q236

What is Blue Ocean?

Excellent Interview Answer

Blue Ocean is a modern Jenkins interface that provides:

- Visual pipeline view
- Stage status
- Parallel execution visualization
- Easier debugging

It improves usability but is optional.

---

# Section 17

# Jenkins on Kubernetes

---

## Q237

Why run Jenkins on Kubernetes?

Excellent Interview Answer

Running Jenkins on Kubernetes provides:

- High availability
- Elastic build agents
- Better resource utilization
- Easier upgrades
- Containerized infrastructure

Dynamic agents can be created for each build and removed afterward.

---

# Section 18

# Dynamic Agents

---

## Q238

What are Dynamic Agents?

Excellent Interview Answer

Instead of keeping build agents running permanently, Jenkins can create temporary Kubernetes Pods for each build.

Benefits:

- Lower resource usage
- Clean build environments
- Better scalability
- Isolation between jobs

---

# Section 19

# Jenkins Security

---

## Q239

How do you secure Jenkins?

Excellent Interview Answer

Production Jenkins servers should:

- Use HTTPS
- Integrate with LDAP/OAuth if available
- Enforce Role-Based Access Control
- Store secrets in the Credentials Store
- Keep plugins updated
- Limit administrator accounts
- Restrict agent permissions
- Enable regular backups

---

# Section 20

# Rollback

---

## Q240

How would you roll back a failed deployment?

Excellent Interview Answer

The rollback mechanism depends on the deployment strategy.

With Helm:

```bash
helm rollback palm 2
```

With Kubernetes Deployments:

```bash
kubectl rollout undo deployment/backend
```

The CI/CD pipeline should stop further deployments until the issue is resolved.

---

# Section 21

# Pipeline Optimization

---

## Q241

How can Jenkins pipelines be optimized?

Excellent Interview Answer

- Cache dependencies where appropriate.
- Use parallel stages.
- Build only changed components when possible.
- Reuse Docker layers.
- Use ephemeral build agents.
- Skip unnecessary stages based on conditions.
- Archive artifacts efficiently.

---

# Section 22

# Terraform + Jenkins

---

## Q242

How does Jenkins integrate with Terraform?

Excellent Interview Answer

Typical workflow:

```
Git Push
    ↓
Jenkins
    ↓
terraform fmt
    ↓
terraform validate
    ↓
terraform plan
    ↓
Approval (Production)
    ↓
terraform apply
```

The Terraform state should be stored in a remote backend, and the pipeline should use an IAM role or service account with least-privilege permissions.

---

# Section 23

# Ansible + Jenkins

---

## Q243

How does Jenkins integrate with Ansible?

Excellent Interview Answer

After infrastructure is provisioned, Jenkins can execute:

```bash
ansible-playbook site.yml
```

to configure servers, install software, or deploy applications.

This separates provisioning (Terraform) from configuration (Ansible).

---

# Section 24

# Helm + Jenkins

---

## Q244

How does Jenkins deploy Helm charts?

Example:

```bash
helm upgrade \
--install palm ./helm \
--namespace palm-app
```

If the release already exists, it is upgraded.

Otherwise, it is installed.

---

# Section 25

# Troubleshooting

---

## Q245

The Jenkins pipeline suddenly fails.

What do you check?

### Excellent Interview Answer

Investigate:

- Build logs
- Agent connectivity
- Credentials
- Git repository access
- Registry authentication
- Kubernetes cluster health
- Network connectivity
- Recent code changes

Always identify the first failing stage before making changes.

---

## Q246

Docker build fails.

Possible causes:

- Incorrect Dockerfile
- Missing files in the build context
- Dependency installation failure
- Network issues
- Registry authentication problems

---

## Q247

Deployment succeeds but the application is unavailable.

Checklist:

- Kubernetes Pods
- Deployment status
- Service endpoints
- Ingress configuration
- Readiness probes
- Application logs
- DNS
- TLS certificates

---

# Palm Project Walkthrough

---

## Q248

Walk me through your CI/CD pipeline.

### Model Answer

> A developer pushes code to GitHub, which triggers a Jenkins webhook. Jenkins checks out the latest code, builds Docker images for the frontend and backend, and pushes them to the container registry. Jenkins then updates the Helm release on the K3s cluster. Kubernetes performs a rolling update, replacing Pods gradually without downtime. Prometheus monitors the deployment, Grafana visualizes metrics, and Alertmanager sends alerts if health checks fail.

---

## Q249

Why use Helm instead of applying raw YAML files?

### Model Answer

> Helm provides templating, versioning, reusable charts, and rollback capabilities. It allows environment-specific values without duplicating manifests and simplifies upgrades across development, staging, and production.

---

## Q250

What happens after `git push`?

### Model Answer

```
Git Push
    ↓
GitHub Webhook
    ↓
Jenkins Pipeline Starts
    ↓
Checkout Source Code
    ↓
Run Tests (if configured)
    ↓
Build Docker Images
    ↓
Push Images to Registry
    ↓
helm upgrade --install
    ↓
Kubernetes Rolling Update
    ↓
Readiness Probe Passes
    ↓
Deployment Complete
    ↓
Prometheus Monitors
    ↓
Alertmanager Sends Alerts if Needed
```

---

# Common AI Follow-up Questions

### Why use Jenkins instead of GitHub Actions?

Model Answer

> Jenkins offers extensive customization, supports on-premises environments, has a large plugin ecosystem, and integrates well with enterprise infrastructure. GitHub Actions is tightly integrated with GitHub and is often simpler to manage for GitHub-hosted projects.

---

### Why use Kubernetes agents instead of static agents?

Ephemeral Kubernetes agents provide clean environments, improve scalability, and avoid long-lived build servers accumulating state.

---

### Why should pipelines be stored as code?

Pipeline as Code enables version control, peer review, repeatability, and consistent automation across environments.

---

### What is the biggest CI/CD mistake?

Skipping automated validation and deploying directly to production without testing or reviewing the deployment plan.

---

# Production CI/CD Architecture

```
Developer
    ↓
Git Push
    ↓
GitHub
    ↓
Webhook
    ↓
Jenkins
    ↓
Checkout
    ↓
Tests
    ↓
Docker Build
    ↓
Docker Registry
    ↓
Helm Upgrade
    ↓
Kubernetes
    ↓
Rolling Update
    ↓
Readiness Checks
    ↓
Live Traffic
    ↓
Prometheus
    ↓
Grafana
    ↓
Alertmanager
```
