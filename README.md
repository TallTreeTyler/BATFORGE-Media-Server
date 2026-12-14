# BATFORGE Automated Media Server

### Self-Hosted Media Infrastructure & Process Automation

**Developer & Administrator:** Tyler Clark  
**Project:** BATFORGE  
**Status:** Operational / Continuous Development

## Project Overview

BATFORGE Automated Media Server is a self-hosted media management platform designed to automate media ingestion, file transfers, centralized storage, and content delivery across multiple Linux systems.

The project demonstrates practical experience in Linux administration, virtualization, distributed services, scheduled automation, and infrastructure troubleshooting.

## Technology Stack

| Technology | Purpose |
|---|---|
| Proxmox VE | Virtualized infrastructure |
| LXC | Containerized application hosting |
| Linux | Server operating environment |
| Jellyfin | Centralized media management |
| Automatic Ripping Machine | Automated media ingestion |
| rsync | Automated file synchronization |
| Cron | Scheduled task execution |
| Bash | System administration and scripting |
| SSH | Remote system administration |
| Alfred Core | Automated notifications |
| Twilio | SMS notification delivery |

## System Architecture

The infrastructure consists of two independent systems:

- A dedicated media ingestion server.
- A Proxmox virtualization host running Jellyfin within an LXC container.

Automated file synchronization connects the two systems, reducing manual intervention and centralizing media management.

## Automated Workflow

```mermaid
flowchart TD
    A[Media Ingestion Server] --> B[Media Processing]
    B --> C[Scheduled File Synchronization]
    C --> D[Proxmox Host Storage]
    D --> E[Jellyfin LXC Container]
    E --> F[Media Library]
    F --> G[Client Playback]
    F --> H[Alfred Core Notifications]
```

## Implemented Features

- Self-hosted Jellyfin media server.
- Dedicated media ingestion hardware.
- Automated file transfers between Linux systems.
- Scheduled synchronization using cron.
- Centralized media storage.
- Automated media import workflows.
- SMS notifications following successful media imports.
- Network-based media playback.

## Technical Challenges and Troubleshooting

Development and administration have involved:

- Linux filesystem configuration.
- Container storage accessibility.
- File synchronization failures.
- Automated import troubleshooting.
- Network connectivity between independent servers.
- Media playback quality issues.
- Streaming bitrate configuration.
- Application deployment and configuration.
- Scheduled task troubleshooting.

## Skills Demonstrated

- Linux Systems Administration
- Server Administration
- Virtualization
- Container Management
- Bash Scripting
- Process Automation
- File Synchronization
- Storage Management
- Network Troubleshooting
- Distributed Systems Integration
- Application Deployment
- Technical Documentation

## Development Roadmap

- Centralized storage expansion.
- Automated backup and recovery.
- Hardware-accelerated transcoding.
- Infrastructure health monitoring.
- Improved synchronization error handling.
- Storage capacity monitoring.
- Automated service availability checks.
- Disaster recovery testing.

## Related Projects

- [BATFORGE Homelab](https://github.com/TallTreeTyler/BATFORGE-Homelab)
- [Alfred Core](https://github.com/TallTreeTyler/Alfred-Core-Showcase)
- [BATFORGE Home Automation](https://github.com/TallTreeTyler/BATFORGE-Home-Automation)

## Security and Privacy

This repository provides public technical documentation for professional portfolio purposes.

Private network addresses, credentials, storage paths, personal media collections, and sensitive infrastructure configurations are intentionally excluded.

## Administrator

Tyler Clark

Technical Service Manager transitioning into Information Technology, Systems Administration, and Infrastructure Engineering.

Developed under BATFORGE, an independent technology lab focused on practical infrastructure, software development, and intelligent automation.

[View my GitHub portfolio](https://github.com/TallTreeTyler)

---

**BATFORGE | Build. Learn. Innovate.**
