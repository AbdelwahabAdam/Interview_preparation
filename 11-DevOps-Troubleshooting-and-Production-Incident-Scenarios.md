
# Chapter 11 — DevOps Troubleshooting & Production Incident Scenarios

# Part 1 — Real Production Incidents

---

# Before Every Answer

One of the biggest mistakes candidates make is immediately suggesting a solution.

A senior DevOps engineer should **investigate first, then act**.

A structured troubleshooting process is:

```
1. Gather information

↓

2. Determine the scope

↓

3. Check recent changes

↓

4. Identify the failing component

↓

5. Verify assumptions with evidence

↓

6. Apply the fix

↓

7. Verify recovery

↓

8. Document the incident
```

Never answer:

> "I would restart the server."

Instead answer:

> "I would first determine whether the issue is application, infrastructure, networking, or database related before making changes."

---

# Section 1

# Linux Incidents

---

## Q444

### SSH suddenly stopped working.

How do you troubleshoot?

### Excellent Interview Answer

I would investigate in this order:

1. Can the instance be reached?

```bash
ping
```

2. Is port 22 open?

```bash
nc
telnet
```

3. Security Group / Firewall

4. SSH service

```bash
systemctl status ssh
```

5. Disk full?

```bash
df -h
```

6. Authentication logs

```bash
journalctl -u ssh
```

7. CPU or memory exhaustion

```bash
top
htop
free -h
```

---

## Q445

Server becomes very slow.

Checklist

```bash
top

htop

free -h

iostat

vmstat

df -h

journalctl
```

Look for:

- High CPU
- Memory pressure
- Disk saturation
- OOM kills
- Excessive I/O
- Runaway processes

---

## Q446

Disk becomes full.

Checklist

```bash
df -h

du -sh *

find / -size +1G
```

Common causes

- Logs
- Docker images
- Core dumps
- Backups
- Temporary files

---

# Section 2

# Docker Incidents

---

## Q447

Container keeps restarting.

Checklist

```bash
docker ps

docker logs

docker inspect

docker events
```

Possible causes

- Application crash
- Wrong command
- Missing environment variables
- Database unavailable
- Health check failure

---

## Q448

Docker image builds locally but fails in Jenkins.

Investigate:

- Different Docker version
- Missing build context
- Credentials
- Build arguments
- Permissions
- Network access

Never assume the Dockerfile is the problem without evidence.

---

# Section 3

# Kubernetes Incidents

---

## Q449

Pod is in CrashLoopBackOff.

### Excellent Interview Answer

Check:

```bash
kubectl describe pod

kubectl logs

kubectl get events
```

Possible causes

- Missing ConfigMap
- Missing Secret
- Wrong environment variable
- Database unavailable
- Application exception
- Image issue

---

## Q450

Pod is Pending.

Checklist

```bash
kubectl describe pod
```

Possible reasons

- No available nodes
- Resource requests too high
- PVC unavailable
- Taints
- Node selectors
- Scheduler constraints

---

## Q451

Pods are Running but the application doesn't work.

Check:

- Service
- Endpoints
- Ingress
- DNS
- NetworkPolicy
- Readiness Probe
- Application logs

---

## Q452

Service cannot reach Pods.

Investigate:

```bash
kubectl get svc

kubectl get endpoints

kubectl describe svc
```

Common causes

- Wrong selector
- Wrong labels
- Wrong targetPort
- Pods not Ready

---

## Q453

Ingress returns 404.

Check

- Host
- Path
- Backend Service
- IngressClass
- NGINX logs
- DNS

---

## Q454

Deployment rollout is stuck.

Commands

```bash
kubectl rollout status

kubectl describe deployment
```

Possible causes

- Failed readiness probe
- Image pull error
- Scheduling problem
- Resource limits

---

# Section 4

# Terraform Incidents

---

## Q455

Terraform apply fails.

Checklist

```bash
terraform validate

terraform plan
```

Investigate

- Credentials
- Provider version
- State
- Syntax
- Cloud quotas
- IAM permissions

---

## Q456

Terraform state is corrupted.

Best practices

- Remote backend
- Versioned S3 bucket
- DynamoDB locking
- State backups

Never manually edit the state file unless absolutely necessary.

---

# Section 5

# Ansible Incidents

---

## Q457

Playbook fails on one server.

Check

```bash
ansible all -m ping

ansible-playbook -vvv
```

Investigate

- SSH
- Python availability
- Inventory
- Variables
- Permissions

---

## Q458

Ansible reports changed every run.

Possible reasons

- Task not idempotent
- Wrong module
- Shell command instead of module

Always prefer Ansible modules over shell commands when possible.

---

# Section 6

# Jenkins Incidents

---

## Q459

Pipeline suddenly fails.

Checklist

- Build logs
- Recent commits
- Credentials
- Jenkins plugins
- Agent status
- Registry
- Kubernetes cluster

---

## Q460

