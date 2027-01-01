# SOC Home Lab

A personal Security Operations Center (SOC) home lab built for hands-on learning and practice. This is a lab environment only — it is not a production SOC, and nothing here represents client or employer work.

## Purpose

To practice, in an isolated virtual environment:

- Log collection, detection, and alert triage
- Case management and investigation workflows
- Threat-intelligence handling and enrichment
- Controlled adversary emulation against a lab endpoint
- Network labbing and secure remote access to the lab

## Lab VMs and tools

| Component | Role in the lab |
| --- | --- |
| Wazuh | SIEM / XDR — log collection, detection rules, and alerting |
| Elastic / Kibana | Log storage, search, and dashboards |
| TheHive | Case management for investigations |
| Cortex | Observable analysis and enrichment for TheHive |
| MISP | Threat-intelligence sharing and indicator management |
| Caldera | Controlled adversary emulation for detection testing |
| Tailscale VPN | Private remote access to lab machines |
| GNS3 | Network emulation for lab topologies |
| Windows 10 endpoint | Lab endpoint VM used as the monitored / target host |

## How the pieces fit together

1. The Windows 10 endpoint generates activity in the lab (including controlled tests run with Caldera).
2. Wazuh and Elastic/Kibana collect and surface logs and alerts from the lab.
3. Alerts worth investigating are tracked as cases in TheHive.
4. Cortex enriches observables from those cases, and MISP provides threat-intelligence context.
5. GNS3 provides the emulated network, and Tailscale provides private access to the lab.

## Scope and honesty notes

- Lab only: all activity is confined to my own virtual machines.
- Adversary emulation (Caldera) is run only against my own lab endpoint, for detection practice.
- This repository documents the lab setup and what I am learning; it does not claim production SOC experience.

## Status

Work in progress — documentation will be expanded as the lab evolves (setup notes, detection examples, and investigation write-ups from lab exercises).


## Screenshots

Redacted screenshots from the lab environment.

### MISP

![MISP](screenshots/Screenshot_2027-01-01_200002.jpg)

*MISP — threat-intelligence sharing and indicator management.*

### Cortex

![Cortex](screenshots/Screenshot_2027-01-01_205446.jpg)

*Cortex — observable analysis and enrichment for TheHive.*

### TheHive

![TheHive](screenshots/Screenshot_2027-01-01_211534.jpg)

*TheHive — case management for investigations.*

### Wazuh

![Wazuh](screenshots/Screenshot_2027-01-01_222331.jpg)

*Wazuh — SIEM / XDR log collection, detection rules, and alerting.*

### Wazuh SCA

![Wazuh SCA](screenshots/Screenshot_2027-01-01_225151.jpg)

*Wazuh SCA — Security Configuration Assessment in Wazuh.*

### Elastic

![Elastic](screenshots/Screenshot_2027-01-02_022743.jpg)

*Elastic — log storage, search, and dashboards (Elastic / Kibana).*
