# Sanda Private Cloud

**A small virtualized environment for running an application stack — from the reverse proxy to the database.**

Sanda is a hands-on private-cloud lab built on **VMware ESXi** and **CentOS Stream 10**. It explores how web entry, application, and database services work together when they run on separate Linux virtual machines.

> Personal infrastructure lab and learning project. This is not presented as a production-grade or highly available cloud platform.

## At a glance

| Layer | Implementation |
|---|---|
| Virtualization | VMware ESXi |
| Guest operating systems | CentOS Stream 10 |
| Web entry point | Nginx 1.26.3 |
| Application | Node.js 22.23.2, npm 10.9.8, Express |
| Database | MongoDB 8.0.32 |
| External access during testing | Cloudflare Quick Tunnel |
| Application database | `sanda` |

## The architecture

The environment separates the main responsibilities across three VMs:

```mermaid
flowchart TD
    U["User / Browser"] --> T["Cloudflare Quick Tunnel"]
    T -. "target to verify" .-> N["Nginx Reverse Proxy<br/>192.168.67.133"]
    N -. "upstream to verify" .-> A["Application VM<br/>192.168.67.131"]
    A -. "connection to test" .-> D["Database VM<br/>MongoDB 8.0.32<br/>192.168.67.132"]
```

- **Nginx VM** — web entry point and reverse proxy.
- **Application VM** — runs the Node.js / Express application.
- **Database VM** — runs MongoDB, using the `sanda` database.

The Quick Tunnel was used for temporary external access during testing. The diagram shows the likely ingress path, but the actual tunnel origin and Nginx upstream have not yet been confirmed from the live configuration. It is not a permanent production ingress design.

## The lab environment

Based on the lab details previously shared, the ESXi host snapshot is **8 CPU cores, 16 GB DDR5 RAM, and approximately 150 GB of free storage**. These figures have not been re-read from ESXi during this documentation pass.

| VM | Role | Address |
|---|---|---|
| App | Node.js / Express application | `192.168.67.131` |
| DB | MongoDB | `192.168.67.132` |
| Nginx | Reverse proxy / web entry point | `192.168.67.133` |

Per-VM CPU, memory, and disk allocations are not listed until verified from the ESXi inventory.

## What this project explores

- Running Linux servers as separate virtual machines.
- Separating the proxy, application, and database roles.
- Connecting services over a private network.
- Using Nginx as a reverse proxy.
- Providing temporary external access through Cloudflare Tunnel.
- Operating a local MongoDB database for the application.

## Explore the project

| Guide | What you'll find |
|---|---|
| [Architecture](docs/architecture.md) | Components, request flow, and design choices |
| [Environment](docs/environment.md) | VM inventory, host resources, and software versions |
| [Security & Operations](docs/security-and-operations.md) | Known settings and practical validation checklist |

## Current status

This documentation captures the known lab configuration. The next pass will add verified vSphere resource allocations, network settings, Nginx configuration excerpts, service checks, and test evidence.

The goal is simple: show what was actually built, how the pieces connect, what broke, and what was learned — without turning the README into a long command dump.

## Security note

No credentials, API keys, payment secrets, or live environment values belong in this repository. The application includes a Stripe integration; its private credentials and deployment configuration are intentionally excluded.
