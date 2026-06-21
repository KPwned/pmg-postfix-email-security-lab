# 📧 Email Security Gateway Implementation

**A Blue Team / SOC home-lab project simulating enterprise-grade email threat defense using open-source technologies.**

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Domain](https://img.shields.io/badge/domain-Blue%20Team%20%7C%20SOC-1B4F8A)
![Stack](https://img.shields.io/badge/stack-PMG%20%7C%20Postfix%20%7C%20ClamAV%20%7C%20SpamAssassin-informational)
![Planned](https://img.shields.io/badge/SIEM-Splunk%20(planned)-orange)

---

## 📌 Overview

Email remains one of the most exploited attack vectors in enterprise environments — used to deliver phishing, malware, spam, and Business Email Compromise (BEC) attacks. This project documents the **end-to-end design, deployment, and validation** of a self-hosted Email Security Gateway, built entirely with open-source tools, to mirror the architecture and operational logic of enterprise Secure Email Gateways (SEGs) such as Proofpoint, Mimecast, and Cisco Secure Email.

**Proxmox Mail Gateway (PMG)** was deployed as the perimeter defense layer in front of a **Postfix** mail server, performing spam filtering, malware scanning, sender validation, and quarantine management before any message reaches the end-user mailbox. Five structured attack simulations — spam injection, malicious attachment delivery (EICAR), malformed sender testing, and email spoofing (BEC) — were executed with **SWAKS** and independently verified against PMG's tracking center and logs.

> 📄 Full written report (with extended technical writeups) is available in [`docs/Email_Security_Gateway_Project_Report.pdf`](docs/Email_Security_Gateway_Project_Report.pdf).

---

## 🧭 Table of Contents

- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Lab Environment](#-lab-environment)
- [Setup Summary](#-setup-summary)
- [Security Testing & Results](#-security-testing--results)
- [Security Controls Implemented](#-security-controls-implemented)
- [Screenshots](#-screenshots)
- [Logging & Monitoring](#-logging--monitoring)
- [Splunk Integration (Planned)](#-splunk-integration-planned)
- [Skills Demonstrated](#-skills-demonstrated)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 🏗 Architecture

```
Kali Linux (Attacker / Test System)
        |
        v
Proxmox Mail Gateway   ← Spam filtering | AV scanning | Sender validation | Quarantine
        |
        v
Postfix Mail Server    ← Internal mail transfer agent (MTA)
        |
        v
Local Mailbox User (socuser@lab.local)
```

PMG sits in front of (not alongside) the internal mail server — the same MX-facing relay pattern used in production SEG deployments — so that no unfiltered traffic can reach the protected mailbox, even in the event of a misconfigured or compromised internal mail system.

| Component | Role |
|---|---|
| **Proxmox Mail Gateway (PMG)** | Core secure email gateway — relay control, spam scoring, AV scanning, quarantine, policy enforcement |
| **Postfix** | Internal Mail Transfer Agent (MTA) for final delivery |
| **SpamAssassin** | Spam filtering via RBL, Razor2, and Bayesian analysis |
| **ClamAV** | Signature-based malware detection on attachments |
| **Mail Quarantine** | Isolated holding area for flagged messages |
| **Splunk SIEM** *(planned)* | Centralized log correlation and alerting |

---

## 🛠 Tech Stack

`Proxmox Mail Gateway` · `Postfix` · `ClamAV` · `SpamAssassin` · `SWAKS` · `Splunk (planned)` · `Oracle VirtualBox` · `Kali Linux`

---

## 🧪 Lab Environment

| Component | IP Address | Purpose |
|---|---|---|
| Kali Linux | `10.0.2.4` | Attack simulation / SMTP test client |
| Proxmox Mail Gateway | `10.0.2.15` | Email security gateway |
| Postfix Server | `10.0.2.10` | Internal mail server |
| Windows 10 | `10.0.2.5` | Administration workstation |
| Splunk Enterprise | *Planned* | Centralized log monitoring |

**Virtualization:** Oracle VirtualBox &nbsp;|&nbsp; **Network:** Isolated NAT &nbsp;|&nbsp; **Domain:** `lab.local` &nbsp;|&nbsp; **Hostname:** `mail.lab.local`

> All attack simulations (spoofed senders, EICAR malware tests) were fully contained within an isolated NAT network — zero risk to external mail infrastructure.

---

## ⚙️ Setup Summary

**1. Proxmox Mail Gateway** — installed via ISO in VirtualBox, hostname `security.lab.local`, managed via `https://10.0.2.15:8006`.

![PMG Dashboard](screenshots/01-pmg-dashboard.png)

**2. Postfix Mail Server**
```bash
sudo apt update
sudo apt install postfix mailutils -y
sudo adduser socuser
systemctl status postfix
ss -tulpn | grep :25
```

![Postfix Service Running](screenshots/02-postfix-service.png)

**3. PMG Configuration**
- **Relay Domain:** `lab.local` → *Configuration → Mail Proxy → Relay Domains*

  ![Relay Domain Configuration](screenshots/03-relay-domain-config.png)

- **Transport:** `lab.local` → `10.0.2.10:25` → *Configuration → Mail Proxy → Transports*

  ![Transport Configuration](screenshots/04-transport-config.png)

- **Spam Detector:** RBL + Razor2 + Bayesian filtering (SpamAssassin engine)

  ![Spam Detector Configuration](screenshots/05-spam-detector-config.png)

- **Virus Detector:** ClamAV with automatic signature updates and full attachment scanning

  ![ClamAV Status](screenshots/06-clamav-status.png)

📁 Full config details and rationale: [`configs/`](configs/)

---

## 🧪 Security Testing & Results

Five attack simulations were executed using **SWAKS** (Swiss Army Knife for SMTP) to validate every configured control under live conditions — not just confirm it was switched on.

| # | Test | Validates | Result |
|---|---|---|---|
| 1 | Email Delivery Verification | Baseline mail flow gateway → mailbox | ✅ PASS |
| 2 | Sender Validation | RFC-compliant, fully-qualified sender enforcement | ✅ PASS |
| 3 | Spam Email Simulation | SpamAssassin detection (RBL/Razor2/Bayesian) | ✅ PASS |
| 4 | Malware Attachment Detection (EICAR) | ClamAV signature detection + auto-quarantine | ✅ PASS |
| 5 | Email Spoofing Simulation (BEC) | Sender impersonation visibility / tracking | ✅ PASS |

📁 Exact commands for every test: [`tests/swaks-test-commands.md`](tests/swaks-test-commands.md)

**Test evidence:**

![Tracking Center - Delivered Email](screenshots/07-tracking-center-delivered.png)
*Test 1 — Email Delivery Verification*

![Sender Validation Error](screenshots/08-sender-validation-error.png)
*Test 2 — Sender Validation*



<details>
<summary><strong>Example: Malware Attachment Detection (EICAR)</strong></summary>

```bash
# Create the industry-standard EICAR antivirus test file
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > eicar.txt

# Send via SWAKS with attachment
swaks --from attacker@evil.com --to socuser@lab.local --server 10.0.2.15 --attach @eicar.txt
```
**Result:** Email automatically quarantined. ClamAV matched the EICAR signature, confirming gateway-level malware interception before reaching the mailbox.
</details>

---

## ✅ Security Controls Implemented

| Control | Status |
|---|---|
| SMTP Validation | ✅ Implemented |
| Spam Filtering | ✅ Implemented |
| Malware Detection | ✅ Implemented |
| Email Quarantine | ✅ Implemented |
| Sender Validation | ✅ Implemented |
| Email Tracking | ✅ Implemented |
| Centralized Logging | ✅ Implemented |
| Splunk Integration | 🟡 Planned |

---

## 📸 Screenshots

Screenshots are already embedded inline throughout this README — in **Setup Summary**, **Security Testing & Results**, **Logging & Monitoring**, and **Splunk Integration**. They're just not visible yet because the image files don't exist in the repo.

**To make them appear:** drop your PNG/JPG files into [`screenshots/`](screenshots/) using the exact filenames listed in [`screenshots/README.md`](screenshots/README.md) (e.g. `01-pmg-dashboard.png`, `02-postfix-service.png`, etc.). GitHub will render every `![...](screenshots/...)` reference in this file automatically — no other edits needed. Until then, GitHub just shows a broken-image icon at each spot.

---

## 📊 Logging & Monitoring

**Log sources:** `/var/log/mail.log`, `/var/log/syslog`

Monitoring covers full message lifecycle tracking, spam scoring events, virus detection events, SMTP connection metadata, and quarantine activity — the foundation for the SIEM integration below.

![Mail Logs](screenshots/12-mail-logs.png)

---

## 🔭 Splunk Integration (Planned)

**Objective:** Forward PMG/Postfix logs into Splunk Enterprise for centralized correlation, search, and real-time alerting.

**Planned alert use cases:**
- Malware Detection Alert
- Spam Detection Alert
- Email Volume Monitoring (baseline deviation)
- Top Sender Analysis
- Email Spoofing Detection

```spl
index=email
| stats count by sender
```



---

## 🎯 Skills Demonstrated

- Secure Email Gateway (SEG) architecture and layered defense-in-depth design
- SMTP / mail transfer protocol operations and relay configuration
- Adversary-emulation test design (spam, spoofing, malware) to validate — not just configure — controls
- Multi-layer spam detection tuning (reputation, collaborative, statistical)
- Gateway-level malware detection using industry-standard EICAR methodology
- SMTP protocol testing with SWAKS
- Log analysis and incident triage using `mail.log` / `syslog`
- SIEM integration planning (Splunk log forwarding, detection queries)

---

## 🚀 Future Enhancements

- [ ] Complete Splunk SIEM integration with live dashboards
- [ ] Add SPF, DKIM, and DMARC enforcement for cryptographic anti-spoofing
- [ ] Automate quarantine-and-notify workflows via SOAR (e.g., Shuffle, TheHive)
- [ ] Build a recurring detection-validation pipeline (continuous control testing)
- [ ] Map implemented controls to MITRE ATT&CK (e.g., T1566 Phishing)

---

## 👤 Author

**Bhuvan K P**
Cybersecurity Analyst | SOC Analyst | Threat Hunter — Bengaluru, India
🔗 [LinkedIn](www.linkedin.com/in/bhuvankpceh) &nbsp;|&nbsp; 📧 [Email](bhuvankulal4u@gmail.com)

---

⭐ If this project is useful as a reference for your own SOC/Blue Team lab, consider starring the repo!
