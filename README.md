<div align="center">

# Om Narendra Pakhale
### AI Security Researcher & Detection / AppSec Systems Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/om-pakhale/)
[![HackerOne](https://img.shields.io/badge/HackerOne-494849?style=for-the-badge&logo=hackerone&logoColor=white)](https://hackerone.com/om0405)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@om-pakhale)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/om-pakhale)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/om-pakhale)

<p align="center">
  <em>Engineering at the intersection of Application Security, AI-driven threat detection, and privilege-isolated systems telemetry.</em>
</p>

---

</div>

## 📌 Technical Focus

- **Academic Track:** B.Tech in Artificial Intelligence & Machine Learning (2028 Batch) at D.K.T.E. Society's Textile & Engineering Institute.
- **Security Research & Recon:** Independent bug bounty researcher on HackerOne (100% Signal, 100 Reputation), specializing in REST API authorization flaws (BOLA/BAC), OAuth 2.0/JWT logic vulnerabilities, and automated reconnaissance pipelines (`subfinder`, `httpx`, `katana`, `ffuf`, `nuclei`, Burp Suite).
- **AI + SecOps Tooling:** Building agentic security workflows (connecting Gemini models to Burp Suite via Model Context Protocol) and decoupled packet-level detection engines.
- **Technical Writing:** Publishing security architecture post-mortems and vulnerability breakdowns on Medium.

---

## 🛠️ Technical Competency Matrix

| Domain | Technologies & Core Tools |
| :--- | :--- |
| **Application & API Security** | OWASP Top 10, Burp Suite, Frida (Dynamic Instrumentation), OAuth 2.0 / JWT Analysis, `subfinder`, `httpx`, `katana`, `ffuf`, `nuclei` |
| **Offensive & AD Internals** | Active Directory Exploitation (Kerberoasting, AS-REP Roasting, Pass-the-Hash, DCSync), Impacket, NetExec (`nxc`), Evil-WinRM, Mimikatz |
| **Detection & Telemetry** | Scapy (DPI), Linux Raw Sockets & Kernel Capabilities (`CAP_NET_RAW`), Wireshark, Sysmon, Windows Event Logs (4624, 4672, 4769) |
| **AI, ML & Agentic Tooling** | Model Context Protocol (MCP), Gemini API (`google-genai`), Scikit-Learn (Random Forest, TF-IDF), PyTorch, ResNet-18, Res-UNet |
| **Systems & Automation** | Python, C/C++, Java (Spring Boot), Bash, PowerShell, SQLite (WAL Mode), MySQL, Docker, n8n Automation |

---

## 🚀 Featured Engineering & Security Projects

### 🛡️ [Sentinel-Sec (SecurAI): Privilege-Separated DPI & SecOps Triage Engine](https://github.com/om-pakhale/SecurAI)
*Decoupled Network Intrusion Detection & Asynchronous LLM Triage Pipeline*
- Isolated a live `Scapy` packet sniffer daemon using Linux kernel capabilities (`CAP_NET_RAW`) from an unprivileged `Streamlit` telemetry dashboard via lock-free **SQLite WAL mode**, eliminating root web-UI privilege escalation vectors.
- Trained a character n-gram TF-IDF + Random Forest classifier across 25,000+ SQLi, XSS, Command Injection, and LFI payloads (99.66% test accuracy; 99.87% accuracy on WAF-bypass/context-aware payloads).
- Wired an event-driven `n8n` webhook gateway with `Gemini` under strict prompt guardrails to synthesize asset impact and dispatch real-time remediation runbooks.

### 🤖 Burp Suite MCP AI Security Agent (`burp.py`)
*Model Context Protocol Bridge Connecting Google Gemini to Live HTTP Proxy Traffic*
- Engineered a custom Python MCP client integrating Gemini models directly with Burp Suite's 24 MCP tools for automated HTTP proxy inspection, regex-filtered endpoint analysis, and anomaly triage.
- Built resilient execution handling including dynamic model fallback, rate-limit recovery, and context-window pruning for high-volume reconnaissance sessions.

### 👁️ [DrishtiSetu AI: Offline-Tolerant Retinal Screening Copilot](https://github.com/om-pakhale/DristhiSetu)
*Edge-Resilient Medical AI Architecture — Top 45–50 Selection, Smart India Hackathon 2026 Internal Evaluation*
- Led a 6-member team to architect a multi-stage edge diagnostic pipeline coupling `Res-UNet` biomarker segmentation with `ResNet-18` grading and deterministic clinical safety overrides.
- Modeled a fault-tolerant store-and-forward telemetry queue in `Simulink` with Layer-4 Grad-CAM explainability and automated A4 PDF clinical reporting.

### 🏢 Active Directory Attack & Telemetry Lab
*Enterprise Identity Exploitation & Defensive Log Correlation*
- Multi-tier VirtualBox/VMware lab simulating Windows Server 2022 Domain Controllers and Windows 11 Enterprise endpoints.
- Executed and analyzed Kerberoasting, AS-REP Roasting, Pass-the-Hash (PtH), and LSASS protection (`RunAsPPL`) alongside Windows Security Event ID correlation.

### 🌐 Additional Systems & Full-Stack Builds
- **NirbhayaNet:** Real-time personal safety and emergency live-streaming backend built with Java and normalized MySQL schemas.
- **Career-Guider:** Gamified career progression and verified recruiter portfolio web platform built with JavaScript, Tailwind CSS, and Supabase (RLS).
- **Industrial IoT Telemetry Suite:** MicroPython firmware on Raspberry Pi Pico W streaming DHT11 sensor telemetry and PWM servo actuation via MQTT/REST (Blynk Cloud & ThingSpeak).

---

## 📊 Live Activity & Engineering Telemetry

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=om-pakhale&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Om's GitHub Stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=om-pakhale&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" height="165" />
</div>

---

<div align="center">
  <sub>Open to AppSec, Product Security, Threat Intelligence, and Detection Engineering internships.</sub>
</div>