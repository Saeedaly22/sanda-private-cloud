# Architecture & Request Flow

Sanda separates the application stack into three Linux virtual machines hosted on VMware ESXi.

## High-Level Design

```mermaid
flowchart LR
    Client["Client / Browser"]
    Tunnel["Cloudflare Quick Tunnel"]
    Proxy["Nginx VM<br/>192.168.67.133"]
    App["Application VM<br/>192.168.67.131"]
    DB["Database VM<br/>192.168.67.132"]

    Client --> Tunnel
    Tunnel --> Proxy
    Proxy --> App
    App --> DB
```

## Component Roles

| Component | Role |
|---|---|
| VMware ESXi | Hosts the virtual machines and provides the virtualization layer. |
| Nginx VM | Provides the web entry point and reverse-proxy service. |
| Application VM | Runs the Node.js / Express application. |
| Database VM | Runs MongoDB and stores the application's `sanda` database. |
| Cloudflare Quick Tunnel | Provides temporary external access for testing. |

## Request Flow

1. A client reaches the test application through the Cloudflare Quick Tunnel.
2. Nginx receives web traffic and acts as the reverse proxy for the application.
3. The Node.js / Express service runs on the dedicated application VM.
4. MongoDB runs separately on the database VM.

The tunnel is used for testing access. The project does not claim a permanent public ingress design or production-grade availability.

## Why Separate the Roles?

- **Operational clarity:** each VM has a focused responsibility.
- **Independent administration:** web, application, and database services can be managed separately.
- **Troubleshooting:** the request path is easier to reason about when the layers are separated.
- **Room to evolve:** the environment can later be extended with monitoring, automated backups, configuration management, or infrastructure as code.
