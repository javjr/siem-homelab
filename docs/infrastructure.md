# Infrastructure Documentation

## Overview

The SIEM homelab runs in a virtualized environment consisting of multiple Linux virtual machines connected through a MikroTik-managed network.

Each virtual machine has a specific role in the lab environment.

## Virtual Machine Inventory

| Virtual Machine | Operating System | IP Address | Role |
|---|---|---|---|
| SIEM Server | Debian 13 | `192.168.30.5/24` | Log collection, processing, and monitoring |
| Log Source | Alpine Linux | `192.168.20.2/24` | Generates system and authentication logs |
| Testing Host | Kali Linux | `192.168.10.253/24` | Testing and generating network/system activity |

## Network Environment

The lab uses a VLAN-based network managed by MikroTik.

| VLAN | Associated Host |
|---|---|
| VLAN 10 | Kali Linux |
| VLAN 20 | Alpine Linux |
| VLAN 30 | Debian SIEM Server |

The Debian SIEM server uses the following network configuration:

- Interface: `enp1s0`
- IP address: `192.168.30.5/24`
- Default gateway: `192.168.30.1`
- DNS: `8.8.8.8`, `1.1.1.1`

## SIEM Communication

The Debian SIEM server receives Syslog messages through Vector.

| Protocol | Port | Purpose |
|---|---:|---|
| TCP | 1514 | Syslog ingestion |
| UDP | 5514 | Syslog ingestion |
| TCP | 3100 | Loki API |
| TCP | 3000 | Grafana web interface |

## Infrastructure Components

- **MikroTik:** Manages VLANs and network communication.
- **Debian 13:** Hosts the SIEM services.
- **Alpine Linux:** Acts as a centralized log source for system and SSH authentication events.
- **Kali Linux:** Used for testing and generating activity in the lab.

## Notes

This infrastructure is developed incrementally. Network configurations and virtual machine roles may evolve as the homelab expands.