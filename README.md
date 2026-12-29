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
Note:The **wazuh-docker/** directory is intentionally excluded via **.gitignore** to avoid nested Git repositories and to prevent leaking generated Root CA keys or **.env** credentials.

---

## Initial Setup & Deployment (One-Time)
### Prerequisites
* **Host OS:** Kali Linux (or any Linux distribution with Docker Engine & Docker Compose).
* **Resources:** 8 GB RAM recommended (6 GB minimum) and ~50 GB free disk space.
* **Kernel Tuning:** `vm.max_map_count` must be set to `262144` (Linux defaults to `65530`, which causes `wazuh.indexer` to crash-loop).

### 1. Clone Wazuh Docker v5.0.0 & Generate PKI/Credentials
```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v5.0.0
cd wazuh-docker/single-node/

# Generate self-signed certificates (replace <DOCKER_HOST_IP> with your host IP)
bash ../tools/utils/deployment/certificates-conf.sh --cert --copy --priv --agent-san <DOCKER_HOST_IP>

# Generate random credentials for indexer, manager, and dashboard
bash ../tools/utils/deployment/credentials-conf.sh
```

### 2. Start the Stack & Retrieve Admin Password
```bash
sudo sysctl -w vm.max_map_count=262144
sudo docker compose up -d
sudo docker compose ps #Wait until all 3 containers show HEALTHY

# Print Dashboard 'admin' Password
sudo grep '^WAZUH\_INDEXER\_ADMIN\_PASSWORD=' config/credentials/indexer.env | cut -d= -f2-
```
Access the Dashboard at `https://127.0.0.1` (accept the self-signed certificate warning).

### 3. Enroll the Containerized Agent (Least-Privilege Token)
```bash
# Generate a single-use, 1-hour enrollment token from single-node/
sudo docker compose exec wazuh.manager /var/wazuh-manager/bin/wazuh-manager-authd \ --create-enrollment-token --address <DOCKER_HOST_IP> --max-uses 1 --ttl 1h

# Paste the token into ../wazuh-agent/docker-compose.yml under WAZUH_ENROLLMENT_TOKEN
cd ../wazuh-agent/
sudo docker compose up -d

# Security Hygiene: remove the token from docker-compose.yml once enrolled
git checkout docker-compose.yml
sudo docker compose up -d
```

## On-Demand Lifecycle (Independent Lab Operation)
To keep the host system clean and prevent Docker/SIEM containers from consuming RAM and CPU in the background when working on other projects, Docker auto-start is disabled and the lab is operated strictly on demand.

### START THE LAB
```bash
# 1. Start Docker service and apply kernel memory-map requirement
sudo systemctl start docker
sudo sysctl -w vm.max_map_count=262144

# 2. Start central SIEM stack
cd wazuh-docker/single-node/
sudo docker compose up -d

# 3. Start monitored agent
cd ../wazuh-agent/
sudo docker compose up -d
```

### STOP & ISOLATE THE LAB (PRESERVING DATA & RULES)
```bash
# 1. Stop agent and central stack WITHOUT -v (preserves volumes, certs and custom rules)
cd wazuh-docker/wazuh-agent/
sudo docker compose down

cd ../single-node/
sudo docker compose down

# 2. Stop Docker daemon and ensure it remains disabled on boot
sudo systemctl stop docker docker.socket
sudo systemctl disable docker docker.service docker.socket

# 3. (Optional) Restore deafult kernel vm.max_map_count
sudo sysctl -w wm.max_map_count=65530
```

## Detection Engineering & Rule Tuning
By default, `wazuh-syscheckd` scans directories every 12 hours (`43200` seconds) and classifies file modifications as **Medium/Low** severity. To simulate real-time SOC detection and elevate alerts for critical paths:

### 1.Real-Time FIM on Agent (**/var/ossec/etc/ossec.conf**):
Added `<directories realtime="yes">/root/fim_test</directories>` inside `<syscheck>` and restarted the agent (`/var/ossec/bin/wazuh-control restart`)

### 2. Custom YAML Rule (`Draft` -> `Test` -> `Custom`):
Created a custom integration (**fim-critical-files**, category **System Activity**) and promoted a YAML rule matching `event.dataset: wazuh.fim`, `event.action: modified`, and `file.path: /root/fim_test/prueba.txt` with `level: high` and MITRE ATT&CK `T1565.001` (Stored Data Manipulation).

### 3. Scheduled Detector
Configured a Detector in `Custom` space targeting `wazuh-events-v5-system-activity` every `1 minute`.

### 4. Validation
Appending data to `/root/fim_test/prueba.txt` after real-time monitoring started triggered both the baseline `Medium` alert and the custom `High` severity finding (`Critical file modified - /root/fim_test/prueba.txt`), verified in `evidence/report_wazuh.pdf`.


## Red Team vs. Blue Team Perspective
### Red Team (Offensive Focus)
* **Evasion via Timing Windows:** Default periodic FIM scans (e.g., 12-hour intervals) create blind spots where short-lived payloads can be dropped, executed, and deleted between scans.
* **Alert Fatigue & Severity Blending:** Modifying critical files often generates `Low` or `Medium` baseline alerts that easily blend into routine operational noise in un-tuned SIEMs.

### Blue Team (Defensive / SOC Focus)
* **Real-Time Telemetry (`inotify`):** Enabling `realtime="yes"` on high-value directories eliminates the periodic scan blind spot.
* **Controlled Rule Promotion (`Draft` -> `Test` -> `Custom`):** Isolating custom YAML rules in read-only production spaces prevents syntax errors from breaking baseline detections.
* **Least-Privilege Enrollment & Secret Hygiene:** Restricting enrollment tokens (`--max-uses 1 --ttl 1h`), stripping tokens from Compose files after registration, and excluding PKI/credential files via `.gitignore` prevents unauthorized agent spoofing or credential exposure.
