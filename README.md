# Awesome-Automated-Alerting-Monitoring

# Top Automated Alerting & Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Real-Time Anomaly Detection, Incident Routing, On-Call Management & Automated Remediation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Automated Alerting & Monitoring**. These tools continuously evaluate telemetry metrics, logs, traces, and data pipelines to detect anomalies, suppress alert fatigue, route on-call escalations, and trigger automated incident remediation workflows.

**Examples** include Elastic Watcher, PagerDuty, Opsgenie, Datadog Monitors, Monte Carlo, Better Stack, Incident.io, New Relic Alerts, Grafana Alerting, and VictorOps (Splunk On-Call) (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, alert deduplication, on-call scheduling, synthetic checks, and ChatOps incident response — ideal for SREs, DevOps engineers, and platform teams building resilient, vendor-neutral alerting pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## Sector Overview & Market Dynamics

The global automated alerting, incident management, and observability market is estimated at **$25B–$35B+ annually** and continues to grow rapidly alongside cloud-native and AI-driven infrastructure. The sector is **moderately fragmented**, featuring dominant full-stack observability incumbents (Datadog, Splunk, Atlassian, New Relic) alongside specialized high-growth challengers (PagerDuty, Incident.io, Better Stack, Monte Carlo) competing on AIOps noise reduction and developer-first workflows.

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Opsgenie (Atlassian)](https://atlassian.com)** | Modern incident management and alerting platform providing multi-channel notifications, flexible on-call schedules, and deep Jira Service Management integration. | `$9/user/mo` (Essentials) | Up to 5 users, basic alerting & on-call schedules | `$4.4B+ ARR (Atlassian)` |
| **[VictorOps (Splunk On-Call)](https://splunk.com)** | Real-time incident management and on-call alerting platform built for DevOps teams with automated runbook attachments and collaborative war rooms. | `$5/user/mo` (Starter) | 14-day free trial, full on-call & alerting features | `$4.2B+ ARR (Splunk / Cisco)` |
| **[Datadog Monitors](https://datadoghq.com)** | Unified infrastructure and APM alerting engine featuring threshold checks, composite monitors, anomaly detection, and automated webhook notifications. | `$15/host/mo` (Pro) | Up to 5 hosts, 1-day metric retention | `$2.6B+ ARR` |
| **[Elastic Watcher](https://elastic.co)** | Enterprise alerting and notification feature within the Elastic Stack that triggers actions based on scheduled queries and anomaly detection in Elasticsearch data. | `$95/mo` (Elastic Cloud) | 14-day free trial on Elastic Cloud, full stack | `$1.3B+ ARR` |
| **[New Relic Alerts](https://newrelic.com)** | Full-stack observability alerting solution providing dynamic baseline alerts, alert correlation, and automated issue routing across cloud applications. | `$49/user/mo` (Core) | 100 GB/mo data ingest, 1 full platform user | `$1.0B+ ARR` |
| **[Grafana Alerting (Grafana Cloud)](https://grafana.com)** | Managed multi-dimensional alerting service unifying Prometheus, Loki, and cloud metrics into centralized notification policies and contact points. | `$19/mo` (Pro base) | 10k metrics series, 50 GB logs/traces, 3 users | `$6.0B valuation` |
| **[Monte Carlo](https://montecarlodata.com)** | End-to-end data observability platform that automatically monitors data pipelines, detects schema or freshness anomalies, and alerts data engineering teams. | `~$4,167/mo` (`$50k/yr` est. entry) | Guided PoC / custom demo via sales | `$1.6B valuation` |
| **[PagerDuty](https://pagerduty.com)** | Industry-standard digital operations and incident response platform offering automated alert grouping, on-call scheduling, escalation policies, and AIOps noise reduction. | `$21/user/mo` (Professional) | Up to 5 users, 1 schedule, 100 SMS/voice per mo | `$450M+ ARR` |
| **[Incident.io](https://incident.io)** | Slack- and Teams-native incident response and on-call management platform automating status updates, post-mortems, and alert escalation workflows. | `$15/user/mo` (Team) | Up to 5 responders, 1 schedule, 1 workflow, 1 status page | `$185M+ valuation` |
| **[Better Stack](https://betterstack.com)** | All-in-one uptime monitoring, incident management, and log management platform with built-in on-call scheduling, status pages, and Slack/Teams workflows. | `$29/responder/mo` | 10 monitors, 1 status page, 3 GB logs (3-day retention) | `$30M+ est. ARR` |

## Open-Source GitHub Projects

- **[Prometheus Alertmanager](https://github.com)**  
  Industry-standard open-source alert handling engine that deduplicates, groups, silences, and routes alerts from Prometheus and compatible telemetry collectors.

- **[Grafana Alerting (OSS)](https://github.com)**  
  Unified open-source alerting system built into Grafana supporting multi-source alert rules, state history, silences, and dozens of notification integrations.

- **[Grafana OnCall](https://github.com)**  
  Developer-friendly open-source incident response and on-call management tool with Slack/Telegram/Phone escalations and Terraform configuration support.

- **[Keep](https://github.com)**  
  Open-source AIOps and alert management platform that aggregates, deduplicates, correlates, and enriches alerts from multiple monitoring tools into a single pane of glass.

- **[Zabbix](https://github.com)**  
  Enterprise-grade open-source distributed monitoring solution featuring sophisticated trigger expressions, anomaly detection, auto-remediation scripts, and multi-channel alerting.

- **[Uptime Kuma](https://github.com)**  
  Self-hosted open-source monitoring tool with a sleek web UI supporting HTTP(s), TCP, Ping, DNS, and Docker container checks with 90+ notification services.

- **[Alerta](https://github.com)**  
  Scalable open-source monitoring system designed to consolidate and deduplicate alerts from disparate tools (Nagios, Zabbix, Prometheus, CloudWatch) into one console.

- **[ElastAlert 2](https://github.com)**  
  Open-source framework for alerting on anomalies, spikes, frequency changes, or custom patterns in data stored within Elasticsearch and OpenSearch.

- **[OpenSearch Alerting](https://github.com)**  
  Native open-source alerting plugin for OpenSearch that runs scheduled monitors against index data and dispatches notifications to webhooks, Slack, or custom channels.

- **[Netdata](https://github.com)**  
  High-resolution, zero-configuration open-source infrastructure monitoring agent shipping with hundreds of pre-configured, out-of-the-box health alarms.

- **[GoAlert](https://github.com)**  
  Open-source on-call scheduling, automated escalation, and notification system built in Go supporting SMS, voice calls, Slack, and webhook integrations.

- **[ Cabot](https://github.com)**  
  Self-hosted open-source infrastructure monitoring and alerting service providing PagerDuty-like phone, SMS, and chat escalations backed by Graphite or Prometheus checks.

- **[Sensu Go](https://github.com)**  
  Open-source observability pipeline and monitoring event engine enabling automated check execution, alert filtering, and self-healing remediation handlers.

- **[Checkmk (Raw Edition)](https://github.com)**  
  Comprehensive open-source IT infrastructure and application monitoring platform with automated service discovery, threshold alerting, and rule-based notifications.

- **[Icinga 2](https://github.com)**  
  Resilient open-source monitoring and alerting system capable of high-scale distributed checks, dependency-based alert suppression, and flexible escalation rules.

- **[Gatus](https://github.com)**  
  Developer-oriented open-source automated service health dashboard and alerting tool evaluating HTTP, ICMP, TCP, and DNS endpoints with custom conditions.

- **[Robusta](https://github.com)**  
  Open-source Kubernetes troubleshooting and alert automation platform that enriches Prometheus alerts with pod logs, metrics, and automated remediation playbooks.

- **[Elementary](https://github.com)**  
  Open-source data observability and automated alerting framework for dbt and modern data warehouses, detecting schema changes, volume anomalies, and test failures.

### Additional Strong Open-Source Options

- **[Nagios Core](https://github.com)** for classic plugin-based host, service, and network threshold alerting.
- **[Bosun](https://github.com)** for expression-based time-series alerting and alert testing against historical data.
- **[OneUptime](https://github.com)** for open-source uptime monitoring, status pages, on-call rotation, and incident management.
- **[SigNoz](https://github.com)** for OpenTelemetry-native metrics, traces, and logs alerting in a unified open-source APM stack.
- Many community **Prometheus Exporter + Alertmanager rule packs** (such as `awesome-prometheus-alerts`) and **ChatOps incident bots** for automated triage.

**Frameworks for building custom systems**: Combine **Prometheus + Alertmanager** or **OpenTelemetry + SigNoz** with **Keep** (alert correlation), **Grafana OnCall** (escalations), and **Robusta** or **StackStorm** for automated self-healing remediation.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Automated alerting and self-healing remediation scripts can trigger unintended production changes if misconfigured; always test escalation policies and runbooks in staging environments.
- Self-hosted open-source alerting systems require high-availability deployment (redundant alert receivers and dead-man's-switch monitoring) so alerts are never silently dropped during outages.

---

**Made for SREs, DevOps engineers, platform teams, and open-source developers.**  
Let's make automated alerting and incident response more open, reliable, and noise-free.

