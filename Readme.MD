<div align="center">

# 🛡️ WAZUH THREAT HUNTER
### Enterprise SIEM + SOAR Platform

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.3+-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![Wazuh](https://img.shields.io/badge/Wazuh-4.7-00d4ff?style=for-the-badge)](https://wazuh.com)
[![n8n](https://img.shields.io/badge/n8n-SOAR_Automation-EA4B71?style=for-the-badge)](https://n8n.io)
[![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-CC0000?style=for-the-badge)](https://attack.mitre.org)
[![NIST](https://img.shields.io/badge/NIST-CSF_Compliant-003087?style=for-the-badge)](https://www.nist.gov/cyberframework)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

**Real-time threat detection · Automated SOAR response · One-click IP blocking · ML threat scoring**

> *Built by **Gattrey Pandey** — B.Tech CSE (Cybersecurity), VIT Bhopal *

[🚀 Quick Start](#-quick-start) · [📸 Screenshots](#-screenshots) · [🏗 Architecture](#-architecture) · [✨ Features](#-features) · [📊 Live Results](#-live-results)

</div>

---

## 📸 Screenshots

<table>
<tr>
<td width="50%">
<img src="screenshots/127.0.0.1_8080_.png" alt="SOC Dashboard" width="100%"/>
<p align="center"><b>🖥️ Live SOC Dashboard</b><br/>Real-time alerts, SOAR graph, ML detection, NIST bars</p>
</td>
<td width="50%">
<img src="screenshots/Screenshot 2026-04-30 000400.png" alt="Alert Feed + SOAR Log" width="100%"/>
<p align="center"><b>📡 Live Alert Feed + SOAR Activity Log</b><br/>MITRE ATT&CK tagged, SOAR timing chips</p>
</td>
</tr>
<tr>
<td width="50%">
<img src="screenshots/WhatsApp Image 2026-04-30 at 12.12.33 AM.jpeg" alt="SOAR Email - Block Unblock Buttons" width="100%"/>
<p align="center"><b>📧 SOAR Email — Block/Unblock Buttons</b><br/>One-click IP action from email, PDF attached</p>
</td>
<td width="50%">
<img src="screenshots/WhatsApp Image 2026-04-30 at 12.12.31 AM.jpeg" alt="SOAR Email - Alert Details" width="100%"/>
<p align="center"><b>📬 SOAR Email — Alert Details</b><br/>Source IP, Agent, Rule Level, Timestamp</p>
</td>
</tr>
<tr>
<td width="50%">
<img src="screenshots/localhost_5678_workflow_ck0HewVzmeEUCR7r.png" alt="n8n Workflow" width="100%"/>
<p align="center"><b>⚡ n8n SOAR Workflow</b><br/>Webhook → Respond OK + Send SOAR Email</p>
</td>
<td width="50%">
<img src="screenshots/mail.google.com_mail_u_0_.png" alt="Gmail Inbox" width="100%"/>
<p align="center"><b>📥 Gmail Inbox — Auto Alerts</b><br/>Level 15 Brute Force Attack alerts, 697 emails</p>
</td>
</tr>
<tr>
<td width="50%">
<img src="screenshots/localhost_app_wazuh.png" alt="Wazuh Security Events" width="100%"/>
<p align="center"><b>🔍 Wazuh Security Events</b><br/>3,550+ alerts, MITRE mapped, Top ATT&CK chart</p>
</td>
<td width="50%">
<img src="screenshots/localhost_app_wazuh (1).png" alt="Wazuh Events Table" width="100%"/>
<p align="center"><b>📋 Wazuh Events Table</b><br/>T1565, T1112 — Defense Evasion, Impact tactics</p>
</td>
</tr>
<tr>
<td width="50%">
<img src="screenshots/localhost_app_wazuh (2).png" alt="Wazuh FIM Dashboard" width="100%"/>
<p align="center"><b>🗂️ File Integrity Monitoring</b><br/>Registry add/modify/delete — Administrators, SYSTEM</p>
</td>
<td width="50%">
<img src="screenshots/Screenshot 2026-04-30 000648.png" alt="Wazuh Overview" width="100%"/>
<p align="center"><b>🌐 Wazuh Overview</b><br/>1 active agent, Security events, FIM, MITRE, NIST 800-53</p>
</td>
</tr>
</table>

---

## 🎯 What This Project Does

A **production-grade Security Operations Center (SOC) platform** built entirely from scratch — demonstrating a complete end-to-end cybersecurity monitoring and response pipeline:

```
Threat Occurs → Wazuh Detects → Flask Processes → n8n Triggers
     → Email Alert + PDF Sent → Analyst Clicks Block → IP Blocked in <400ms
```

### The Problem It Solves
Traditional SOC tools are expensive (Splunk = $150k+/year). This project demonstrates how to build a **fully functional, enterprise-level SOC** using 100% open-source tools — the same approach used by real SOC teams at scale.

---

## ✨ Features

### 🔴 SIEM — Real-Time Threat Detection
| Feature | Details |
|---------|---------|
| Alert Ingestion | Wazuh REST API, polled every 60 seconds |
| Alert Volume | **3,550+ real alerts** from Windows 11 endpoint |
| Severity Classification | CRITICAL / HIGH / MEDIUM / LOW |
| MITRE ATT&CK Mapping | Full technique + tactic tagging (T1112, T1565, T1070...) |
| NIST CSF Mapping | Identify → Protect → Detect → Respond → Recover |
| FIM Monitoring | Registry changes, file add/modify/delete |
| Auth Tracking | Windows logon success/failure (Event ID 4624/4625) |

### ⚡ SOAR — Automated Incident Response
| Feature | Details |
|---------|---------|
| Auto-Trigger | Python → n8n webhook when alert level ≥ 12 |
| Email Alert | Rich HTML email — Source IP, Agent, Level, NIST Phase, Timestamp |
| PDF in Email | Full threat report auto-attached to every alert email |
| IP Block | One-click Windows Firewall rule via `netsh advfirewall` |
| IP Unblock | One-click firewall rule removal from email button |
| Confirmation | Styled same-page response — no new tab opens |
| Response Timing | Email ms · Block ms · Detection ms — all tracked live |

### 📊 Dashboard — Cyberpunk SOC UI
| Widget | Details |
|--------|---------|
| Live Alert Feed | MITRE-tagged rows, severity badges, source IP, timestamps |
| SOAR Activity Log | Every block/email action logged with timing chips |
| SOAR Timeline Graph | Chart.js line chart — Email / Block / Detect ms over time |
| NIST Compliance Bars | 5-phase animated posture bars (Identify/Protect/Detect/Respond/Recover) |
| Severity Donut | Real-time CRITICAL/HIGH/MEDIUM/LOW distribution |
| ML Threat Panel | IP anomaly scoring 0–100, HIGH/MEDIUM risk flags |
| Endpoint Security Tab | Agent status, OS, FIM events, last seen timestamp |
| Server Security Tab | CIS benchmark score, CVE count, SCA policy name |
| PDF Report Download | Executive summary, NIST coverage, MITRE table, HIPAA note |

### 🤖 ML — IP Anomaly Detection
- Tracks IP frequency across all alert batches in real time
- **Risk Score 0–100**: alert frequency + rule level + internal pivot detection
- `🤖 ML` badge appears on flagged IPs in the live alert feed
- HIGH (≥70) and MEDIUM risk classification with human-readable reason strings

### 📄 PDF Report Generation
Auto-generated compliance report includes:
- Executive summary (total alerts, critical count, MITRE techniques, NIST phases)
- NIST CSF phase coverage with percentage scores
- MITRE ATT&CK technique table (top 20 alerts with tactic, severity, agent)
- HIPAA Security Rule §164.312 compliance statement
- Timestamped — downloadable directly from dashboard header

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    WAZUH THREAT HUNTER PLATFORM                     │
├──────────────────┬──────────────────────┬───────────────────────────┤
│   SIEM LAYER     │    BACKEND LAYER     │     FRONTEND LAYER        │
│                  │                      │                           │
│  ┌────────────┐  │  ┌────────────────┐  │  ┌─────────────────────┐  │
│  │   Wazuh    │  │  │   Flask App    │  │  │   dashboard.html    │  │
│  │  Manager   │──┼─▶│   (port 8080)  │──┼─▶│                     │  │
│  │  Indexer   │  │  │                │  │  │ • Stat Cards        │  │
│  │  Dashboard │  │  │ wazuh_threat_  │  │  │ • SOAR Graph        │  │
│  │  (Docker)  │  │  │ hunter.py      │  │  │ • Alert Feed        │  │
│  └────────────┘  │  │                │  │  │ • NIST Bars         │  │
│                  │  │ • Poll alerts  │  │  │ • Severity Donut    │  │
│  ┌────────────┐  │  │ • MITRE map   │  │  │ • ML Panel          │  │
│  │   Wazuh    │  │  │ • NIST score  │  │  │ • Endpoint Table    │  │
│  │   Agent    │  │  │ • IP block    │  │  │ • Server Table      │  │
│  │(DESKTOP-   │  │  │ • PDF gen     │  │  │ • PDF Download      │  │
│  │ 83EVHIG)   │  │  └────────────────┘  │  └─────────────────────┘  │
│  └────────────┘  │                      │                           │
├──────────────────┴──────────────────────┴───────────────────────────┤
│                        SOAR LAYER  (n8n port 5678)                  │
│                                                                     │
│  Python (level≥12) ──▶ POST /webhook/wazuh-alerts                  │
│                              │                                      │
│                    ┌─────────┴──────────┐                           │
│                    ▼                    ▼                           │
│             Respond OK          Send SOAR Email                     │
│                                 • Source IP · Agent · Level         │
│                                 • NIST Phase · Timestamp            │
│                                 • PDF Report attached               │
│                                 • 🔒 Block IP  → /soar/block-ip    │
│                                 • ✅ Unblock IP → /soar/unblock-ip  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
wazuh-threat-hunter/
│
├── 📄 app.py                      # Flask backend — all routes + SOAR actions
│   ├── GET/POST /soar/block-ip    # Block IP via netsh + styled confirmation page
│   ├── GET/POST /soar/unblock-ip  # Unblock IP via netsh + styled confirmation page
│   ├── GET      /api/state        # Full dashboard state (alerts/metrics/nist/timing)
│   ├── GET      /api/alerts       # Raw alert list (last 50)
│   ├── GET      /api/metrics      # NIST scores + MITRE count + live status
│   ├── GET      /api/refresh      # Manual alert refresh trigger
│   └── GET      /api/report/pdf   # Generate + stream PDF report download
│
├── 📄 wazuh_threat_hunter.py      # Core engine
│   ├── WazuhAPI                   # JWT auth + alert fetching from REST API
│   ├── process_alerts()           # MITRE + NIST + severity classification
│   ├── get_dashboard_state()      # Aggregates full state for frontend polling
│   └── get_nist_score()           # Calculates NIST CSF coverage percentages
│
├── 📄 mitre_mapper.py             # MITRE ATT&CK rule ID → technique/tactic mapping
│
├── 📁 templates/
│   └── dashboard.html             # Full SOC frontend (Chart.js + vanilla JS)
│       ├── SOAR Timeline Graph    # Line chart: Email / Block / Detect ms over time
│       ├── Severity Donut         # Real-time alert severity distribution
│       ├── ML IP Detection        # Frequency-based anomaly scoring panel
│       ├── SOAR Activity Log      # Live log with timing chips per action
│       ├── Live Alert Feed        # MITRE-tagged alert rows with source IP
│       ├── Endpoint Security Tab  # Agent FIM events, OS, status, last seen
│       └── Server Security Tab    # CIS score, SCA policy, CVE count
│
├── 📁 screenshots/                # All project screenshots
│   ├── 127.0.0.1_8080_.png                              # Main SOC dashboard
│   ├── Screenshot 2026-04-30 000400.png                 # Alert feed + SOAR log
│   ├── Screenshot 2026-04-30 000648.png                 # Wazuh overview
│   ├── localhost_5678_workflow_ck0HewVzmeEUCR7r.png     # n8n workflow
│   ├── localhost_app_wazuh.png                          # Wazuh security events
│   ├── localhost_app_wazuh (1).png                      # Events table MITRE
│   ├── localhost_app_wazuh (2).png                      # FIM dashboard
│   ├── mail.google.com_mail_u_0_.png                    # Gmail inbox
│   ├── WhatsApp Image 2026-04-30 at 12.12.31 AM.jpeg   # Email alert details
│   └── WhatsApp Image 2026-04-30 at 12.12.33 AM.jpeg   # Email block/unblock
│
├── 📁 wazuh-docker-4.7.0/         # Wazuh Docker stack (manager+indexer+dashboard)
├── 📄 docker-compose.yml          # Main Docker Compose file
├── 📄 wazuh_manager.conf          # Wazuh manager ruleset configuration
├── 📄 Dockerfile                  # Custom Docker image
├── 📄 requirements.txt            # Python dependencies
├── 📄 .env                        # Local secrets — NOT committed to GitHub
├── 📄 .env.example                # Template — copy this to .env
├── 📄 .gitignore                  # Excludes .env, __pycache__, certs, logs
└── 📄 LICENSE                     # MIT License
```

---

## 🚀 Quick Start

### Prerequisites
- Docker Desktop (Windows/Linux/Mac)
- Python 3.10+
- n8n — run via `npx n8n` or Docker
- Windows OS for IP blocking via netsh (or adapt to `iptables` on Linux)

### 1 — Clone the repo
```bash
git clone https://github.com/Gattrey0803/wazuh-threat-hunter.git
cd wazuh-threat-hunter
```

### 2 — Start Wazuh via Docker
```bash
cd wazuh-docker-4.7.0
docker-compose up -d
# Wait ~2 minutes for Wazuh to fully initialize
# Wazuh Dashboard → https://localhost   (user: admin / pass: SecretPassword)
```

### 3 — Python setup
```bash
pip install -r requirements.txt
cp .env.example .env
# Open .env and fill in your Wazuh credentials
```

### 4 — Run the dashboard
```bash
python app.py
# SOC Dashboard → http://localhost:8080
```

### 5 — Start n8n SOAR
```bash
npx n8n
# n8n → http://localhost:5678
# Import n8n workflow, configure SMTP credentials in email node
```

### 6 — Test the full SOAR pipeline
```bash
curl -X POST http://localhost:5678/webhook/wazuh-alerts \
  -H "Content-Type: application/json" \
  -d '{
    "data":  { "srcip": "45.33.32.156", "timestamp": "2026-04-30 12:00:00" },
    "rule":  { "level": 15, "description": "Brute Force Attack" },
    "agent": { "name": "DESKTOP-83EVHIG" },
    "nist":  { "phase": "Respond", "recommended_action": "Block IP immediately" }
  }'
# → You should receive an email within seconds with Block/Unblock buttons
```

---

## ⚙️ Environment Variables

```env
# Copy this file to .env and fill in your values

# Wazuh REST API
WAZUH_HOST=https://localhost:55000
WAZUH_USER=admin
WAZUH_PASS=SecretPassword

# n8n SOAR Webhook
N8N_WEBHOOK_URL=http://localhost:5678/webhook/wazuh-alerts

# Flask Server
POLL_INTERVAL=60
FLASK_HOST=0.0.0.0
FLASK_PORT=8080
```

---

## 📊 Live Results (My Setup)

| Metric | Value |
|--------|-------|
| **Total Alerts Processed** | 3,550+ |
| **MITRE Techniques** | T1112, T1565, T1070, T1078, T1059 |
| **Email Response Time** | 80 – 260 ms |
| **IP Block Response Time** | 101 – 381 ms |
| **Alert Detection Cycle** | 222 ms |
| **Wazuh Agent** | DESKTOP-83EVHIG (Windows 11 Home) |
| **FIM Events** | 800+ registry add/modify/delete |
| **Auth Events** | 159 success · 2 failure |
| **Alert Emails Sent** | 697+ auto-generated emails |
| **NIST CSF Coverage** | Protect phase — 100% |

---

## 🔐 Security Use Cases Demonstrated

| Use Case | MITRE Technique | Evidence |
|----------|----------------|---------|
| **Brute Force Detection** | T1110 | Level 15 alert → auto email + IP block |
| **Registry FIM** | T1112 | Defense Evasion — Registry Value Checksum Changed |
| **Stored Data Manipulation** | T1565 | Impact tactic detected via Wazuh rules |
| **Windows Service Abuse** | T1543 | New service creation, startup type changes |
| **Credential Access** | T1078 | Valid account logon tracking |
| **SCA Benchmark** | — | CIS Ubuntu 20.04 policy assessment |
| **Full SOAR Playbook** | — | Detect → Alert → Contain → Recover automated |

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| SIEM | Wazuh 4.7 (Docker) | Alert collection, FIM, SCA, vulnerability detection |
| Backend | Python 3.10 + Flask | REST API, alert processing, SOAR orchestration |
| SOAR | n8n (self-hosted, port 5678) | Workflow automation, email delivery |
| Frontend | HTML5 + Vanilla JS + Chart.js | Real-time cyberpunk SOC dashboard |
| Compliance | MITRE ATT&CK + NIST CSF | Threat mapping + framework coverage |
| IP Blocking | Windows netsh advfirewall | Inbound traffic block/unblock from email |
| PDF | ReportLab | Executive compliance report generation |

---

## 🗺 Roadmap

- [ ] 🌐 AWS EC2 public deployment with HTTPS
- [ ] 🧠 Real ML model — Isolation Forest for anomaly detection
- [ ] 🔔 Slack + Telegram SOAR notifications
- [ ] 🌍 Threat intel — AbuseIPDB + VirusTotal API
- [ ] 🖥 Multi-agent — Linux + Windows endpoints
- [ ] 📦 Elasticsearch persistent alert storage
- [ ] 🔐 Active Directory integration

---

## 🧠 What I Learned

- Setting up and operating a **real SIEM** (Wazuh) in Docker from scratch
- The complete **SOC analyst workflow** — triage → investigate → contain → recover
- **MITRE ATT&CK framework** — mapping real Windows events to techniques and tactics
- **NIST Cybersecurity Framework** — implementing the full 5-phase posture model
- **SOAR automation** — building end-to-end incident response pipelines with n8n
- **Flask backend** — REST APIs, background threading, PDF generation
- **Windows security** — firewall management, event log analysis, registry monitoring
- **Frontend** — real-time dashboards with Chart.js, live polling, cyberpunk UI design

---

## 👨‍💻 Author

<div align="center">

**Gattrey Pandey**
B.Tech Computer Science Engineering (Cybersecurity)
VIT Bhopal University · 2023–2027 · 

[![GitHub](https://img.shields.io/badge/GitHub-Gattrey0803-181717?style=for-the-badge&logo=github)](https://github.com/Gattrey0803)
[![Email](https://img.shields.io/badge/Email-VIT_Bhopal-D14836?style=for-the-badge&logo=gmail)](mailto:gattrey.23bcy10252@vitbhopal.ac.in)

</div>

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**⭐ If this project impressed you, please star the repo!**

*"Security is not a product, but a process." — Bruce Schneier*

</div>