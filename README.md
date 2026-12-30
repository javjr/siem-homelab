# SIEM Homelab

A personal cybersecurity homelab project focused on learning and implementing Security Information and Event Management (SIEM) through hands-on experimentation.

## Overview

This repository documents the process of building a SIEM environment, collecting logs from Linux systems, monitoring events, troubleshooting issues, and learning security log analysis.

The project is developed incrementally as part of a hands-on cybersecurity learning journey.

## Objectives

- Build and configure a functional SIEM environment.
- Collect and centralize logs from multiple Linux systems.
- Understand log pipelines and event processing.
- Monitor system activities and authentication events.
- Practice troubleshooting and security investigations.
- Develop practical skills for SOC Analyst and Security Engineering roles.

## Technologies

| Technology | Purpose |
|---|---|
| Debian Linux | SIEM host |
| Alpine Linux | Log source |
| Kali Linux | Testing environment |
| Vector | Log collection and processing |
| Grafana | Log visualization |
| Loki | Log storage |
| Docker | Container management |
| MikroTik | Network infrastructure |

## Project Architecture

`Linux Hosts → Vector → Loki → Grafana`

## Repository Structure

- `docs/` — Infrastructure and architecture documentation.
- `configs/` — Example service configurations.
- `troubleshooting/` — Troubleshooting notes and solutions.
- `log-analysis/` — Log analysis and investigation exercises.
- `screenshots/` — Project screenshots and visual evidence.

## Project Status

Currently developing the SIEM environment and testing centralized log collection from Linux hosts.

## Disclaimer

This project is developed for educational purposes in an isolated personal lab environment.