# Architecture

The lab uses three separate CentOS Stream 10 virtual machines on VMware ESXi. Each VM has one primary responsibility.

## Topology

```mermaid
flowchart TB
    subgraph External["External access"]
      Client["Browser / Client"]
      Tunnel["Cloudflare Quick Tunnel"]
    end

    subgraph ESXi["VMware ESXi host"]
      subgraph Network["VM network — 192.168.67.0/24"]
        Proxy["Nginx VM<br/>192.168.67.133<br/>Nginx 1.26.3"]
        App["App VM<br/>192.168.67.131<br/>Node.js 22 / Express"]
        DB["DB VM<br/>192.168.67.132<br/>MongoDB 8.0.32"]
      end
    end

    Client --> Tunnel
    Tunnel --> Proxy
    Proxy --> App
    App --> DB
```

## Request path

1. A user opens the application through the temporary Cloudflare Quick Tunnel URL.
2. The tunnel forwards the request to the Nginx entry point.
3. Nginx reverse-proxies the request to the application VM.
4. The Node.js / Express application communicates with MongoDB on the database VM.

The exact upstream address, listener ports, tunnel command, and Nginx server-block settings will be added after checking the current configuration files.

## Component responsibilities

| Component | Responsibility |
|---|---|
| VMware ESXi | Hosts and manages the virtual machines |
| Nginx VM | Web entry point and reverse proxy |
| App VM | Runs the application services |
| DB VM | Stores application data in MongoDB |
| Cloudflare Quick Tunnel | Temporary external access during testing |

## Design choices

**Separate roles.** Keeping the proxy, application, and database on different VMs makes the communication path easier to understand and allows each service to be administered independently.

**Local database.** MongoDB runs in the lab instead of relying on a managed external database service.

**Temporary external access.** Cloudflare Quick Tunnel is useful for controlled testing, but should not be described as a permanent production access design.

## Items to verify

- Nginx upstream target and listening ports.
- Which host runs `cloudflared` and which local service the tunnel targets.
- VM network attachment and subnet configuration.
- Firewall rules and allowed source/destination paths.
- MongoDB bind address and authentication configuration.
