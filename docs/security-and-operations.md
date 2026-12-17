# Security & Operations

This page separates what is currently known from the checks that still need to be performed.

## Known configuration

- The firewall interface is `ens33`.
- The interface is assigned to the firewalld `public` zone.
- External testing used a Cloudflare Quick Tunnel.
- MongoDB is hosted on a separate VM from the application.
- The application uses a local MongoDB database named `sanda`.

## Checks to complete

### Network exposure

- [ ] Record active firewalld services and ports on each VM.
- [ ] Confirm MongoDB is reachable only from the application VM and required administration sources.
- [ ] Confirm Nginx forwards only to the intended application upstream.
- [ ] Record which host runs `cloudflared` and which local service the tunnel targets.

### Identity and secrets

- [ ] Confirm administrative access uses named accounts and appropriately restricted privileges.
- [ ] Check SSH access policy and key-based authentication.
- [ ] Keep database passwords, Stripe secrets, session secrets, and API credentials outside Git.
- [ ] Review file permissions for application environment files.

### Backup and recovery

- [ ] Document the MongoDB backup method and verify that a restore can be completed.
- [ ] Record how VM snapshots are used and their limitations.
- [ ] Document application and Nginx configuration backup locations.

## Evidence worth adding

Keep evidence focused. A screenshot or short command result is enough when it proves a useful point.

- VM power state and assigned resources in ESXi.
- `systemctl status` for the relevant services.
- `nginx -t` output after validating the active configuration.
- A successful application health check.
- A controlled database connectivity test from the application VM.
- A backup and restore test result.

Redact usernames, tokens, public endpoints, and other sensitive values before publishing.

Do not mark a check as complete until it has been performed and its result reviewed.
