# Architecture & Request Flow

Sanda runs its application stack on three Linux virtual machines hosted by VMware ESXi. Cloudflare Quick Tunnel is an optional external access path used for testing; it does not host or run any of the application services.

## Core VM Layout

```mermaid
flowchart TB
    subgraph ESXi["VMware ESXi host"]
      subgraph VMNetwork["Virtual machine environment"]
        Nginx["Nginx VM<br/>192.168.67.133"]
        App["Application VM<br/>192.168.67.131"]
        DB["Database VM<br/>192.168.67.132"]
        Nginx --> App
        App --> DB
      end
    end

    Local["Client on the lab network"] --> Nginx
    Remote["Remote client"] -. "optional testing access" .-> Tunnel["Cloudflare Quick Tunnel"]
    Tunnel -. "forwards to lab entry point" .-> Nginx
```

The solid lines represent the core application path. The dotted lines represent optional remote access for testing.

## Component Roles

| Component | Role |
|---|---|
| VMware ESXi | Hosts the virtual machines. |
| Nginx VM | Receives web requests and acts as a reverse proxy. |
| Application VM | Runs the Node.js / Express application. |
| Database VM | Runs MongoDB and stores the application's `sanda` database. |
| Cloudflare Quick Tunnel | Optional external access path for testing; not part of the application hosting layer. |

## Request Flow

### Within the lab

1. A client on the lab network reaches the Nginx VM.
2. Nginx forwards the request to the application service.
3. The application communicates with MongoDB on the dedicated database VM.

### From outside the lab

Cloudflare Quick Tunnel was used as a temporary way to reach the lab from outside. It forwards incoming requests to a configured local origin. It does not replace VMware, the Linux VMs, Nginx, the application, or MongoDB.

## Why Separate the Roles?

- **Operational clarity:** each VM has a focused responsibility.
- **Independent administration:** web, application, and database services can be managed separately.
- **Troubleshooting:** each layer can be inspected independently.
- **Room to evolve:** the environment can later be extended with monitoring, automated backups, configuration management, or infrastructure as code.
