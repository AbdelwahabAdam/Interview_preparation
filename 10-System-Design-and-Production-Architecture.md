# Chapter 10 — System Design & Production Architecture

# Part 1 — Designing Production Systems

---

# Section 1

# What is System Design?

---

## Q414

### What is System Design?

### Excellent Interview Answer

System Design is the process of designing software infrastructure that satisfies business and technical requirements.

A good system design considers:

- Scalability
- High Availability
- Reliability
- Security
- Performance
- Cost
- Maintainability
- Disaster Recovery

---

## Q415

### What questions do you ask before designing a system?

### Excellent Interview Answer

Before designing any system, I clarify:

Business Requirements

- What problem are we solving?
- Who are the users?
- Expected traffic?
- Availability requirements?

Technical Requirements

- Expected requests per second
- Storage requirements
- Security requirements
- Compliance requirements
- Budget
- Cloud provider
- Monitoring requirements

---

# Section 2

# High Availability

---

## Q416

### What is High Availability (HA)?

Excellent Interview Answer

High Availability means the application continues serving users even if some components fail.

Common techniques:

- Multiple servers
- Load balancers
- Multiple Availability Zones
- Kubernetes replicas
- Database replication

---

## Q417

### How would you achieve High Availability?

```
Users

↓

Load Balancer

↓

Pod 1

Pod 2

Pod 3

↓

Database
```

If one Pod fails,

Kubernetes automatically replaces it.

---

## Q418

### What is a Single Point of Failure?

Excellent Interview Answer

A Single Point of Failure (SPOF) is any component whose failure causes the entire system to become unavailable.

Examples:

- One server
- One database
- One load balancer
- One storage device

Production systems should eliminate SPOFs whenever practical.

---

# Section 3

# Scalability

---

## Q419

### Vertical vs Horizontal Scaling

Vertical Scaling

Increase resources:

```
4 GB RAM

↓

16 GB RAM
```

Horizontal Scaling

Add more servers:

```
Server

↓

Server 1

Server 2

Server 3
```

Horizontal scaling is generally preferred for cloud-native applications.

---

## Q420

### Why is Kubernetes good for scalability?

Excellent Interview Answer

Kubernetes supports:

- Replica management
- Self-healing
- Rolling updates
- Horizontal Pod Autoscaling
- Load balancing

Applications can scale without downtime.

---

# Section 4

# Stateless vs Stateful

---

## Q421

### What is a Stateless Application?

Excellent Interview Answer

A stateless application does not store session data locally.

Any instance can process any request.

Examples:

- REST APIs
- Microservices

---

## Q422

### What is a Stateful Application?

Examples:

- PostgreSQL
- MySQL
- Redis (depending on configuration)

Stateful applications store persistent data and require persistent storage.

---

## Q423

### Why should web servers be stateless?

Stateless services are easier to:

- Scale
- Replace
- Restart
- Load balance

Session state can be stored in a database or Redis.

---

# Section 5

# Load Balancing

---

## Q424

### What is Load Balancing?

Excellent Interview Answer

Load balancing distributes traffic across multiple healthy servers.

Benefits:

- High Availability
- Better performance
- Fault tolerance
- Scalability

---

## Q425

### Round Robin vs Least Connections

Round Robin

Traffic is distributed evenly.

Least Connections

Traffic is sent to the server with the fewest active connections.

---

# Section 6

# Reverse Proxy

---

## Q426

### What is a Reverse Proxy?

Excellent Interview Answer

A Reverse Proxy sits between clients and backend servers.

Responsibilities:

- SSL termination
- Load balancing
- Routing
- Caching
- Compression

Examples:

- NGINX
- HAProxy
- Traefik

---

# Section 7

# Database Design

---

## Q427

### How do you make databases highly available?

Methods:

- Replication
- Backups
- Failover
- Multi-AZ deployment
- Read replicas

---

## Q428

### Primary vs Read Replica

Primary

- Read
- Write

Replica

- Read only

Replicas reduce load on the primary database.

---

# Section 8

# Caching

---

## Q429

### Why use caching?

Excellent Interview Answer

Caching stores frequently accessed data in memory.

Benefits:

- Faster responses
- Lower database load
- Reduced latency

---

## Q430

### Common caching solutions

- Redis
- Memcached
- CDN cache
- Browser cache

---

# Section 9

# CDN

---

## Q431

### What is a CDN?

A Content Delivery Network stores static files closer to users.

Examples:

- Images
- CSS
- JavaScript
- Videos

Benefits:

- Lower latency
- Reduced bandwidth usage
- Better performance

---

# Section 10

# API Gateway

---

## Q432

### What is an API Gateway?

Excellent Interview Answer

An API Gateway is the single entry point for API requests.

Responsibilities:

- Authentication
- Routing
- Rate limiting
- Logging
- SSL termination

Examples:

- Kong
- AWS API Gateway
- NGINX

