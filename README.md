# Sanda — Self-Hosted Application Infrastructure

**A VMware ESXi-based private-cloud lab hosting an application stack across three Linux virtual machines.**

Sanda is a hands-on infrastructure project built to run an application in a self-managed virtual environment. The services are separated by role: Nginx handles incoming web requests, the application runs on its own VM, and MongoDB runs on a dedicated database VM.

## Project Highlights

- Built a **three-VM environment** on VMware ESXi using CentOS Stream 10.
- Deployed the **Node.js / Express application** and **MongoDB** on separate virtual machines.
- Configured **Nginx as a reverse proxy** in front of the application.
- Managed Linux services, network settings, and host firewall configuration.
- Used **Cloudflare Quick Tunnel only as an optional way to reach the lab externally during testing**. It is not part of the hosting stack.

## Core Architecture

The application stack runs on the VMs. Cloudflare is not used to host or run the application.

```mermaid
flowchart LR
    subgraph ESXi["VMware ESXi host"]
      Nginx["Nginx VM<br/>192.168.67.133"]
      App["Application VM<br/>Node.js / Express<br/>192.168.67.131"]
      DB["Database VM<br/>MongoDB<br/>192.168.67.132"]
      Nginx --> App
      App --> DB
    end
    Remote["Remote client"] -. "optional external access" .-> Tunnel["Cloudflare Quick Tunnel"]
    Tunnel -. "forwards to lab entry point" .-> Nginx
    Local["Local client"] --> Nginx
```

The solid path shows the core service layout. The dotted path shows the optional external access method used for testing; it is not required for the application to run inside the VM environment.

## Technology Stack

| Area | Technologies |
|---|---|
| Virtualization | VMware ESXi |
| Operating systems | CentOS Stream 10 |
| Web / reverse proxy | Nginx 1.26.3 |
| Application runtime | Node.js 22.23.2, npm 10.9.8, Express |
| Database | MongoDB 8.0.32 |
| Linux administration | systemd, firewalld, Linux networking |
| Optional external access | Cloudflare Quick Tunnel |

## Virtual Machine Layout

| VM | Responsibility | IP address |
|---|---|---|
| Nginx | Web entry point and reverse proxy | `192.168.67.133` |
| App | Node.js / Express application | `192.168.67.131` |
| DB | MongoDB database (`sanda`) | `192.168.67.132` |

The lab runs on an ESXi host with 8 CPU cores and 16 GB RAM. The virtual-machine resource allocations are managed at the hypervisor level.

## What This Project Demonstrates

- Provisioning and organizing virtual machines.
- Separating web, application, and database responsibilities.
- Deploying and operating Linux-based application services.
- Configuring Nginx as a reverse proxy.
- Managing network connectivity and firewall settings.
- Providing optional external access for testing without making it a dependency of the application stack.

## Project Documentation

- [Architecture & Request Flow](docs/architecture.md)
- [Infrastructure & Software Inventory](docs/environment.md)
- [Operations & Security](docs/security-and-operations.md)

## Scope

Sanda is a personal, lab-scale infrastructure project. It demonstrates a self-hosted multi-VM application environment; it is **not** presented as a production-grade, highly available, or fault-tolerant platform.

No credentials, API keys, payment secrets, or live environment values are included in this repository.
