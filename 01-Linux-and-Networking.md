# Linux & Networking Interview Handbook

Target Interview:

Senior / Mid-Level DevOps Engineer

AI Interview (Micro1 Zara)

---

# Table of Contents

1. Linux Basics
2. File System
3. Permissions
4. Processes
5. Services
6. Logs
7. Disk Management
8. Memory Management
9. Networking
10. DNS
11. HTTP/HTTPS
12. SSH
13. Firewalls
14. Performance Troubleshooting
15. Scenario Questions
16. Follow-up Questions
17. Palm Project Questions

---

# Linux Fundamentals

## Q1

### What is Linux?

### Excellent Answer

Linux is an open-source Unix-like operating system kernel created by Linus Torvalds in 1991. Most Linux distributions combine the Linux kernel with GNU utilities, package managers, and additional software to provide a complete operating system. Linux is widely used in servers, cloud environments, embedded systems, containers, and Kubernetes because it is stable, secure, highly configurable, and resource-efficient.

---

### Follow-up

Why is Linux preferred for servers?

### Answer

Because Linux

- is stable
- has low resource consumption
- has strong security
- supports automation
- has excellent networking
- is free
- is cloud native

---

### Expected follow-up

Name common Linux distributions.

### Answer

- Ubuntu
- Debian
- RHEL
- Rocky Linux
- AlmaLinux
- CentOS Stream
- Amazon Linux
- SUSE

---

### AI Interview Tip

Don't say

> Linux is an operating system.

Instead say

Linux is the kernel, while Ubuntu, Debian, Rocky Linux, and Amazon Linux are complete operating systems (distributions) built around the Linux kernel.

That answer sounds significantly stronger.

---

# Linux File System

## Q2

### Explain the Linux directory structure.

### Excellent Answer

```
/
Root directory

├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

Know every one.

### /etc

Stores configuration files.

Examples

- `/etc/passwd`
- `/etc/shadow`
- `/etc/hosts`
- `/etc/fstab`
- `/etc/ssh/sshd_config`

### /var

Stores variable data.

Examples

- logs
- mail
- cache
- databases

### /proc

Virtual filesystem.

Contains process information.

Examples

```
cat /proc/cpuinfo

cat /proc/meminfo
```

### /sys

Kernel information.

### /home

User home directories.

### /root

Root user's home.

Not the same as `/`

---

### Interview Question

Where are logs stored?

### Answer

Usually

`/var/log`

### Question

Where are SSH settings?

### Answer

`/etc/ssh/`

### Question

Where are services defined?

### Answer

`/etc/systemd/system`

and

`/lib/systemd/system`

---

# Navigation Commands

Know these instantly.

- `pwd`
- `ls`
- `cd`
- `mkdir`
- `touch`
- `cp`
- `mv`
- `rm`
- `find`
- `locate`
- `which`
- `whereis`

### Question

Difference between

`find`

`locate`

### Answer

`find`

Searches filesystem live

`locate`

Uses database

Much faster

### Question

Find every yaml file

```
find / -name "*.yaml"
```

### Question

Find files larger than 1 GB

```
find / -size +1G
```

---

# File Permissions

Probably guaranteed.

### Question

Explain

`-rwxr-xr--`

### Answer

Owner

`rwx`

7

Group

`r-x`

5

Others

`r--`

4

Total

754

### Question

Difference

`chmod`

`chown`

### Answer

`chmod`

Changes permissions

`chown`

Changes ownership

### Question

Difference

Hard Link

Soft Link

### Excellent Answer

Hard Link

- same inode
- cannot cross filesystem
- survives original filename deletion

Soft Link

- pointer
- different inode
- can cross filesystem
- breaks if original removed

---

# Processes

### Question

How do you see running processes?

```
ps aux

top

htop
```

### Question

Kill process

```
kill PID

kill -9 PID

pkill nginx
```

### Question

Difference

`kill`

`kill -9`

### Answer

`kill`

SIGTERM

Allows cleanup

`kill -9`

SIGKILL

Immediate termination

### Question

What is PID 1?

### Answer

systemd

(or init)

First process started

Responsible for managing services.

---

# Services

### Question

How do you start nginx?

```
systemctl start nginx
```

Stop

```
systemctl stop nginx
```

Restart

```
systemctl restart nginx
```

Enable on boot

```
systemctl enable nginx
```

### Question

Difference

`service`

`systemctl`

### Answer

systemctl manages systemd.

service is older compatibility wrapper.

---

# Logs

### Question

View service logs

```
journalctl -u nginx
```

Follow logs

```
journalctl -f
```

Kernel logs

```
dmesg
```

### Question

Application logs?

Usually

`/var/log/`

or application-specific directories.

---

# Disk

### Question

Disk usage

```
df -h
```

Directory size

```
du -sh *
```

Largest directories

```
du -ah / | sort -rh | head
```

### Question

Filesystem full.

What do you check?

### Excellent Answer

1. Logs
2. Docker images
3. Docker volumes
4. Old backups
5. Cache
6. Temporary files
7. Deleted open files

---

# Memory

### Question

Memory usage

```
free -h
```

### Question

CPU

```
top

htop

