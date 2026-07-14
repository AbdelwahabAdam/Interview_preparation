# Chapter 2 - Docker & Kubernetes

# Docker & Kubernetes Interview Handbook

Target:
Senior DevOps Engineer
Micro1 AI Interview (Zara)

---

# Table of Contents

1. Docker Fundamentals
2. Docker Architecture
3. Docker Images
4. Docker Containers
5. Dockerfile Deep Dive
6. Docker Layers
7. Docker Networking
8. Docker Storage
9. Docker Security
10. Docker Compose
11. Docker Registry
12. Image Optimization
13. Docker Troubleshooting
14. Kubernetes Introduction
15. Kubernetes Architecture
16. Control Plane
17. Worker Nodes
18. Pods
19. ReplicaSets
20. Deployments
21. StatefulSets
22. DaemonSets
23. Jobs
24. CronJobs
25. Services
26. Ingress
27. ConfigMaps
28. Secrets
29. Namespaces
30. Labels & Selectors
31. Scheduling
32. Affinity
33. Taints
34. Resources
35. Autoscaling
36. Persistent Storage
37. Helm
38. Production Best Practices
39. Troubleshooting
40. Palm Project Questions

---

# Section 1

# Docker Fundamentals

---

## Q1

### What is Docker?

Excellent Interview Answer

Docker is an open-source containerization platform that packages an application together with its dependencies, libraries, runtime, and configuration into a lightweight, portable unit called a container.

Unlike virtual machines, containers share the host operating system kernel, making them much faster to start and far more resource-efficient.

Docker provides:

- Consistent environments
- Fast deployment
- Isolation
- Scalability
- Portability

Docker follows the principle:

> "Build once, run anywhere."

---

Follow-up

Why not simply install the application directly on Linux?

Answer

Installing applications directly creates dependency conflicts.

Example

Python App A

requires

```
Python 3.9
```

Python App B

requires

```
Python 3.12
```

Running both on the same server becomes difficult.

Containers solve this because each container has its own filesystem and userspace.

---

Follow-up

What does Docker NOT virtualize?

Answer

Docker does **not** virtualize hardware.

It shares the Linux kernel.

Only userspace is isolated.

This is why Docker containers start in milliseconds instead of minutes.

---

Interview Tip

Many candidates incorrectly say

> Docker is a virtual machine.

Never say this.

Instead say

Docker uses **Operating System Level Virtualization**.

---

# Q2

Difference between

Container

Image

Excellent Answer

Image

- Read-only template
- Immutable
- Built from Dockerfile
- Contains application + dependencies

Container

- Running instance of an image
- Writable layer
- Has processes
- Has networking
- Has storage

Example

```
Ubuntu Image
```

↓

```
docker run ubuntu
```

↓

Running Ubuntu Container

---

Follow-up

Can multiple containers use the same image?

Yes.

One image can create thousands of containers.

---

Follow-up

Can a running container become an image?

Yes.

```
docker commit
```

Although in production this is discouraged.

Images should be built using Dockerfiles.

---

# Q3

Explain Docker Architecture.

Excellent Answer

Docker consists of several components.

```
                Docker Client

                     |

          docker build/run/pull

                     |

             Docker REST API

                     |

              Docker Daemon

             (dockerd service)

                     |

     --------------------------------

     Images

     Containers

     Networks

     Volumes

```

Docker Client

The command line.

Examples

```
docker run

docker build

docker pull
```

Docker Daemon

Runs in background.

Responsible for

- Building images
- Starting containers
- Networking
- Storage
- Logging

Docker Registry

Stores images.

Examples

Docker Hub

GitHub Container Registry

AWS ECR

Azure ACR

Google Artifact Registry

---

Possible AI Question

What happens internally when executing

```
docker run nginx
```

Excellent Answer

Step 1

Docker checks whether the nginx image exists locally.

↓

Step 2

If not found,

Docker pulls it from the configured registry.

↓

Step 3

Docker creates a writable container layer.

↓

Step 4

Docker creates networking.

↓

Step 5

Docker mounts volumes.

↓

Step 6

Docker starts the ENTRYPOINT process.

↓

Step 7

Container becomes Running.

---

# Section 2

# Docker Images

---

Q4

How are Docker Images built?

Excellent Answer

Images are built from Dockerfiles.

Each instruction creates a new immutable layer.

Example

```dockerfile
FROM python:3.12

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python","app.py"]
```

Every instruction above creates a layer.

Layers are cached.

This dramatically speeds future builds.

---

Follow-up

Why is layer caching important?

Suppose

```
COPY .

RUN pip install
```

Every code change invalidates the cache.

Instead

```
COPY requirements.txt

RUN pip install

COPY .
```

Now dependencies are only reinstalled when requirements.txt changes.

This is a Docker best practice.

---

Q5

What is an immutable image?

Answer

Once built,

an image never changes.

Instead,

a new version is created.

Example

```
myapp:v1

↓

myapp:v2
```

Never modify running images.

Always rebuild.

---

Q6

Difference

docker save

docker export

Excellent Answer

docker save

Exports image

Includes layers

docker export

Exports running container filesystem

Loses image metadata

Very common interview question.

---

# Section 3

Dockerfile

---

Q7

Difference

ENTRYPOINT

CMD

Excellent Answer

ENTRYPOINT

Defines executable.

CMD

Defines default arguments.

Example

```dockerfile
ENTRYPOINT ["python"]

CMD ["app.py"]
```

Running

```
docker run image
```

becomes

```
python app.py
```

Running

```
docker run image test.py
```

becomes

```
python test.py
```

---

Follow-up

Why use ENTRYPOINT?

Useful for creating executable containers.

---

Q8

Difference

COPY

ADD

Excellent Answer

COPY

Copies files.

Preferred.

ADD

Can extract archives.

Can download URLs.

Usually COPY is recommended.

---

Q9

What is WORKDIR?

Answer

Sets the current working directory.

Equivalent to

```
cd
```

for future Dockerfile commands.

---

Q10

Difference

RUN

CMD

ENTRYPOINT

Excellent Answer

RUN

Executes during image build.

CMD

Runs when container starts.

ENTRYPOINT

Defines executable.

One of the most common Docker interview questions.

---

# Section 4

Multi-stage Builds

Q11

Why use multi-stage builds?

Example

Builder stage

↓

Compile

↓

Copy binary

↓

Small runtime image

Benefits

- Smaller images
- Better security
- Faster downloads
- Less attack surface

Example

```dockerfile
FROM golang AS builder

RUN go build

FROM alpine

COPY --from=builder /app .
```

---

Q12

Why are smaller images better?

- Faster pull
- Faster deployment
- Lower bandwidth
- Less storage
- Smaller attack surface
- Faster CI/CD
---

# Section 5

# Docker Layers (Deep Dive)

---

## Q13

### What are Docker Layers?

Excellent Interview Answer

A Docker image is composed of multiple read-only layers stacked on top of each other. Each instruction in a Dockerfile (such as `RUN`, `COPY`, or `ADD`) creates a new immutable layer.

When a container starts, Docker adds a thin writable layer on top of these read-only layers. Any changes made while the container is running are stored only in this writable layer.

Example:

```
Container Writable Layer
-------------------------
COPY . .
-------------------------
RUN pip install
-------------------------
COPY requirements.txt
-------------------------
FROM python:3.12
```

If you modify a file inside the running container, only the writable layer changes. The underlying image remains unchanged.

---

Follow-up

Why are layers useful?

Answer

Layers provide:

- Faster image builds through caching.
- Reduced storage because layers are shared.
- Faster downloads because only missing layers are pulled.
- Easier image versioning.

For example:

```
Image A

FROM ubuntu

RUN apt install nginx
```

Image B

```
FROM ubuntu

RUN apt install python
```

Both images reuse the same Ubuntu base layer instead of storing it twice.

---

## Q14

What happens if one Dockerfile instruction changes?

Example

```dockerfile
FROM python:3.12

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .
```

Suppose only `app.py` changes.

Docker reuses:

- Base image
- requirements.txt layer
- pip install layer

Only the final `COPY . .` layer is rebuilt.

This dramatically speeds builds.

---

AI Follow-up

How can you optimize layer caching?

Excellent Answer

Always copy dependency files first.

Bad

```dockerfile
COPY . .

RUN npm install
```

Every source code change reinstalls dependencies.

Good

```dockerfile
COPY package.json .

RUN npm install

COPY . .
```

