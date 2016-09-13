This guide is for those who want to run Cobra on their own hardware instead of on Heroku. If you don't have particularly powerful hardware, or just want to try out Cobra, we recommend deploying to Heroku or following the Local Deployment guide.

## Pre-Flight Checklist
Cobra can be run on a single machine through a hypervisor/container solution, or spread out across multiple machines. The following specifications assume a potential user base of ~50,000 users.
### Single-Tenant
- Dedicated hardware
- CPU: 8 core or better; x64 or x86_64
- RAM: 16 GB or more
- OS: Ubuntu 14.04 or better (host and containers)
- Storage: 256 GB HDD (SSD is a plus)
- Hypervisor: Docker/OpenVZ
- Dual dedicated NICs

### Multi-Tenant
- Dedicated or non-paravirtualized hardware
- CPU: 2 core or better; x64 or x86_64
- RAM: 4 GB or more
- OS: Ubuntu 14.04 or better
- Storage: 50 GB HDD (SSD is a plus)
- Dual dedicated NICs

Here are some other things you should check for before starting a production deploy.
- [ ] Server orchestration software (Foreman/Puppet)
- [ ] Production-grade Redis server with HA on dedicated internal network
- [ ] Production-grade Memcachier server with HA on dedicated internal network
- [ ] Production-grade PostgreSQL serverwith HA on dedicated internal network with automated backups
- [ ] Production-grade RabbitMQ server on dedicated internal network
- [ ] NGinx load balancing if you plan to have more than one `web` container
- [ ] Firewall allows port 80/433 connections to NGinx load balancer or dedicated `web` container
- [ ] Custom domain is properly configured
- [ ] HTTPS is properly configured

[TODO: do rest of stuff]