# Sanda — Self-Hosted Application Infrastructure

**A VMware ESXi-based private-cloud lab for hosting a multi-tier application on separate Linux virtual machines.**

Sanda is a hands-on infrastructure project built to run an application stack in a self-managed virtual environment. The setup separates the web entry point, application runtime, and database into three CentOS Stream 10 VMs, making the infrastructure easier to operate and understand.

## Project Highlights

- Built a **three-VM environment** on VMware ESXi, with dedicated roles for Nginx, the application, and the database.
- Configured **Nginx as a reverse proxy** and used **Cloudflare Quick Tunnel** for temporary external access during testing.
- Ran a **Node.js / Express** application and a separate **MongoDB** database.
- Managed Linux services, network configuration, and host firewall settings as part of the deployment.

## Architecture

```mermaid
flowchart LR
    User["Client"] --> Tunnel["Cloudflare Quick Tunnel"]
    Tunnel --> Nginx["Nginx Reverse Proxy<br/>192.168.67.133"]
    Nginx --> App["Application VM<br/>Node.js / Express<br/>192.168.67.131"]
    App --> DB["Database VM<br/>MongoDB<br/>192.168.67.132"]
```

The design separates the public-facing web entry point from the application runtime and database services. Cloudflare Quick Tunnel was used for temporary testing access, not as a permanent production ingress solution.

## Technology Stack

| Area | Technologies |
|---|---|
| Virtualization | VMware ESXi |
| Operating systems | CentOS Stream 10 |
| Web / reverse proxy | Nginx 1.26.3 |
| Application runtime | Node.js 22.23.2, npm 10.9.8, Express |
| Database | MongoDB 8.0.32 |
| External testing access | Cloudflare Quick Tunnel |
| Linux operations | systemd, firewalld, Linux networking |

## Virtual Machine Layout

| VM | Responsibility | IP address |
|---|---|---|
| Nginx | Web entry point and reverse proxy | `192.168.67.133` |
| App | Node.js / Express application | `192.168.67.131` |
| DB | MongoDB database (`sanda`) | `192.168.67.132` |

The lab runs on an ESXi host with 8 CPU cores and 16 GB RAM. The virtual-machine resource allocations are managed at the hypervisor level.

## Engineering Focus

This project demonstrates practical work with:

- Virtual machine provisioning and role separation.
- Linux server administration and service management.
- Reverse-proxy configuration with Nginx.
- Application and database deployment on separate servers.
- Network and firewall configuration in a self-managed lab.
- Temporary external access for application testing.

## Project Documentation

- [Architecture & Request Flow](docs/architecture.md)
- [Infrastructure & Software Inventory](docs/environment.md)
- [Operations & Security](docs/security-and-operations.md)

## Scope

Sanda is a personal, lab-scale infrastructure project. It demonstrates a self-hosted multi-VM application environment; it is **not** presented as a production-grade, highly available, or fault-tolerant platform.

No credentials, API keys, payment secrets, or live environment values are included in this repository.