Dependencies are rebuilt only when `package.json` changes.

---

# Section 6

# Storage Drivers

---

## Q15

What is a Storage Driver?

Excellent Answer

Docker stores image layers using a storage driver.

The storage driver is responsible for:

- Managing layers
- Sharing files
- Copy-on-write operations

Common drivers

- overlay2 (recommended)
- aufs (older)
- btrfs
- zfs
- devicemapper (legacy)

Modern Linux distributions primarily use **overlay2**.

---

## Q16

What is OverlayFS?

Excellent Answer

OverlayFS is a Linux filesystem that merges multiple directories into one unified view.

Docker uses OverlayFS to implement image layering.

```
Lower Layers

Ubuntu

↓

Python

↓

Application

↓

Writable Layer
```

The application sees one filesystem even though multiple layers exist underneath.

---

Follow-up

What is Copy-on-Write?

Answer

When a container modifies a file, Docker does not modify the original read-only layer.

Instead:

- Copies the file into the writable layer.
- Modifies the copied version.

This preserves image immutability.

---

# Section 7

# Docker Networking

---

## Q17

How does Docker networking work?

Excellent Answer

Every container runs in its own isolated network namespace.

Docker creates virtual Ethernet interfaces (veth pairs) connecting containers to Docker networks.

Each network has its own:

- IP addresses
- Routing table
- DNS

---

## Q18

What network types does Docker provide?

1. Bridge
2. Host
3. None
4. Overlay
5. Macvlan

Know all of them.

---

## Q19

Bridge Network

Excellent Answer

Default network.

```
Container A

172.17.0.2

↓

docker0 bridge

↓

Host
```

Containers communicate using private IPs.

External traffic requires port mapping.

Example

```
docker run -p 8080:80 nginx
```

Meaning

```
Host:8080

↓

Container:80
```

---

Follow-up

Why is bridge the default?

Because it provides isolation while allowing communication between containers on the same host.

---

## Q20

Host Network

Excellent Answer

The container shares the host's network namespace.

No virtual bridge exists.

Advantages

- Highest performance.
- No NAT.

Disadvantages

- No isolation.
- Port conflicts.

Example

```
docker run --network host nginx
```

---

## Q21

Overlay Network

Excellent Answer

Overlay networks connect containers running on different hosts.

They are commonly used with:

- Docker Swarm
- Kubernetes (through CNI plugins)

Example

```
Node A

↓

Overlay

↓

Node B
```

Containers communicate as if they were on the same network.

---

## Q22

Macvlan

Excellent Answer

Containers receive their own MAC address and appear as physical devices on the LAN.

Useful for applications requiring direct network visibility.

---

## Q23

How do containers resolve names?

Answer

Docker includes an embedded DNS server.

Containers on the same custom bridge network can reach each other by container name.

Example

```
backend

↓

frontend connects to

http://backend:8080
```

No IP addresses are required.

---

## Q24

How do you inspect Docker networks?

Commands

```bash
docker network ls

docker network inspect bridge

docker network inspect my-network
```

---

## Q25

How do you create a custom bridge network?

```bash
docker network create my-network

docker run --network my-network nginx
```

---

## Q26

Difference between exposing and publishing ports

Excellent Answer

EXPOSE

Documents which ports the application listens on.

Does NOT publish them.

Publish

```
-p 8080:80
```

Actually maps host traffic into the container.

Very common interview trick question.

---

# Section 8

# Docker Storage

---

## Q27

Difference

Volumes

Bind Mounts

Excellent Answer

Volumes

- Managed by Docker
- Stored under Docker's data directory
- Portable
- Recommended for production

Bind Mounts

- Directly map a host directory
- Depend on host filesystem layout
- Useful during development

---

Example

Volume

```bash
docker volume create postgres-data

docker run \
-v postgres-data:/var/lib/postgresql/data
```

Bind Mount

```bash
docker run \
-v /home/user/code:/app
```

---

Follow-up

Which should be used for databases?

Volumes.

They provide better isolation and portability.

---

## Q28

How do you list volumes?

```bash
docker volume ls
```

Inspect

```bash
docker volume inspect postgres-data
```

Remove

```bash
docker volume rm postgres-data
```

---

## Q29

What happens if a container is deleted?

Without volumes

All data inside the writable layer is lost.

With volumes

Data persists independently of the container.

---

# Section 9

# Docker Compose

---

## Q30

What is Docker Compose?

Excellent Answer

Docker Compose is a tool for defining and running multi-container applications using a YAML file.

Instead of running multiple `docker run` commands manually, all services are described declaratively.

Example:

```
Frontend

↓

Backend

↓

Database

↓

Redis
```

One command starts everything.

```
docker compose up
```

---

## Q31

Typical compose file

```yaml
services:

  backend:
    build: .

  postgres:
    image: postgres:16

  nginx:
    image: nginx
```

---

Follow-up

Why use Compose?

- Easier local development.
- Service discovery.
- Shared networking.
- Persistent volumes.
- Simple orchestration.

---

# Common AI Follow-up Questions

### Why shouldn't containers store persistent data internally?

Because containers are ephemeral. When a container is removed or recreated, its writable layer is destroyed. Persistent data should be stored in volumes or external storage.

---

### Why is Docker faster than virtual machines?

Because Docker shares the host operating system kernel instead of emulating hardware and running a full guest operating system.

---

### Why is Docker useful for CI/CD?

Docker ensures that the application runs in the same environment during development, testing, and production, eliminating "works on my machine" issues.

---

### What is the difference between a Docker image and a Docker registry?

- An image is the packaged application.
- A registry is a repository used to store and distribute images.

---

## Interview Tip

When asked **"Explain Docker"**, don't stop after saying it's a containerization platform.

A strong answer covers:

1. What Docker is.
2. Why it exists.
3. How it works internally (client, daemon, registry, layers).
4. How it differs from VMs.
5. A real example from your Palm project.

For example:

> "In my Palm project, Jenkins builds a Docker image for both the frontend and backend, tags them with the Git commit SHA, pushes them to a container registry, and then Helm deploys the new images to my K3s cluster. This ensures consistent deployments across environments."


---

# Section 10

# Kubernetes Fundamentals

---

## Q32

### What is Kubernetes?

Excellent Interview Answer

Kubernetes (K8s) is an open-source container orchestration platform originally developed by Google and now maintained by the Cloud Native Computing Foundation (CNCF).

It automates the deployment, scaling, networking, load balancing, service discovery, self-healing, and lifecycle management of containerized applications.

Instead of managing individual Docker containers manually, Kubernetes manages the desired state of applications.

The administrator declares:

> "I want 5 replicas of my backend."

Kubernetes continuously works to maintain that desired state.

---

Follow-up

Who created Kubernetes?

Google.

Based on Google's internal Borg system.

---

Follow-up

What problems does Kubernetes solve?

Excellent Answer

Without Kubernetes:

- Manual deployments
- Manual scaling
- Manual recovery
- Manual networking
- Manual service discovery
- Difficult rolling updates

Kubernetes automates all of these.

---

AI Tip

Do NOT answer

> Kubernetes manages Docker containers.

Instead say

> Kubernetes orchestrates containerized workloads using OCI-compatible container runtimes such as containerd or CRI-O. Historically Docker was used through Dockershim, but modern Kubernetes no longer depends on Docker.

This answer sounds much more senior.

---

# Q33

Why do we need Kubernetes if Docker already exists?

Excellent Answer

Docker solves containerization.

Kubernetes solves orchestration.

Docker answers:

"How do I package an application?"

Kubernetes answers:

"How do I manage thousands of containers running across hundreds of machines?"

Docker handles:

- Images
- Containers

Kubernetes handles:

- Scheduling
- Scaling
- Networking
- High Availability
- Self Healing
- Rolling Updates
- Service Discovery
- Secrets
- Configuration

---

Expected Follow-up

Can Docker exist without Kubernetes?

Yes.

Can Kubernetes exist without Docker?

Yes.

Modern Kubernetes primarily uses:

containerd

CRI-O

instead of Docker.

---

# Section 11

Kubernetes Architecture

This is almost guaranteed in interviews.

---

Excellent Diagram

```

                   kubectl

                      │

                      ▼

               API Server

        ┌────────────┼────────────┐

        ▼            ▼            ▼

 Scheduler    Controller     etcd

                Manager

                      │

──────────────────────────────────────────

Worker Node

   kubelet

      │

Container Runtime

      │

    Pod

```

