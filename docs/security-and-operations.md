# Operations & Security

This page captures the main operational considerations for the Sanda lab without turning the project overview into a command-by-command setup guide.

## Service Operations

The application stack runs on separate Linux virtual machines:

- **Nginx:** reverse-proxy service on the dedicated web VM.
- **Application:** Node.js / Express service on the application VM.
- **Database:** MongoDB service on the database VM.
- **External testing:** Cloudflare Quick Tunnel can provide temporary remote access; the application does not depend on it to run inside the lab.

Useful checks when maintaining the lab:

```bash
# Check service state
sudo systemctl status nginx
sudo systemctl status mongod

# Validate Nginx configuration
sudo nginx -t

# Review firewall configuration
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

Run each command on the VM that hosts the relevant service.

## Security Considerations

- Keep database, application, and web-entry responsibilities separated.
- Review firewalld rules and allow only the ports required by each service.
- Restrict database access to the application and necessary administration paths.
- Keep passwords, API credentials, payment secrets, and private keys outside source control.
- Treat Cloudflare Quick Tunnel as optional testing access, not as a replacement for a production ingress and security design.

## Operational Improvements

Potential next steps for the lab include:

- Centralized logs and basic service monitoring.
- Automated database backups with a tested restore procedure.
- Configuration backup for Nginx and application services.
- Infrastructure provisioning and repeatable configuration using Terraform or Ansible.

These are improvement areas, not claims that the features are already implemented.
