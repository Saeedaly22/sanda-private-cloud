# Environment

This page records infrastructure details previously shared for the Sanda lab. They have not all been re-checked live in VMware or on the guest OS during this documentation pass. Treat version and resource values as a reported snapshot until refreshed from the running systems.

## Hypervisor host

| Resource | Current lab snapshot |
|---|---|
| Hypervisor | VMware ESXi |
| CPU | 8 cores |
| Memory | 16 GB DDR5 |
| Free storage | Approximately 150 GB |

Free storage is a point-in-time figure, not the total datastore capacity or a per-VM disk allocation.

## Virtual machines

| VM | IP address | Operating system | Main role |
|---|---|---|---|
| App | `192.168.67.131` | CentOS Stream 10 | Node.js / Express |
| DB | `192.168.67.132` | CentOS Stream 10 | MongoDB |
| Nginx | `192.168.67.133` | CentOS Stream 10 | Nginx reverse proxy |

## Software versions

| Component | Version / detail |
|---|---|
| Nginx | 1.26.3 |
| Node.js | 22.23.2 |
| npm | 10.9.8 |
| MongoDB | 8.0.32 |
| MongoDB database | `sanda` |

## Network and firewall

- The guest interface referenced in the firewall configuration is `ens33`.
- The active firewalld zone recorded for that interface is `public`.
- The configured VM addresses are `192.168.67.131`, `192.168.67.132`, and `192.168.67.133`.
- The subnet mask, default gateway, and exact network prefix still need confirmation from the guest network configuration.

Allowed ports and detailed firewall rules have not yet been recorded. They should be captured from the running system before being documented as the intended configuration.

## To capture during the next lab review

- VM vCPU, RAM, and virtual-disk allocation from ESXi.
- Datastore name, capacity, provisioned space, and free space.
- Guest OS kernel versions and hostnames.
- VM network / port-group names and virtual NIC details.
- IP addressing, gateway, DNS, and route configuration.
- Nginx listeners and upstream configuration.
- MongoDB bind settings, authentication, and backup approach.