Know every component.

---

# Q34

Explain the Kubernetes Control Plane.

Excellent Answer

The Control Plane is responsible for making global decisions about the cluster.

It consists of

- API Server
- Scheduler
- Controller Manager
- etcd

Every operation passes through the Control Plane.

---

# Section 12

API Server

---

## Q35

What is the API Server?

Excellent Answer

The API Server is the front door of Kubernetes.

Every request goes through it.

Examples

kubectl

↓

API Server

↓

Validation

↓

Authentication

↓

Authorization

↓

Admission Controllers

↓

Store in etcd

The API Server exposes the Kubernetes REST API.

All cluster components communicate through it.

---

Follow-up

Can components communicate directly?

Generally no.

They communicate via the API Server.

This centralizes validation and state management.

---

# Q36

What happens internally when running

kubectl apply deployment.yaml

Excellent Answer

Step 1

kubectl reads the YAML.

↓

Step 2

Sends it to the API Server.

↓

Step 3

API Server authenticates the user.

↓

Step 4

Authorizes the request using RBAC.

↓

Step 5

Admission controllers validate and possibly mutate the request.

↓

Step 6

The desired state is stored in etcd.

↓

Step 7

The Deployment Controller notices a new Deployment.

↓

Step 8

Creates a ReplicaSet.

↓

Step 9

ReplicaSet requests Pods.

↓

Step 10

Scheduler selects a Node.

↓

Step 11

kubelet on that node pulls the image and starts the Pod.

↓

Step 12

Pod becomes Running.

This is one of the highest-value answers in a Kubernetes interview.

---

# Section 13

etcd

---

## Q37

What is etcd?

Excellent Answer

etcd is Kubernetes' distributed key-value database.

It stores the entire cluster state.

Examples

Pods

Deployments

Secrets

Nodes

Services

ConfigMaps

Namespaces

RBAC

Everything is stored in etcd.

If etcd is lost without a backup, the cluster state is lost.

---

Follow-up

Why is etcd so important?

Because Kubernetes is driven by desired state.

The source of truth for that desired state is etcd.

---

Follow-up

Should applications store their own data in etcd?

No.

Applications should use databases such as PostgreSQL, MySQL, or MongoDB.

etcd is only for Kubernetes metadata.

---

Question

How do you back up etcd?

Example

```bash
etcdctl snapshot save backup.db
```

Restore

```bash
etcdctl snapshot restore backup.db
```

---

# Section 14

Scheduler

---

## Q38

What does the Scheduler do?

Excellent Answer

The Scheduler decides which node should run each newly created Pod.

It considers

- Available CPU
- Available Memory
- Taints
- Tolerations
- Node Affinity
- Pod Affinity
- Resource Requests
- Topology Constraints
- Node Health

The Scheduler only assigns Pods.

It does not run containers.

---

Follow-up

Can a Pod move automatically after scheduling?

No.

Once scheduled, a Pod stays on that node unless it is recreated or evicted.

---

Question

Does kubelet schedule Pods?

No.

The Scheduler chooses the node.

kubelet executes the decision.

---

# Section 15

Controller Manager

---

## Q39

What is the Controller Manager?

Excellent Answer

The Controller Manager runs multiple controllers that continuously compare the desired state stored in etcd with the actual state of the cluster.

Whenever differences are detected, controllers act to reconcile them.

Examples

Deployment Controller

ReplicaSet Controller

Node Controller

ServiceAccount Controller

Namespace Controller

Job Controller

CronJob Controller

---

Example

Desired

```
3 Pods
```

Actual

```
2 Pods
```

ReplicaSet Controller automatically creates one more Pod.

---

This continuous reconciliation loop is a core Kubernetes concept.

---

# Section 16

Worker Nodes

---

## Q40

What components run on worker nodes?

Excellent Answer

Each worker node contains

- kubelet
- kube-proxy
- Container Runtime (containerd, CRI-O)
- Pods

Unlike the Control Plane, worker nodes run application workloads.

---

Diagram

```

Worker Node

──────────────

kubelet

↓

containerd

↓

Pods

↓

Application

```

---

# Section 17

kubelet

---

## Q41

What is kubelet?

Excellent Answer

kubelet is the primary Kubernetes agent running on every worker node.

Responsibilities

- Watches assigned Pods
- Pulls container images
- Starts containers
- Monitors health
- Reports status to the API Server
- Executes liveness and readiness probes

It does NOT decide where Pods run.

That is the Scheduler's job.

---

Follow-up

If kubelet crashes, what happens?

The existing containers continue running for a while.

However:

- New Pods cannot be started.
- Pod status is no longer updated.
- The control plane eventually marks the node NotReady.

---

# Section 18

Container Runtime

---

## Q42

What is the Container Runtime?

Excellent Answer

The Container Runtime is responsible for actually running containers.

Modern Kubernetes commonly uses

- containerd
- CRI-O

Historically Docker was used through Dockershim, but this was removed from Kubernetes.

The kubelet communicates with the runtime using the Container Runtime Interface (CRI).

---

Common Interview Question

Difference between

containerd

Docker

Answer

Docker is a complete container platform with image building, CLI, registry support, and runtime capabilities.

containerd is a lightweight runtime focused on pulling images and running containers.

Kubernetes only requires a CRI-compatible runtime, not the full Docker platform.


---

# Section 19

# Pods (Deep Dive)

---

## Q43

### What is a Pod?

### Excellent Interview Answer

A Pod is the smallest deployable unit in Kubernetes.

A Pod encapsulates one or more tightly coupled containers that:

- Share the same network namespace
- Share the same IP address
- Share the same port space
- Can share storage volumes
- Always run on the same node

Unlike Docker, Kubernetes never schedules individual containers. It schedules Pods.

---

Follow-up

Why didn't Kubernetes just schedule containers?

Excellent Answer

Because many applications require multiple containers to work together.

Examples:

- Application + Log Collector
- Application + Proxy
- Application + Metrics Exporter

These containers need:

- Shared localhost
- Shared storage
- Same lifecycle

The Pod provides this abstraction.

---

Diagram

```
+--------------------------------+

             POD

+--------------------------------+

Application Container

↓

Sidecar Container

↓

Shared Network

↓

Shared Volumes

↓

Same IP Address

+--------------------------------+
```

---

Common AI Follow-up

Can a Pod contain multiple containers?

Yes.

Example

```
Main Application

+

Fluent Bit

+

Prometheus Exporter
```

---

Question

How many IP addresses does a Pod have?

One.

All containers inside the Pod share that IP.

---

Question

Can containers inside a Pod communicate?

Yes.

Using

```
localhost
```

No Service is required.

---

Question

Can Pods communicate directly?

Yes.

Every Pod receives its own IP address.

However,

in production,

communication should normally happen through Services because Pod IPs are ephemeral.

---

# Section 20

Pod Lifecycle

---

## Q44

Explain the Pod Lifecycle.

Excellent Answer

Pod lifecycle phases

```
Pending

↓

ContainerCreating

↓

Running

↓

Succeeded

↓

Failed

↓

Unknown
```

---

Pending

Pod accepted.

Waiting for scheduling or image pull.

---

ContainerCreating

Volumes

Networking

Image Pull

Initialization

---

Running

Containers executing normally.

---

Succeeded

Job completed successfully.

---

Failed

Container terminated with failure.

---

Unknown

Node unreachable.

---

Follow-up

What happens when a Pod dies?

If managed by

Deployment

ReplicaSet

StatefulSet

DaemonSet

Kubernetes automatically creates a replacement.

This is Kubernetes self-healing.

---

Question

Can a Pod restart forever?

No.

The restart behavior depends on the restart policy.

```
Always

OnFailure

Never
```

---

# Section 21

Pod YAML

---

Example

```yaml
apiVersion: v1

kind: Pod

metadata:

  name: nginx

spec:

  containers:

  - name: nginx

    image: nginx

    ports:

    - containerPort: 80
```

Know every field.

---

Interview Question

Difference

metadata

spec

status

Answer

metadata

Information

Labels

Annotations

Name

Namespace

spec

Desired state

status

Actual state

---

# Section 22

Labels

---

## Q45

What are Labels?

Excellent Answer

Labels are key-value pairs attached to Kubernetes objects.

Example

```yaml
labels:

  app: backend

  env: production

  tier: api
```

Labels enable

- Organization
- Scheduling
- Service Discovery
- Monitoring
- Selection