vmstat
```

### Question

Swap

```
swapon --show
```

---

# Networking

This section is extremely important.

### Question

Difference

TCP

UDP

### Excellent Answer

TCP

- Reliable
- Ordered
- Connection-oriented
- Acknowledgements
- Retransmissions

Examples

- HTTP
- HTTPS
- SSH
- MySQL

UDP

- Fast
- No connection
- No guarantee

Examples

- DNS
- VoIP
- Streaming
- Gaming

### Question

Explain TCP Three-Way Handshake.

### Excellent Answer

1. Client sends SYN to server.
2. Server replies with SYN-ACK.
3. Client sends ACK.

The connection is then established, ensuring both sides can send and receive data.

### Question

Explain Four-Way TCP Termination.

1. FIN
2. ACK
3. FIN
4. ACK

### Question

Difference

Public IP

Private IP

Private ranges

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

### Question

What is CIDR?

Example

`192.168.1.0/24`

### Answer

256 addresses

254 usable hosts

### Question

What happens when typing

`https://google.com`

### Excellent Answer

1. Browser checks cache.
2. DNS lookup resolves the domain to an IP address.
3. Browser establishes a TCP connection using the three-way handshake.
4. TLS handshake negotiates encryption and validates the server certificate.
5. Browser sends an HTTPS request.
6. Server processes the request and returns an HTTPS response.
7. Browser downloads additional resources (CSS, JavaScript, images).
8. Browser renders the page.

### Question

DNS

What is it?

### Answer

DNS translates domain names into IP addresses.

### Common DNS Records

- A
- AAAA
- CNAME
- MX
- TXT
- NS
- PTR

Know all.

### Question

Difference

A

CNAME

### Answer

A points directly to an IPv4 address.

CNAME aliases one hostname to another hostname.

---

# HTTP

### Question

Difference

HTTP

HTTPS

### Answer

HTTPS is HTTP encrypted with TLS.

Provides

- Authentication
- Integrity
- Encryption

### Question

Common HTTP Methods

- GET
- POST
- PUT
- PATCH
- DELETE
- HEAD
- OPTIONS

### Question

Difference

PUT

PATCH

PUT replaces an entire resource.

PATCH modifies only specified fields.

### Question

Difference

401

403

404

500

502

503

### Excellent Answer

401 Unauthorized: Authentication required or invalid.

403 Forbidden: Authenticated but not permitted.

404 Not Found: Resource does not exist.

500 Internal Server Error: Application error.

502 Bad Gateway: Upstream server returned an invalid response.

503 Service Unavailable: Service is temporarily unavailable, often due to maintenance or overload.

---

# SSH

### Question

How does SSH authentication work?

### Answer

Client presents its public key identity. The server verifies the corresponding public key in `~/.ssh/authorized_keys`. If it matches the client's private key during the challenge-response process, access is granted without sending the private key over the network.

### Question

Generate SSH key

```
ssh-keygen -t ed25519
```

### Question

Copy SSH key

```
ssh-copy-id user@host
```

---

# Firewalls

### Question

Difference

iptables

ufw

firewalld

### Answer

iptables is the low-level packet filtering framework.

ufw is a simple frontend commonly used on Ubuntu.

firewalld is a dynamic firewall manager commonly used on RHEL-based systems.

---

# Performance Troubleshooting

### Question

Server is slow.

How do you troubleshoot?

### Excellent Answer

- Verify CPU utilization (top, htop, mpstat).
- Check memory and swap (free -h, vmstat).
- Check disk usage (df -h) and disk I/O (iostat, iotop).
- Check network connections (ss -tulpn, netstat).
- Review system logs (journalctl, /var/log).
- Identify resource-intensive processes.
- Check recent deployments or configuration changes.
- Verify external dependencies (database, APIs, DNS).

---

# Scenario Questions

## Scenario 1

The website is down.

What do you do?

### Model Answer

- Verify the issue from multiple locations.
- Check DNS resolution.
- Confirm the server is reachable.
- Check firewall rules.
- Verify the web server service (Nginx/Apache).
- Review application logs.
- Check database connectivity.
- Identify recent deployments.
- Roll back if the issue started after a deployment.
- Monitor recovery and communicate status.

## Scenario 2

Port 443 is not responding.

### Checklist

- Is the process listening? (ss -tulpn)
- Is the service running? (systemctl status nginx)
- Is the firewall allowing traffic?
- Is the Security Group configured correctly?
- Is the TLS certificate valid?
- Is another process already using the port?

---

# Palm Project Questions

### Q: Why did you choose K3s instead of standard Kubernetes?

### Model Answer

I selected K3s because it provides the core Kubernetes functionality while consuming significantly fewer resources. Since my project targets a single EC2 instance with limited CPU and memory, K3s offered a production-like Kubernetes environment without the overhead of a full upstream installation.

### Q: Why use both Terraform and Ansible?

### Model Answer

Terraform provisions cloud infrastructure declaratively, including EC2 instances, IAM roles, and S3 buckets. Once the infrastructure exists, Ansible connects over SSH to configure the operating system, install software such as Docker, K3s, Helm, Jenkins, Prometheus, and Grafana, and deploy the application. This separation keeps infrastructure provisioning and configuration management clean and maintainable.

---

# Final Advice for the AI Interview

When answering:

- Keep responses between 45 and 90 seconds unless asked to elaborate.
- Start with a one-sentence definition.
- Follow with 2–4 key technical points.
- End with a practical example from your Palm project whenever possible.
- Avoid one-word answers. The AI interviewer scores both technical accuracy and clarity of explanation.
