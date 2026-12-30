# SIEM Architecture

## Overview

This document describes the architecture and log processing pipeline implemented in the SIEM homelab.

The environment uses Vector for log collection and processing, Grafana Loki for log storage, and Grafana for log visualization and monitoring.

## Architecture Components

**Log Sources**


Linux virtual machines generate system and authentication logs.

- **Alpine Linux:** Configured to forward Syslog messages to the SIEM server using rsyslog over TCP.
- **Kali Linux:** Used to generate and test log events sent to the SIEM server.

**Vector**

Vector runs on the Debian SIEM server and acts as the log collector and processor.

Responsibilities:

- Receive Syslog messages over TCP and UDP.
- Parse incoming Syslog events.
- Normalize selected log fields.
- Correct timestamps for the Alpine Linux source.
- Forward processed events to Grafana Loki.

Listening ports:

- TCP: `1514`
- UDP: `5514`

**Loki**

Loki stores the collected log events and makes them available for querying.

Vector forwards processed events to Loki through its HTTP API at:

`http://loki:3100`

**Grafana**

Grafana provides a web interface for querying and visualizing logs stored in Loki.

The Grafana interface is accessible at:

`http://192.168.30.5:3000`

## Log Processing Pipeline

The log processing workflow consists of the following stages:

1. Linux systems generate system or authentication events.
2. Rsyslog forwards log messages from Alpine Linux to the Debian SIEM server.
3. Vector receives incoming Syslog messages.
4. Vector processes and normalizes selected event fields.
5. Vector forwards processed events to Loki.
6. Loki stores the log events.
7. Grafana queries Loki and displays the collected logs.

## Timestamp Handling

The Alpine Linux environment sends Syslog messages using the RFC 3164 format.

Since this format does not include timezone information, timestamp interpretation requires additional handling.

A Vector Remap Language (VRL) transformation is used to correct the timestamp for the Alpine Linux source based on its source IP address.

This prevents the timestamp correction from affecting other log sources.

## Data Flow

| Source       | Transport              | Destination |
| ------------ | ---------------------- | ----------- |
| Alpine Linux | Syslog TCP             | Vector      |
| Kali Linux   | Manual Syslog TCP test | Vector      |
| Vector       | HTTP                   | Loki        |
| Grafana      | HTTP API queries       | Loki        |

## Current Implementation Status

- Vector Syslog TCP listener
- Vector Syslog UDP listener
- Alpine Linux log forwarding
- Loki integration
- Grafana integration
- Timestamp correction for Alpine Linux
- Manual Kali log ingestion test

## Future Improvements

- Integrate additional Linux log sources.
- Develop log analysis workflows.
- Identify suspicious authentication activities.
- Implement security monitoring and alerting.
- Improve log parsing and normalization.