---

Follow-up

Can multiple labels exist?

Yes.

Example

```
app=backend

env=production

version=v2
```

---

Question

Difference

Labels

Annotations

Answer

Labels

Used for selection.

Annotations

Used for metadata.

Not selectable.

---

# Section 23

Selectors

---

## Q46

What are Selectors?

Excellent Answer

Selectors identify resources based on labels.

Example

```
Selector

↓

app=backend

↓

Matches

Pod A

Pod B

Pod C
```

Services

Deployments

ReplicaSets

Network Policies

All rely on selectors.

---

Question

What happens if labels don't match?

The Service has no endpoints.

Traffic cannot reach Pods.

This is a common production issue.

---

# Section 24

ReplicaSets

---

## Q47

What is a ReplicaSet?

Excellent Answer

A ReplicaSet ensures a specified number of identical Pod replicas are always running.

Example

Desired

```
5 Pods
```

Actual

```
4 Pods
```

ReplicaSet creates

```
1 New Pod
```

---

Question

Should we create ReplicaSets manually?

Normally no.

Deployments manage ReplicaSets automatically.

---

Follow-up

Difference

Deployment

ReplicaSet

ReplicaSet

Maintains replicas.

Deployment

Manages ReplicaSets and supports rolling updates.

---

# Section 25

Deployments

---

## Q48

What is a Deployment?

Excellent Answer

A Deployment manages stateless applications.

It provides

- Replica management
- Rolling updates
- Rollbacks
- Scaling
- Version history

It is the recommended controller for most applications.

---

Diagram

```
Deployment

↓

ReplicaSet

↓

Pods
```

---

Question

How do Deployments perform Rolling Updates?

Suppose

```
Version 1

5 Pods
```

Deploy

Version 2

Deployment gradually

Creates new Pods

↓

Waits for readiness

↓

Deletes old Pods

Until

All Pods run Version 2.

This enables zero-downtime deployments.

---

Follow-up

Can rolling updates fail?

Yes.

If readiness probes fail,

Deployment pauses automatically.

---

Question

Rollback

Command

```bash
kubectl rollout undo deployment/backend
```

---

History

```bash
kubectl rollout history deployment/backend
```

---

Status

```bash
kubectl rollout status deployment/backend
```

---

Question

Scale Deployment

```bash
kubectl scale deployment backend \
--replicas=10
```

---

# Section 26

Namespaces

---

## Q49

Why use Namespaces?

Excellent Answer

Namespaces provide logical isolation inside the same Kubernetes cluster.

Example

```
Production

↓

Namespace

prod

----------------

Development

↓

Namespace

dev

----------------

Monitoring

↓

Namespace

monitoring
```

This prevents naming conflicts and improves resource organization.

---

Question

List namespaces

```bash
kubectl get ns
```

---

Create namespace

```bash
kubectl create ns production
```

---

# Section 27

Self-Healing

---

## Q50

What is Kubernetes Self-Healing?

Excellent Answer

Self-healing means Kubernetes automatically detects failures and restores the desired state without manual intervention.

Examples

- Restart failed containers.
- Replace failed Pods.
- Reschedule Pods if a node fails.
- Remove unhealthy Pods from Services using readiness probes.

---

Question

What component performs self-healing?

Controllers.

Not the Scheduler.

Not kubelet alone.

Controllers compare desired state with actual state and reconcile differences.

---

# Section 28

Desired State

---

## Q51

What is Desired State?

Excellent Answer

Desired state is the configuration declared by the user.

Example

```
replicas: 3
```

Actual

```
2 Pods
```

Controller creates

```
1 New Pod
```

Kubernetes continuously attempts to match the desired state stored in etcd.

This reconciliation loop is one of Kubernetes' core principles.

---

# Section 29

Init Containers

---

## Q52

What is an Init Container?

Excellent Answer

Init containers execute before the main application containers start.

Each init container must complete successfully before the next one begins.

Typical uses:

- Database migrations
- Waiting for dependencies
- Downloading configuration
- Preparing shared volumes

If an init container fails, Kubernetes retries it according to the Pod restart policy, and the main application containers never start until all init containers complete successfully.

Example

```
Init Container

↓

Download Config

↓

Main Container Starts
```

---

# Section 30

Sidecar Containers

---

## Q53

What is a Sidecar Container?

Excellent Answer

A sidecar is an additional container running in the same Pod as the primary application.

It extends the application's functionality without modifying the application itself.

Common examples:

- Log collection (Fluent Bit)
- Metrics exporters
- Reverse proxies (Envoy)
- Service mesh proxies (Istio)

The sidecar shares the Pod's network and can communicate with the main application over `localhost`.

---

## Common AI Follow-up Questions

### Why shouldn't clients connect directly to Pod IPs?

Because Pods are ephemeral. If a Pod is recreated, its IP address changes. Services provide a stable virtual IP and DNS name that remain constant even as Pods come and go.

---

### Why do Deployments create ReplicaSets instead of Pods directly?

ReplicaSets are responsible for maintaining the desired number of Pods. Deployments build on ReplicaSets to add features such as rolling updates, rollbacks, and deployment history.

---

### What happens if you delete a Pod managed by a Deployment?

The ReplicaSet detects that the actual number of Pods is below the desired count and creates a replacement automatically.

---

### What happens if you delete the Deployment?

The Deployment and its managed ReplicaSets are removed, and the Pods they own are terminated unless orphaning behavior is explicitly requested.

---

## Palm Project Interview Question

**Q: Why did you deploy your frontend and backend as Deployments instead of Pods?**

Model Answer

> I used Deployments because they provide self-healing, scaling, rolling updates, and rollback capabilities. If a Pod fails, Kubernetes automatically replaces it. During application updates, Deployments perform rolling updates to minimize downtime. These production features are not available with standalone Pods.


---

# Section 31

# Kubernetes Services

---

## Q54

### What is a Kubernetes Service?

### Excellent Interview Answer

A Kubernetes Service is an abstraction that provides a stable network endpoint for a group of Pods.

Pods are ephemeral—they can be created, destroyed, or rescheduled at any time, causing their IP addresses to change. A Service provides:

- A stable virtual IP (ClusterIP)
- A stable DNS name
- Load balancing across matching Pods
- Service discovery

Instead of communicating directly with Pod IPs, applications communicate with the Service.

---

Example

```
Client

↓

Backend Service

↓

Pod A

Pod B

Pod C
```

If Pod B dies,

the Service automatically removes it from the endpoints.

---

Follow-up

Why can't we use Pod IPs directly?

Because Pod IPs change whenever Pods are recreated.

Services remain stable.

---

Question

How does a Service know which Pods belong to it?

Answer

Using **label selectors**.

Example

Service

```yaml
selector:

  app: backend
```

Pods

```yaml
labels:

  app: backend
```

The selector matches the labels.

---

# Section 32

Service Types

There are four primary Service types.

Know every one.

---

## Q55

ClusterIP

Excellent Answer

ClusterIP is the default Service type.

Characteristics

- Internal communication only
- Accessible only inside the cluster
- Receives a virtual IP
- Used for microservice communication

Example

Frontend

↓

Backend Service

↓

Backend Pods

No external access.

---

Example YAML

```yaml
apiVersion: v1

kind: Service

metadata:

  name: backend

spec:

  type: ClusterIP

  selector:

    app: backend

  ports:

  - port: 80

    targetPort: 6543
```

---

Question

What is targetPort?

Container port.

---

Question

What is port?

Service port.

---

Question

Difference

port

targetPort

Answer

```
Client

↓

Service Port

↓

Container Port
```

---

## Q56

NodePort

Excellent Answer

NodePort exposes the Service on every Kubernetes node.

Example

```
NodeIP:30080
```

↓

Service

↓

Pods

---

Port Range

```
30000-32767
```

---

Advantages

Easy to expose externally.

---

Disadvantages

- High port numbers.
- Requires knowing node IP.
- Not ideal for production Internet traffic.

---

Example

```yaml
spec:

  type: NodePort

  ports:

  - port: 80

    nodePort: 30080
```

---

## Q57

LoadBalancer

Excellent Answer

LoadBalancer provisions an external cloud load balancer.

Available in

- AWS
- Azure
- GCP
- DigitalOcean

Flow

```
Internet

↓

Cloud Load Balancer

↓

Service

↓

Pods
```

Advantages

Production ready.

---

Follow-up

Does LoadBalancer work on bare-metal?

