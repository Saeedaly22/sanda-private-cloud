# Infrastructure & Software Inventory

A compact reference for the Sanda lab environment.

## Hypervisor

| Resource | Lab configuration |
|---|---|
| Hypervisor | VMware ESXi |
| Host CPU | 8 cores |
| Host memory | 16 GB DDR5 |
| Free storage snapshot | Approximately 150 GB |

## Virtual Machines

| VM | Operating system | Primary role | IP address |
|---|---|---|---|
| Nginx | CentOS Stream 10 | Nginx reverse proxy | `192.168.67.133` |
| App | CentOS Stream 10 | Node.js / Express application | `192.168.67.131` |
| DB | CentOS Stream 10 | MongoDB database | `192.168.67.132` |

## Software Versions

| Software | Version |
|---|---|
| Nginx | 1.26.3 |
| Node.js | 22.23.2 |
| npm | 10.9.8 |
| MongoDB | 8.0.32 |

The application uses the MongoDB database named `sanda`.

## Network & Firewall

- The VM addresses are configured in the `192.168.67.x` range.
- The firewall interface referenced in the lab configuration is `ens33`.
- The recorded firewalld zone for that interface is `public`.

Detailed subnet, gateway, and allowed-port information is intentionally not listed here. Only add those values after checking the active guest and firewall configuration.
