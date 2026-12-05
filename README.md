# ISP Network Observability Platform

Production network observability and performance engineering for an Internet service provider, built on LibreNMS with custom extensions for EPON/GPON access networks and core traffic monitoring.

## Platform at a glance

| Metric | Observed value |
| --- | ---: |
| OLTs in production validation | 22 |
| Monitored ONUs (dashboard snapshot) | 2,449 |
| ONU state polling interval | 60 seconds |
| Peak core traffic (7-day dashboard snapshot) | 9.31 Gbit/s |

## Screenshots

### ONU Monitoring

Centralized EPON/GPON monitoring with online/offline state, optical signal levels, disconnection reasons and event history. Subscriber names, OLT identities and ONU hardware identifiers are redacted.

![ONU monitoring dashboard](docs/images/onu-monitoring.png)

### Core Traffic

Dedicated core traffic dashboard with download/upload throughput, hourly, daily and weekly graphs, and 95th-percentile statistics.

![Core traffic dashboard](docs/images/core-traffic.webp)

## Architecture

```mermaid
flowchart LR
    A[EPON / GPON OLTs] --> B[BDCOM collectors]
    B --> C[MariaDB]
    D[Core network devices] --> E[LibreNMS polling]
    E --> F[RRDCached / RRD]
    C --> G[LibreNMS web interface]
    F --> H[Segmented RRD backend]
    H --> G
    C --> I[OSS Control Center integration]
```

## Engineering highlights

- Dedicated fast ONU state collector with staggered SNMP polling and recovery after OLT outages.
- Transactional publication of ONU snapshots and events.
- Indexed event queries and bounded result sets for responsive diagnostics.
- Segmented RRD history: legacy five-minute archives and new one-minute data without fabricated historical samples.
- Controlled migration with validation, rollback and upstream compatibility checks.
- Custom LibreNMS theme and dedicated core traffic dashboards.

## Production validation

| Metric | Before | After |
| --- | ---: | ---: |
| Median authenticated BDCOM page response | 2,047 ms | 252 ms |
| p95 authenticated BDCOM page response | 2,529 ms | 512 ms |
| Fast ONU state coverage | Pilot: 2 OLTs | 22 OLTs / 2,444 ONUs |
| Full fast collection cycle | — | 54.7–54.9 s |

These are measured results from the modernization case study, not a universal performance guarantee. The screenshot reflects a later inventory snapshot.

## Technology stack

LibreNMS · PHP / Laravel · Python · MariaDB · SNMP · RRDtool · RRDCached · Linux / systemd · BDCOM EPON / GPON

## Repository scope

This is a documentation-only portfolio showcase. Production source code, deployment configuration, credentials and subscriber records are not distributed here. LibreNMS is an upstream open-source project; this case study describes custom extensions and operational engineering rather than authorship of LibreNMS itself.