Not automatically.

Requires solutions such as

- MetalLB
- KubeVIP

---

## Q58

ExternalName

Excellent Answer

ExternalName maps a Service to an external DNS name.

Example

```
database.company.com
```

Instead of routing to Pods.

Useful for external databases.

---

Comparison Table

| Service Type | External Access | Load Balancing | Common Use |
|--------------|----------------|----------------|------------|
| ClusterIP | No | Internal | Microservices |
| NodePort | Yes | Basic | Testing |
| LoadBalancer | Yes | Cloud LB | Production |
| ExternalName | External DNS | No | External Services |

---

# Section 33

Endpoints

---

## Q59

What are Endpoints?

Excellent Answer

Endpoints represent the actual Pod IP addresses behind a Service.

Example

```
Backend Service

↓

10.42.0.10

10.42.0.11

10.42.0.12
```

These IPs are automatically updated.

---

Check Endpoints

```bash
kubectl get endpoints
```

---

# Section 34

kube-proxy

---

## Q60

What is kube-proxy?

Excellent Answer

kube-proxy runs on every worker node.

Responsibilities

- Implements Service networking
- Performs load balancing
- Programs iptables or IPVS rules
- Routes traffic from Services to Pods

Flow

```
Client

↓

Service IP

↓

kube-proxy

↓

Pod
```

---

Follow-up

Does kube-proxy proxy traffic itself?

Not exactly.

It usually configures Linux networking rules (iptables or IPVS) that handle packet forwarding efficiently.

---

# Section 35

CoreDNS

---

## Q61

What is CoreDNS?

Excellent Answer

CoreDNS is Kubernetes' internal DNS server.

It automatically creates DNS records for Services and Pods.

Instead of using IPs,

applications use names.

Example

```
backend.default.svc.cluster.local
```

Applications usually only need

```
backend
```

within the same namespace.

---

Question

How do Pods discover Services?

Using DNS.

---

Question

Can Pods communicate without CoreDNS?

Yes.

By IP.

But DNS is preferred.

---

# Section 36

Ingress

This is one of the highest-value Kubernetes topics.

---

## Q62

What is Ingress?

Excellent Interview Answer

Ingress is a Kubernetes API object that manages external HTTP and HTTPS access to Services.

Instead of exposing every application using separate LoadBalancers or NodePorts,

Ingress provides a single entry point.

Benefits

- Host-based routing
- Path-based routing
- TLS termination
- Centralized traffic management

---

Example

```
Internet

↓

Ingress Controller

↓

Frontend Service

↓

Frontend Pods
```

---

Question

Does Ingress handle traffic itself?

No.

Ingress is only a configuration object.

An Ingress Controller actually processes traffic.

---

# Section 37

Ingress Controller

---

## Q63

What is an Ingress Controller?

Excellent Answer

The Ingress Controller watches Ingress resources and configures a reverse proxy such as NGINX to route traffic.

Common controllers

- NGINX
- Traefik
- HAProxy
- Kong

---

Question

Why did you install NGINX Ingress in your Palm project?

Excellent Answer

Because K3s does not automatically expose HTTP applications to the Internet. NGINX Ingress provided a centralized entry point for routing requests to the frontend and backend, supported host- and path-based routing, integrated with cert-manager for TLS, and eliminated the need to expose each application separately.

---

# Section 38

Path Routing

---

Example

```
example.com/

↓

Frontend

----------------

example.com/api

↓

Backend

----------------

example.com/admin

↓

Admin
```

Example YAML

```yaml
rules:

- host: example.com

  http:

    paths:

    - path: /

      backend:

        service:

          name: frontend

    - path: /api

      backend:

        service:

          name: backend
```

---

# Section 39

Host Routing

---

Example

```
api.example.com

↓

Backend

----------------

shop.example.com

↓

Frontend

----------------

admin.example.com

↓

Dashboard
```

---

# Section 40

TLS

---

## Q64

How does TLS work with Ingress?

Excellent Answer

The Ingress Controller terminates TLS.

The browser establishes an encrypted HTTPS connection with the Ingress Controller.

The controller decrypts the traffic and forwards it to backend Services, either over HTTP or HTTPS depending on the configuration.

---

Question

How does cert-manager help?

Excellent Answer

cert-manager automates certificate management.

It can:

- Request certificates
- Renew certificates
- Store them as Kubernetes Secrets
- Integrate with Let's Encrypt

This eliminates manual certificate management.

---

Palm Project Follow-up

Explain your HTTPS setup.

Model Answer

> I installed cert-manager and configured a ClusterIssuer for Let's Encrypt. The NGINX Ingress resource references the TLS secret generated by cert-manager. When a user accesses the site over HTTPS, cert-manager automatically provisions and renews the certificate, while the NGINX Ingress Controller terminates TLS and routes the request to the appropriate Service.

---

# Section 41

Complete Request Flow

---

## Q65

Explain what happens when a user visits

```
https://palm.example.com/api
```

Excellent Interview Answer

1. The browser resolves the domain name using DNS.
2. The browser establishes a TCP connection.
3. A TLS handshake is completed.
4. The HTTPS request reaches the external IP of the Ingress Controller.
5. The NGINX Ingress Controller matches the host and path rules.
6. The request is forwarded to the backend Service.
7. kube-proxy routes the request to one of the backend Pods.
8. The application processes the request.
9. The response travels back through the same path to the client.

---

ASCII Diagram

```
Browser

↓

DNS

↓

NGINX Ingress

↓

Backend Service

↓

kube-proxy

↓

Backend Pod

↓

PostgreSQL
```

---

# Common AI Follow-up Questions

### Why use Ingress instead of multiple LoadBalancers?

Because Ingress allows multiple applications to share a single external endpoint, reducing cloud costs and simplifying routing and TLS management.

---

### Can multiple Ingress resources exist?

Yes.

They can manage different hosts, namespaces, or applications, provided an Ingress Controller is available.

---

### Does a Service load balance traffic?

Yes.

It distributes traffic across all healthy Pods selected by its label selector.

---

### What happens if all Pods behind a Service fail?

The Service remains available, but it has no healthy endpoints. Client requests will fail until healthy Pods are available again.

---

### Why is CoreDNS important?

Without CoreDNS, applications would need to know Pod or Service IP addresses directly, making deployments fragile and difficult to maintain.

---

## Interview Tip

If asked:

> "Explain how a request reaches a Pod."

Always answer in the complete sequence:

```
Browser
↓

DNS
↓

Load Balancer
↓

Ingress Controller
↓

Service
↓

kube-proxy
↓

Pod
↓

Container
```

That sequence demonstrates a strong understanding of Kubernetes networking and is exactly the kind of structured explanation an AI interviewer can score well.



---

# Section 42

# ConfigMaps

---

## Q66

### What is a ConfigMap?

### Excellent Interview Answer

A ConfigMap is a Kubernetes object used to store **non-sensitive configuration data** separately from the application image.

Instead of hardcoding configuration into a Docker image, ConfigMaps allow configuration to be injected into Pods at runtime.

Examples of data stored in ConfigMaps:

- Application settings
- URLs
- Feature flags
- Log levels
- Configuration files
- Environment variables

This follows the Twelve-Factor App principle of separating configuration from code.

---

### Why not hardcode configuration?

Hardcoding configuration requires rebuilding and redeploying images for every environment.

Example

```
Development

API_URL=dev.company.com

Production

API_URL=api.company.com
```

Instead of building two images, we build one image and inject different ConfigMaps.

---

### Example

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: backend-config

data:
  DATABASE_HOST: postgres
  LOG_LEVEL: INFO
  API_URL: https://api.example.com
```

Use it

```yaml
envFrom:

- configMapRef:
    name: backend-config
```

---

### Follow-up

How can ConfigMaps be mounted?

Three ways

- Environment Variables
- Command Arguments
- Files inside Volumes

---

# Section 43

# Secrets

---

## Q67

### What is a Secret?

Excellent Interview Answer

A Secret stores sensitive information such as:

- Passwords
- API Keys
- JWT Secrets
- TLS Certificates
- Database Credentials

Unlike ConfigMaps,

Secrets are intended for confidential data and can be mounted as environment variables or files.

---

### ConfigMap vs Secret

| ConfigMap | Secret |
|------------|---------|
| Non-sensitive | Sensitive |
| Plain text | Base64 encoded (not encrypted by default) |
| Configuration | Passwords / Tokens |

---

Interview Trick Question

Are Kubernetes Secrets encrypted?

Answer

Not by default.

Secrets are Base64 encoded, which is **encoding**, not encryption.

For production,

enable Encryption at Rest in etcd and use external secret managers such as:

- AWS Secrets Manager
- HashiCorp Vault
- Azure Key Vault
- Google Secret Manager

---

Example

```yaml
apiVersion: v1