---

# Section 11

# Message Queues

---

## Q433

### Why use a Message Queue?

Excellent Interview Answer

Queues decouple services and allow asynchronous processing.

Examples:

- RabbitMQ
- Kafka
- Amazon SQS

Use cases:

- Email sending
- Notifications
- Image processing
- Background jobs

---

## Q434

### Why not process everything synchronously?

Long-running tasks increase response time.

Instead:

```
Request

↓

Queue

↓

Worker

↓

Complete
```

The user receives a response immediately while background workers handle the task.

---

# Section 12

# Production Deployments

---

## Q435

### What is a Rolling Update?

Excellent Interview Answer

Kubernetes gradually replaces old Pods with new Pods.

Example:

```
Old Pod

↓

New Pod

↓

Old Pod Removed
```

Benefits:

- Zero downtime
- Easy rollback
- Continuous availability

---

## Q436

### What is a Blue-Green Deployment?

Two identical environments exist:

```
Blue

Production

Green

New Version
```

After validation, traffic switches from Blue to Green.

Rollback is immediate by directing traffic back to Blue.

---

## Q437

### What is a Canary Deployment?

A small percentage of traffic is routed to the new version first.

Example:

```
95%

Old Version

5%

New Version
```

If healthy, traffic gradually shifts to the new version.

---

# Section 13

# Palm Project Architecture

---

## Q438

### Explain the architecture of your Palm project.

### Model Answer

> I provision infrastructure using Terraform, which creates AWS resources such as an EC2 instance, IAM resources, and an S3 bucket. Ansible configures the server by installing Docker, K3s, Jenkins, Helm, NGINX Ingress Controller, Prometheus, Grafana, Alertmanager, and cert-manager. Jenkins implements CI/CD: a GitHub webhook triggers the pipeline, Docker images are built and pushed to a registry, and Helm upgrades the application on K3s. Kubernetes performs rolling updates with self-healing and replica management. Prometheus and Grafana monitor the cluster, while Alertmanager handles notifications.

---

## Q439

### Why did you choose K3s?

### Model Answer

> K3s is a lightweight Kubernetes distribution that is easier to deploy and manage on a single EC2 instance while still providing core Kubernetes features such as Deployments, Services, Ingress, and self-healing. It was appropriate for the scale and budget of this project.

---

## Q440

### How would you improve the Palm project for production?

### Model Answer

> I would deploy multiple worker nodes across multiple Availability Zones, place them behind an Application Load Balancer, use Amazon ECR for container images, store Terraform state remotely in S3 with DynamoDB locking, externalize secrets to AWS Secrets Manager or Vault, add centralized logging with Loki or ELK, configure Horizontal Pod Autoscaling, and implement disaster recovery through automated backups and Infrastructure as Code.

---

# Section 14

# System Design Scenarios

---

## Q441

### Design a URL Shortener.

Expected Components

```
Users

↓

Load Balancer

↓

API

↓

Redis Cache

↓

Database
```

Discuss:

- Unique ID generation
- Database schema
- Caching
- Scaling
- High availability

---

## Q442

### Design a File Upload Service.

Expected Components

```
Users

↓

Load Balancer

↓

API

↓

Object Storage

↓

Message Queue

↓

Background Workers

↓

Database
```

Mention:

- Chunked uploads
- Virus scanning
- CDN
- Retry logic

---

## Q443

### Design a CI/CD Platform.

Expected Components

```
GitHub

↓

Webhook

↓

Jenkins

↓

Docker Build

↓

Registry

↓

Helm

↓

Kubernetes
```

Discuss:

- Pipeline stages
- Rollbacks
- Security
- Monitoring

---

# Common AI Follow-up Questions

### Why is horizontal scaling preferred over vertical scaling?

Horizontal scaling improves fault tolerance and avoids single large servers becoming bottlenecks. It also supports elastic scaling in cloud environments.

---

### Why use caching?

Caching reduces latency and decreases database load by serving frequently requested data from memory.

---

### Why use a reverse proxy?

A reverse proxy provides SSL termination, routing, load balancing, and hides backend services from direct exposure.

---

### Why use asynchronous processing?

Background processing improves user experience by moving slow tasks out of the request-response path.

---

# Production Architecture

```
                    Users
                      │
                      ▼
               Load Balancer
                      │
                      ▼
            NGINX Ingress Controller
                      │
      ┌───────────────┼───────────────┐
      ▼               ▼               ▼
 Backend Pod 1   Backend Pod 2   Backend Pod 3
      │               │               │
      └───────────────┼───────────────┘
                      ▼
                 PostgreSQL
                      │
                      ▼
                 Persistent Volume

CI/CD

GitHub
   │
Webhook
   │
Jenkins
   │
Docker Build
   │
Registry
   │
Helm Upgrade
   │
Kubernetes

Monitoring

Prometheus
     │
Grafana
     │
Alertmanager
```
