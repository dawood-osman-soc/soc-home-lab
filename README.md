# SOC Home Lab

A home lab for practising detection, alert triage, case management and threat intelligence. It runs on Ubuntu VMs connected through Tailscale, with a Windows endpoint being monitored.

## Architecture

```mermaid
flowchart LR
    CAL[Caldera<br/>attack simulation] -->|simulated attacks| WIN[Windows endpoint<br/>Wazuh agent]
    WIN -->|1514 / 1515| WAZ[Wazuh<br/>SIEM / XDR]
    WAZ -.->|alerts| HIVE[TheHive 5<br/>case management]
    HIVE <-.->|analysis| CTX[Cortex<br/>analyzers]
    HIVE <-.->|IOCs| MISP[MISP<br/>threat intel]
    CTX -->|stores data| ES[(Elasticsearch<br/>+ Kibana)]
```

Dashed lines are integrations to verify before marking them as working.

## Components

| Tool | Role | Default port |
|---|---|---|
| Wazuh | Endpoint monitoring and alerting | 443, 1514, 1515 |
| TheHive 5 | Incident case management | 9000 |
| Cortex | Observable analysis | 9001 |
| MISP | Threat intelligence sharing | 443 |
| Elasticsearch / Kibana | Storage, search and dashboards | 9200 / 5601 |
| Caldera | Adversary emulation | 8888 |

## Setup order

1. Create the Ubuntu VMs and join each one to the same Tailscale network.
2. Install Elasticsearch and Kibana.
3. Install Wazuh, then add the Windows agent using the Wazuh VM's Tailscale IP.
4. Install Cortex, create an organization, a user and an API key.
5. Install TheHive 5 and connect it to Cortex.
6. Install MISP and connect it to TheHive.
7. Install Caldera and run a test operation against the endpoint.

## Screenshots

### Wazuh dashboard
![Wazuh dashboard](images/wazuh.png)

### TheHive cases
![TheHive](images/thehive.png)

### Cortex analyzers
![Cortex](images/cortex.png)

### MISP events
![MISP](images/misp.png)

## Troubleshooting notes

| Problem | Fix |
|---|---|
| Agent error `(1208) Unable to connect to enrollment service` | Check the manager address in `ossec.conf`. It must be the Wazuh VM's IP, not the endpoint's own. |
| Wazuh version mismatch | Keep agents no newer than the manager. |
| Package repository failures | Check the repository URL and signing key. |
| Cortex analyzer permission errors | Check file ownership and permissions for the Cortex user. |
| TheHive data not persisting | Check the database and storage configuration. |

## Security note

No passwords, API keys, IP addresses or configuration secrets are stored in this repository.
