# Local SIEM Deployment & Custom Detection Engineering (Wazuh 5.0)

A containerized, on-demand **Security Information and Event Management (SIEM)** home lab built with **Wazuh 5.0** and **Docker Compose**. This project demonstrates end-to-end security telemetry collection, real-time **File Integrity Monitoring (FIM)**, alert triage, and custom **YAML detection rule engineering** mapped to **MITRE ATT&CK**.

---

## Project Objectives
* **Academic:** Understand centralized log ingestion, indexer memory-mapping requirements, PKI-secured agent-to-manager communication, and the detection lifecycle (normalization, rule matching, and scheduled detectors).
* **Professional:** Simulate a realistic **SOC Analyst / Detection Engineer** workflow—deploying a single-node SIEM, enrolling endpoints with least-privilege temporary tokens, tuning noisy default alerts, and isolating lab infrastructure so it runs strictly on demand.

---

## Architecture & Components
The lab runs on a **single-node Wazuh 5.0 stack** alongside a containerized Linux endpoint agent:
| Component | Container / Service | Role |
| :--- | :--- | :--- |
| **Wazuh Manager** | `wazuh.manager` | Receives agent telemetry (port `1514`), manages enrollment tokens (`1515`), and normalizes events.|
| **Wazuh Indexer** | `wazuh.indexer` | Stores and indexes normalized events and findings (`wazuh-events-v5-*`). |
| **Wazuh Dashboard** | `wazuh.dashboard` | Web UI (port `443`) for Threat Hunting, Ruleset Management, and reporting. |
| **Wazuh Agent** | `wazuh.agent` | Monitored endpoint container sending real-time FIM, Syscollector, and SCA telemetry. |

---
## Repository Structure
```text
4_local_SIEM_deploy/
├── rules/
│ └── fim-critical-files.yaml 	# Custom YAML detection rule (Draft -> Test -> Custom)
├── evidence/
│ └── report_wazuh.pdf 		# Exported Dashboard report validating High-severity alert
├── .gitignore 			# Excludes cloned wazuh-docker/, PKI keys, and .env credentials
└── README.md 			# Project documentation and lifecycle runbook
```
Note:The **wazuh-docker/** directory is intentionally excluded via **.gitignore** to avoid nested Git repositories and to prevent leaking generated Root CA keys or* **.env** credentials.