kind: Secret

type: Opaque

metadata:
  name: db-secret

data:
  password: cGFzc3dvcmQ=
```

---

Follow-up

Should Git repositories contain Secrets?

Never.

Secrets should come from:

- Vault
- AWS Secrets Manager
- External Secrets Operator
- CI/CD variables

---

Palm Project Question

How did you manage secrets?

Excellent Answer

> Environment-specific secrets such as database passwords and application secrets were stored outside the source repository and injected into Kubernetes as Secrets during deployment. Sensitive values were never committed to Git.

---

# Section 44

# Resource Requests and Limits

---

## Q68

### Why define Requests and Limits?

Excellent Interview Answer

Resource Requests reserve CPU and memory for a Pod.

Resource Limits define the maximum resources the Pod may consume.

Without them,

one container can consume excessive resources and impact other workloads.

---

Example

```yaml
resources:

  requests:

    cpu: 250m

    memory: 256Mi

  limits:

    cpu: 1000m

    memory: 1Gi
```

---

### Difference

Requests

Scheduler uses them.

Limits

Kernel enforces them.

---

Question

What happens when memory exceeds the limit?

Container is terminated.

Reason

OOMKilled

---

Question

What happens if CPU exceeds the limit?

CPU is throttled.

Container continues running.

---

# Section 45

# Quality of Service (QoS)

---

## Q69

Kubernetes QoS Classes

Excellent Answer

Guaranteed

Requests == Limits

Highest priority.

---

Burstable

Requests < Limits

Most applications.

---

BestEffort

No requests

No limits

Lowest priority.

Likely to be evicted first.

---

# Section 46

# Health Probes

---

## Q70

### What is a Liveness Probe?

Excellent Interview Answer

A Liveness Probe determines whether the application is still functioning.

If the probe fails repeatedly,

Kubernetes restarts the container.

Purpose

Recover from deadlocks or hung processes.

---

## Q71

### What is a Readiness Probe?

Excellent Interview Answer

A Readiness Probe determines whether the application is ready to receive traffic.

If the probe fails,

the Pod remains running,

but it is removed from Service endpoints.

Traffic stops until it becomes healthy again.

---

## Q72

### What is a Startup Probe?

Excellent Interview Answer

Startup Probes protect slow-starting applications.

Until the startup probe succeeds,

liveness and readiness probes are ignored.

Useful for

- Java applications
- Large frameworks
- Database initialization

---

Comparison

| Probe | Restarts Container | Removes From Service |
|---------|------------------|----------------------|
| Liveness | Yes | No |
| Readiness | No | Yes |
| Startup | No | Delays other probes |

---

Interview Question

Why not use only Liveness?

Because applications may still be starting.

Restarting them repeatedly prevents successful startup.

---

# Section 47

# Horizontal Pod Autoscaler

---

## Q73

What is HPA?

Excellent Interview Answer

The Horizontal Pod Autoscaler automatically scales the number of Pod replicas based on metrics.

Common metrics

- CPU
- Memory
- Custom Metrics
- Prometheus Metrics

Example

```
CPU > 70%

↓

Replicas

3

↓

6
```

---

Question

Does HPA increase CPU?

No.

HPA increases the number of Pods.

---

# Section 48

# Vertical Pod Autoscaler

---

## Q74

What is VPA?

Excellent Interview Answer

Vertical Pod Autoscaler adjusts the CPU and memory requests and limits of existing Pods.

Instead of creating more Pods,

it gives existing Pods more resources.

---

HPA vs VPA

HPA

More Pods

VPA

Bigger Pods

---

# Section 49

# Node Affinity

---

## Q75

What is Node Affinity?

Excellent Interview Answer

Node Affinity allows Pods to be scheduled onto nodes matching specific labels.

Example

```
disk=ssd
```

↓

Pod runs only on SSD nodes.

---

Types

Preferred

Required

---

# Section 50

# Pod Affinity

---

## Q76

What is Pod Affinity?

Excellent Interview Answer

Pod Affinity schedules Pods close to other Pods.

Example

Frontend

↓

Backend

Same Node

Reduces network latency.

---

# Section 51

# Pod Anti-Affinity

---

## Q77

What is Pod Anti-Affinity?

Excellent Interview Answer

Pod Anti-Affinity spreads Pods across different nodes.

Example

```
Backend Replica 1

Node A

Backend Replica 2

Node B

Backend Replica 3

Node C
```

Benefits

High Availability.

---

# Section 52

# Taints and Tolerations

---

## Q78

Why do Taints exist?

Excellent Interview Answer

Taints prevent Pods from being scheduled onto specific nodes unless those Pods explicitly tolerate the taint.

Think of a taint as:

> "Keep Pods away unless they are allowed."

---

Example

```
kubectl taint nodes worker1 gpu=true:NoSchedule
```

Only Pods with a matching toleration can run there.

---

Toleration Example

```yaml
tolerations:

- key: gpu

  operator: Equal

  value: "true"

  effect: NoSchedule
```

---

Common Uses

- GPU nodes
- Database nodes
- Dedicated workloads
- Maintenance

---

# Section 53

# RBAC

---

## Q79

What is RBAC?

Excellent Interview Answer

Role-Based Access Control defines what authenticated users and service accounts can do inside a Kubernetes cluster.

RBAC is based on four objects:

- Role
- ClusterRole
- RoleBinding
- ClusterRoleBinding

---

Role

Namespace only.

---

ClusterRole

Entire cluster.

---

RoleBinding

Assigns Role.

---

ClusterRoleBinding

Assigns ClusterRole.

---

Interview Question

Difference

Role

ClusterRole

Answer

Role

Namespace scope.

ClusterRole

Cluster-wide scope.

---

# Section 54

# Service Accounts

---

## Q80

What is a Service Account?

Excellent Interview Answer

A Service Account is an identity used by Pods to authenticate with the Kubernetes API.

Unlike a human user,

it is intended for workloads running inside the cluster.

Example

```
Pod

↓

Service Account

↓

API Server
```

---

### Common AI Follow-up Questions

**Q: Why shouldn't every Pod run with the default Service Account?**

Because the default Service Account may have permissions that exceed the application's needs. Following the principle of least privilege, each workload should have a dedicated Service Account with only the permissions it requires.

---

**Q: When would you use Node Affinity instead of Taints?**

Use Node Affinity when a Pod *prefers* or *requires* certain node characteristics. Use Taints when you want nodes to reject Pods unless they explicitly opt in with a matching toleration.

---

**Q: Can HPA and VPA be used together?**

Generally not on the same resource for CPU and memory because they can conflict. HPA changes the number of Pods, while VPA changes resource requests and limits. Some deployments combine HPA with VPA recommendations or use them for different metrics, but careful design is required.

---

## Palm Project Question

**Q: Why did you configure resource requests and limits for your applications?**

Model Answer

> Resource requests ensure the Kubernetes scheduler places Pods on nodes with sufficient CPU and memory, while limits prevent a single application from consuming excessive resources and affecting other workloads. This improves cluster stability and predictable performance.


---

# Section 55

# Persistent Storage

One of Kubernetes' most misunderstood topics.

---

## Q81

### Why do we need Persistent Storage?

Excellent Interview Answer

Containers are **ephemeral**.

When a Pod is deleted:

- Container filesystem disappears
- Local files disappear
- Logs disappear
- Uploaded files disappear

For applications like PostgreSQL, MySQL, MongoDB, Redis, or Elasticsearch, this is unacceptable.

Persistent Storage allows data to survive Pod restarts and recreation.

---

Example

Without PV

```
Pod

↓

PostgreSQL

↓

Data

↓

Pod Deleted

↓

Everything Lost
```

With PV

```
Pod

↓

Persistent Volume

↓

Pod Deleted

↓