Webhook doesn't trigger Jenkins.

Investigate

- GitHub webhook
- Jenkins URL
- Firewall
- Reverse proxy
- Jenkins logs

---

## Q461

Docker push fails.

Possible causes

- Authentication
- Registry unavailable
- Repository permissions
- Image tag
- Network

---

# Section 7

# AWS Incidents

---

## Q462

EC2 is running but website is unavailable.

Checklist

- Security Group
- NACL
- Application
- Web server
- DNS
- Load Balancer
- Target Group health

---

## Q463

Cannot connect to EC2.

Check

- Public IP
- Security Group
- Route Table
- Internet Gateway
- SSH key
- SSH service

---

## Q464

Application cannot access S3.

Possible causes

- IAM Role
- Bucket Policy
- Region mismatch
- Network
- Incorrect permissions

---

# Section 8

# Monitoring Incidents

---

## Q465

Prometheus target is DOWN.

Checklist

- Pod running
- Service
- Endpoint
- Network
- Metrics endpoint
- ServiceMonitor

---

## Q466

Grafana dashboard is empty.

Investigate

- Data source
- Prometheus health
- Query
- Time range
- Permissions

---

## Q467

No alerts are sent.

Possible causes

- Alert rule
- Alertmanager
- Notification channel
- Routing
- Labels

---

# Section 9

# Networking Incidents

---

## Q468

Pods cannot communicate.

Check

- NetworkPolicy
- DNS
- Service
- CNI
- Firewall

---

## Q469

DNS resolution fails.

Commands

```bash
nslookup

dig

kubectl exec
```

Check

- CoreDNS
- Service
- Network

---

## Q470

TLS certificate expired.

Steps

- Verify certificate
- Renew certificate
- Restart ingress if needed
- Confirm HTTPS

---

# Section 10

# Database Incidents

---

## Q471

Database connections exhausted.

Possible causes

- Connection leak
- Pool configuration
- Long-running queries
- Traffic spike

---

## Q472

Database becomes slow.

Investigate

- Slow queries
- CPU
- Memory
- Locks
- Indexes
- Disk latency

---

# Section 11

# CI/CD Scenarios

---

## Q473

A deployment fails in production but worked in staging.

### Excellent Interview Answer

I would compare:

- Environment variables
- Secrets
- ConfigMaps
- Image versions
- Resource limits
- Database configuration
- External dependencies

Avoid assuming the code is the problem until differences between environments have been identified.

---

## Q474

Users report errors immediately after deployment.

Response

1. Confirm issue.
2. Review deployment events.
3. Check application logs.
4. Check Kubernetes events.
5. Roll back if necessary.
6. Perform root cause analysis.

---

## Q475

How do you decide whether to roll back?

Roll back when:

- Service availability is affected.
- Error rates increase significantly.
- Recovery cannot be achieved quickly.

Stabilize the system first, then investigate.

---

# Section 12

# Palm Project Scenarios

---

## Q476

The backend Pods are running but the frontend receives HTTP 502.

### Model Answer

I would verify:

- Backend Service endpoints
- Ingress configuration
- Backend container logs
- Readiness probe status
- Application listening port
- NGINX Ingress logs

---

## Q477

After Jenkins deployment, new Pods never become Ready.

Checklist

- Readiness probe
- Environment variables
- ConfigMaps
- Secrets
- Database connectivity
- Application logs

---

## Q478

Prometheus reports high CPU on one node.

Model Answer

I would identify the workload consuming CPU, review recent deployments, inspect container resource usage, verify whether traffic increased, and determine whether scaling or application optimization is required.

---

## Q479

Terraform creates the infrastructure successfully, but Ansible fails.

Possible causes

- SSH unavailable
- Inventory incorrect
- Python missing
- Security Group restrictions
- Incorrect variables
- Privilege escalation issues

---

## Q480

The application is unreachable after Helm upgrade.

Checklist

- `helm status`
- `kubectl get pods`
- `kubectl describe`
- `kubectl logs`
- Ingress
- Service
- Rollback if required

---

# Common AI Follow-up Questions

### What is the first thing you do during an incident?

Determine the scope and gather evidence before making changes.

---

### Why shouldn't you restart services immediately?

Restarting may temporarily hide symptoms, destroy useful diagnostic information, or worsen the incident. Investigate first whenever possible.

---

### How do you prioritize incidents?

1. User impact
2. Business impact
3. Security implications
4. Root cause investigation
5. Permanent corrective actions

---

# Senior Troubleshooting Flow

```
Alert
   │
   ▼
Confirm Incident
   │
   ▼
Determine Scope
   │
   ▼
Check Recent Changes
   │
   ▼
Identify Failing Component
   │
   ▼
Collect Logs & Metrics
   │
   ▼
Verify Root Cause
   │
   ▼
Mitigate / Roll Back
   │
   ▼
Validate Recovery
   │
   ▼
Post-Incident Review
```