Data Still Exists
```

---

# Section 56

Persistent Volume

---

## Q82

What is a Persistent Volume?

Excellent Interview Answer

A Persistent Volume (PV) is a storage resource inside Kubernetes.

Think of it as a virtual hard disk.

The storage may come from

AWS EBS

Azure Disk

Google Persistent Disk

NFS

Ceph

Local Storage

Longhorn

etc.

The application doesn't care where the storage comes from.

---

Question

Who creates PVs?

Two possibilities

Static Provisioning

Administrator creates them manually.

Dynamic Provisioning

StorageClass creates them automatically.

---

# Section 57

Persistent Volume Claim

---

## Q83

What is a PVC?

Excellent Interview Answer

Applications never use PVs directly.

Instead,

they request storage using a Persistent Volume Claim.

Think of it like this

```
Developer

↓

"I need 20 GB"

↓

PVC

↓

PV

↓

Disk
```

The claim is matched to an available Persistent Volume.

---

Example

```yaml
apiVersion: v1

kind: PersistentVolumeClaim

metadata:

  name: postgres-data

spec:

  accessModes:

  - ReadWriteOnce

  resources:

    requests:

      storage: 20Gi
```

---

Question

Difference

PV

PVC

Excellent Answer

PV

Actual storage.

PVC

Request for storage.

---

Question

Can multiple Pods use the same PVC?

Depends on AccessMode.

---

# Section 58

Access Modes

---

## Q84

ReadWriteOnce (RWO)

Mounted

Read + Write

One node only.

AWS EBS

Common example.

---

ReadOnlyMany (ROX)

Multiple nodes

Read only.

---

ReadWriteMany (RWX)

Multiple nodes

Read + Write.

Example

NFS

CephFS

---

Interview Question

Which access mode does PostgreSQL usually use?

ReadWriteOnce.

---

# Section 59

StorageClass

---

## Q85

What is a StorageClass?

Excellent Interview Answer

StorageClass defines how storage should be provisioned.

Instead of manually creating disks,

Kubernetes automatically provisions them.

Example

```
PVC

↓

StorageClass

↓

AWS EBS

↓

Volume Created
```

---

Benefits

Automation

Consistency

Cloud Integration

---

Question

Why use StorageClasses?

No manual storage creation.

Automatic provisioning.

---

# Section 60

CSI

---

## Q86

What is CSI?

Excellent Interview Answer

CSI stands for

Container Storage Interface.

It is a standard interface allowing Kubernetes to communicate with different storage providers.

Instead of Kubernetes implementing drivers for every storage platform,

vendors provide CSI drivers.

Examples

AWS EBS CSI

Azure Disk CSI

Longhorn CSI

Ceph CSI

---

# Section 61

StatefulSets

---

## Q87

What is a StatefulSet?

Excellent Interview Answer

StatefulSets manage stateful applications.

Unlike Deployments,

Pods have

Stable Names

Stable Storage

Stable Network Identity

Example

```
postgres-0

postgres-1

postgres-2
```

Even after restart,

those names remain.

---

Question

Why not use Deployments?

Deployments assume Pods are interchangeable.

Databases are not.

StatefulSets preserve identity.

---

Question

Examples

PostgreSQL

MongoDB

Kafka

ZooKeeper

Elasticsearch

---

Question

Can StatefulSet Pods start simultaneously?

No.

They start sequentially.

```
postgres-0

↓

postgres-1

↓

postgres-2
```

Likewise,

they terminate in reverse order.

---

# Section 62

DaemonSets

---

## Q88

What is a DaemonSet?

Excellent Interview Answer

A DaemonSet ensures one Pod runs on every node.

When a new node joins,

a new Pod is automatically created.

---

Common Examples

Prometheus Node Exporter

Fluent Bit

Fluentd

Log Collectors

Monitoring Agents

---

Question

Why use DaemonSets?

Because monitoring and logging agents should exist on every node.

---

# Section 63

Jobs

---

## Q89

What is a Job?

Excellent Interview Answer

Jobs execute a task until completion.

Examples

Database Migration

Backup

Data Import

Image Processing

When successful,

the Pod exits.

Unlike Deployments,

Jobs are not expected to run forever.

---

# Section 64

CronJobs

---

## Q90

What is a CronJob?

Excellent Interview Answer

CronJobs execute Jobs on a schedule.

Examples

Daily Backup

Weekly Cleanup

Monthly Reports

Database Vacuum

---

Example

```yaml
schedule: "0 2 * * *"
```

Runs every day at 2 AM.

---

Question

Difference

Job

CronJob

Job

Runs once.

CronJob

Runs repeatedly.

---

# Section 65

Helm

This is probably your most important section.

---

## Q91

What is Helm?

Excellent Interview Answer

Helm is the package manager for Kubernetes.

It allows applications to be packaged, versioned, configured, and deployed using reusable templates called Charts.

Instead of managing dozens of YAML files manually,

Helm packages them into a single chart.

---

Question

Why Helm?

Advantages

Reusable

Parameterized

Versioned

Rollback Support

Simplifies Deployments

---

Question

What is a Chart?

A Chart is a package containing Kubernetes manifests and templates.

Typical structure

```
mychart/

Chart.yaml

values.yaml

templates/

charts/
```

---

Question

Purpose of Chart.yaml

Metadata

Version

Dependencies

Description

---

Question

Purpose of values.yaml

Configuration values.

Instead of editing YAML,

users override values.

Example

```
image.tag

replicas

resources

hostname

tls
```

---

Question

Templates

Helm templates use Go Template syntax.

Example

```
{{ .Values.image.tag }}
```

Helm renders templates into Kubernetes manifests before deployment.

---

# Section 66

Helm Lifecycle

---

Install

```bash
helm install palm ./chart
```

Upgrade

```bash
helm upgrade palm ./chart
```

Rollback

```bash
helm rollback palm 2
```

List Releases

```bash
helm list
```

History

```bash
helm history palm
```

---

Question

What is a Release?

A Release is a deployed instance of a Helm Chart.

You can install the same Chart multiple times with different release names.

---

Question

How does Helm perform rollbacks?

Helm stores release history.

Rollback restores a previous release revision.

---

Palm Project Question

Explain your Helm chart.

Excellent Answer

> My Helm chart deploys the frontend, backend, PostgreSQL, Services, Ingress, ConfigMaps, Secrets, and persistent storage. The `values.yaml` file centralizes configuration such as image tags, replica counts, resource limits, and ingress hosts. This allows me to deploy different environments using the same chart by overriding values without modifying templates.

---

# Common AI Follow-up Questions

### Why should PostgreSQL use a StatefulSet instead of a Deployment?

Because PostgreSQL requires stable network identities and persistent storage. StatefulSets provide predictable Pod names and stable volume associations, while Deployments treat Pods as interchangeable.

---

### Why is Helm preferred over plain YAML?

Helm reduces duplication, supports reusable templates, enables environment-specific configuration, provides release management, and simplifies upgrades and rollbacks.

---

### When would you use a Job instead of a Deployment?

Use a Job for finite tasks that should complete successfully, such as database migrations or backups. Deployments are intended for continuously running services.

---

### Why are Persistent Volume Claims used instead of mounting Persistent Volumes directly?

PVCs decouple applications from the underlying storage implementation. Developers request storage without needing to know whether it comes from AWS EBS, NFS, Longhorn, or another provider.



---

# Section 67

# Kubernetes Networking Policies

---

## Q92

### What is a NetworkPolicy?

### Excellent Interview Answer

By default, Kubernetes allows all Pods to communicate with each other.

A NetworkPolicy restricts network traffic between Pods based on labels, namespaces, ports, and IP blocks.

It acts as a firewall inside the cluster.

---

Example

```
Frontend

↓

Backend

Allowed

--------------------

Frontend

↓

Database

Denied
```

---

Requirements

NetworkPolicies only work if the cluster uses a CNI plugin that supports them, such as:

- Calico
- Cilium
- Weave Net (limited support)

---

Common Use Case

Only backend Pods should be able to access PostgreSQL.

---

# Section 68

# Admission Controllers

---

## Q93

### What are Admission Controllers?

Excellent Interview Answer

Admission Controllers intercept requests to the Kubernetes API **after authentication and authorization but before objects are stored in etcd**.

They can:

- Validate requests
- Reject invalid objects
- Mutate objects automatically

Flow

```
kubectl apply

↓

Authentication

↓

Authorization

↓

Admission Controllers

↓

etcd
```

---

Examples

- LimitRanger
- ResourceQuota
- NamespaceLifecycle
- MutatingAdmissionWebhook
- ValidatingAdmissionWebhook

---

# Section 69

# Pod Security

---

## Q94

How do you secure Pods?

Excellent Interview Answer

Production Pods should follow security best practices:

- Run as a non-root user
- Drop unnecessary Linux capabilities
- Use read-only root filesystems where possible
- Avoid privileged containers
- Use minimal base images
- Define resource requests and limits
- Store secrets in Kubernetes Secrets or an external secrets manager
- Restrict network access with NetworkPolicies

---

Example

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
```

---

Interview Trick Question

Is running as root inside a container safe?

No.

Containers share the host kernel. Running as root increases the impact of a container escape vulnerability.

---

# Section 70

# Kubernetes High Availability

---

## Q95

What makes a Kubernetes cluster highly available?

Excellent Interview Answer

A highly available cluster eliminates single points of failure.

Typical production setup:

- Multiple control plane nodes
- Load balancer in front of the API Server
- Highly available etcd
- Multiple worker nodes
- Applications deployed with multiple replicas
- Persistent storage with redundancy

---

Example

```
Load Balancer

↓

API Server 1

API Server 2

API Server 3

↓

etcd Cluster

↓

Worker Nodes
```

---

Question

Can Kubernetes be highly available with one worker node?

The control plane can remain available, but workloads cannot survive a node failure because all Pods are on the same node.

---

# Section 71

# Cluster Backup

---

## Q96

How do you back up Kubernetes?

Excellent Interview Answer

The most important backup is **etcd**, because it stores the cluster state.

Additionally, back up:

- Persistent Volumes
- Helm release history (if needed)
- Git repositories containing manifests or Helm charts
- External databases if applicable

Example

```bash
etcdctl snapshot save snapshot.db
```

---

# Section 72

# Kubernetes Upgrades

---

## Q97

How do you upgrade a Kubernetes cluster?

Excellent Interview Answer

A safe upgrade process is:

1. Read the release notes.
2. Back up etcd.
3. Upgrade the control plane.
4. Upgrade worker nodes one at a time.
5. Drain each node before upgrading.
6. Upgrade kubelet and kube-proxy.
7. Uncordon the node.
8. Verify cluster health.

---

Useful Commands

```bash
kubectl drain worker-1 --ignore-daemonsets

kubectl uncordon worker-1
```

---

# Section 73

# Troubleshooting

---

## Q98

A Pod is stuck in Pending. What do you check?

Excellent Interview Answer

Possible causes:

- No available resources
- Unsatisfied node affinity
- Untolerated taints
- PVC not bound
- Scheduler issues
- Image pull secret problems (rarely shows later)

Useful commands:

```bash
kubectl describe pod <pod-name>

kubectl get events

kubectl get nodes
```

---

## Q99

A Pod is in CrashLoopBackOff. What do you do?

Excellent Interview Answer

1. Check Pod logs:

```bash
kubectl logs <pod-name>
```

2. Describe the Pod:

```bash
kubectl describe pod <pod-name>
```

3. Check:

- Application errors
- Missing environment variables
- Missing Secrets or ConfigMaps
- Database connectivity
- Health probes
- Resource limits (OOMKilled)

---

## Q100

ImagePullBackOff

Possible causes:

- Incorrect image name
- Incorrect tag
- Image not pushed
- Authentication failure to private registry
- Network connectivity problems

Useful commands:

```bash
kubectl describe pod

kubectl get secret
```

---

## Q101

A Service has no traffic. What do you check?

Checklist

- Are Pods Running?
- Do labels match selectors?
- Does the Service have Endpoints?

```bash
kubectl get endpoints
```

- Is the application listening on the correct port?
- Does targetPort match containerPort?

---

## Q102

Ingress returns 404.

Possible causes

- Wrong host
- Wrong path
- Incorrect Service name
- Missing IngressClass
- Backend Service unavailable
- NGINX Ingress Controller not running

Useful commands

```bash
kubectl describe ingress

kubectl get ingress

kubectl logs -n ingress-nginx <controller-pod>
```

---

# Section 74

# Production Best Practices

---

## Q103

What are Kubernetes production best practices?

Excellent Interview Answer

- Use Deployments for stateless workloads
- Use StatefulSets for databases
- Configure resource requests and limits
- Use readiness and liveness probes
- Run multiple replicas
- Use Ingress instead of multiple NodePorts
- Store configuration in ConfigMaps
- Store sensitive data in Secrets or an external secret manager
- Implement RBAC
- Use NetworkPolicies
- Monitor with Prometheus and Grafana
- Centralize logs
- Keep manifests under version control
- Package applications with Helm
- Regularly back up etcd and persistent data

---

# Section 75

# Palm Project Walkthrough

---

## Q104

Explain your Palm project from a DevOps perspective.

Excellent Interview Answer

> I built an end-to-end production-oriented deployment pipeline for a Palm Management System. Infrastructure was provisioned using Terraform on AWS. Ansible configured the EC2 instance by installing Docker, K3s, Helm, NGINX Ingress, cert-manager, Prometheus, Grafana, Alertmanager, and Jenkins.

> The application consists of a React frontend, a Pyramid backend, and PostgreSQL. Each component is containerized with Docker and deployed to Kubernetes using Helm charts.

> The application is exposed through an NGINX Ingress Controller with TLS certificates automatically managed by cert-manager and Let's Encrypt.

> Jenkins automates the CI/CD pipeline by building Docker images, pushing them to a container registry, and deploying updated Helm releases to the K3s cluster.

> Monitoring is handled with Prometheus and Grafana, while Alertmanager sends notifications when defined thresholds are exceeded.

> Resource requests and limits are configured, Kubernetes Deployments provide self-healing and rolling updates, and persistent storage is used for PostgreSQL.

---

## Q105

What would you improve if this system served millions of users?

Model Answer

- Use Amazon EKS instead of a single-node K3s cluster.
- Deploy multiple worker nodes across availability zones.
- Move PostgreSQL to Amazon RDS or a highly available PostgreSQL cluster.
- Store static assets in Amazon S3 with CloudFront.
- Add Horizontal Pod Autoscalers.
- Use Cluster Autoscaler.
- Replace local storage with cloud-managed persistent volumes.
- Use a centralized logging stack such as Loki or the ELK stack.
- Store secrets in AWS Secrets Manager or HashiCorp Vault.
- Use Argo CD or Flux for GitOps-based continuous deployment.

---

# Section 76

# Common AI Interview Questions

---

## Q106

Describe the difference between Kubernetes and Docker in one minute.

Model Answer

> Docker is a containerization platform that packages applications and their dependencies into portable images. Kubernetes is a container orchestration platform that automates deployment, scaling, networking, self-healing, and lifecycle management for large numbers of containerized applications. Docker solves packaging, while Kubernetes solves orchestration.

---

## Q107

What is the biggest challenge you faced in your Palm project?

Model Answer

> One challenge was configuring end-to-end HTTPS in a K3s environment. I integrated NGINX Ingress with cert-manager and Let's Encrypt, verified DNS resolution, configured the ClusterIssuer, and ensured certificates renewed automatically. This gave the application secure HTTPS access without manual certificate management.

---

## Q108

Why should we hire you?

Model Answer

> I combine several years of Python backend development experience with hands-on DevOps skills. I've built and deployed a complete production-style platform using Terraform, Ansible, Docker, Kubernetes, Helm, Jenkins, Prometheus, Grafana, and AWS. Beyond understanding the individual tools, I understand how they integrate into a reliable CI/CD pipeline and can troubleshoot issues across the full deployment lifecycle.

---

# Kubernetes Rapid Review

Know these commands without hesitation:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get ingress
kubectl get pvc
kubectl get pv
kubectl get nodes
kubectl describe pod <name>
kubectl logs <pod>
kubectl exec -it <pod> -- sh
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>
kubectl scale deployment <name> --replicas=5
kubectl apply -f file.yaml
kubectl delete -f file.yaml
kubectl drain <node> --ignore-daemonsets
kubectl uncordon <node>
```

---

# Final Kubernetes Cheat Sheet

Remember these relationships:

```
Deployment
    ↓
ReplicaSet
    ↓
Pods
    ↓
Containers

Service
    ↓
Endpoints
    ↓
Pods

Ingress
    ↓
Service
    ↓
Pods

PVC
    ↓
PV
    ↓
Storage

Scheduler
    ↓
Assigns Pods

kubelet
    ↓
Runs Pods

Controller Manager
    ↓
Maintains Desired State

API Server
    ↓
Cluster Entry Point

etcd
    ↓
Cluster State Database
```
