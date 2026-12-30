<p align="center">
  <img src="assets/banners/profile-header.svg" alt="Kaio Guilherme — Network Automation, DevOps & Applied AI Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kaio-guilherme/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=flat-square&logo=linkedin&logoColor=93c5fd" alt="LinkedIn"/></a>
  <a href="https://git.rnp.br/kaio.guilherme"><img src="https://img.shields.io/badge/GitLab_RNP-0d1117?style=flat-square&logo=gitlab&logoColor=93c5fd" alt="GitLab RNP"/></a>
  <a href="https://www.kaggle.com/datasets/kaioguilherme/dns-nxdomain-flood-benign-48h"><img src="https://img.shields.io/badge/Kaggle_Dataset_DOI-0d1117?style=flat-square&logo=kaggle&logoColor=93c5fd" alt="Kaggle Dataset"/></a>
  <a href="https://orcid.org/0009-0006-9186-8869"><img src="https://img.shields.io/badge/ORCID-0d1117?style=flat-square&logo=orcid&logoColor=93c5fd" alt="ORCID"/></a>
  <a href="mailto:kaioguilherme444@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=flat-square&logo=gmail&logoColor=93c5fd" alt="Email"/></a>
</p>

<p align="center">
  Network and infrastructure automation engineer working across NetBox (Source of Truth), Linux/Docker, observability, and applied AI — from ML model training to autonomous MCP/RAG agent systems.
</p>

---

<h3 align="center">Featured Repositories</h3>

<div align="center">
<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Kaioguilherme1/NARA-NetBox-RAG-Assistant">NARA-NetBox-RAG-Assistant</a></strong><br/>
      <sub>Multi-agent RAG assistant with OpenAI-compatible APIs for NetBox documentation support and automated YAML infrastructure generation.</sub><br/><br/>
      <code>TypeScript</code> <code>Python</code> <code>RAG</code> <code>LLM Agents</code> <code>NetBox</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Kaioguilherme1/LabRedes-IaC">LabRedes-IaC</a></strong><br/>
      <sub>Infrastructure as Code and reproducible virtualized lab automation developed with the RNP LabRedes research team (formerly Redes Abertas).</sub><br/><br/>
      <code>IaC</code> <code>Containerlab</code> <code>Docker</code> <code>NetOps</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Kaioguilherme1/nxdomain-flood-iforest-tcc">nxdomain-flood-iforest-tcc</a></strong><br/>
      <sub>Unsupervised One-Class Isolation Forest training and detection pipeline for NXDOMAIN Flood (DGA) attacks over ISC BIND 9 query logs in 30s windows.</sub><br/><br/>
      <code>Python</code> <code>Scikit-Learn</code> <code>BIND 9</code> <code>ML</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Kaioguilherme1/dns-log-generator">dns-log-generator</a></strong><br/>
      <sub>Deterministic stochastic DNS traffic simulator (SEED 129547711) modeling 25,000 clients, Zipf distributions, and native BIND 9 log output.</sub><br/><br/>
      <code>Python</code> <code>YAML</code> <code>BIND 9</code> <code>Simulation</code>
    </td>
  </tr>
</table>
</div>

---

### Engineering & Research

- **Infrastructure & Network Automation (RNP / LabRedes):** Source of Truth modeling with NetBox (DCIM/IPAM), Python automation and validation tooling, reproducible virtualized testbeds, and multivendor observability ([LabRedes-IaC](https://github.com/Kaioguilherme1/LabRedes-IaC), [LabRedes-tools](https://github.com/Kaioguilherme1/LabRedes-tools), [netbox-client](https://github.com/Kaioguilherme1/netbox-client), [GitLab RNP](https://git.rnp.br/kaio.guilherme)).
- **AI Agents, MCP & Hybrid RAG:** Architecture and operation of autonomous AI agent ecosystems using Model Context Protocol (MCP) gateways, tool calling, modular on-demand skills, hybrid RAG (SQLite FTS5/BM25 + vector RRF), automated secret sanitization, and control-plane/data-plane security isolation — alongside [NARA-NetBox-RAG-Assistant](https://github.com/Kaioguilherme1/NARA-NetBox-RAG-Assistant).
- **ML Model Training & DNS Security (UFRR):** Defended B.Sc. thesis on unsupervised *One-Class Isolation Forest* anomaly detection over ISC BIND 9 query logs, paired with a public 48h benchmark dataset on Kaggle ([DOI `10.34740/KAGGLE/DSV/22300671`](https://doi.org/10.34740/KAGGLE/DSV/22300671)) and explainable predictive modeling (Scikit-Learn, SHAP).
- **Network Architecture, Deploy & Consulting:** Logical architecture, deployment, and software engineering (no physical cabling) — production Ubiquiti UniFi / UDM Pro deployments (~130 clients, 10GbE server uplink, L2 switching, public-IP DMZ, multi-WAN Starlink failover, isolated CCTV VLAN, firewall/VPN/IDS-IPS), Linux/Docker servers, Zabbix/Grafana, and custom Python/AI automation. Also authored [Saturn-Lab-Datacenter](https://github.com/Kaioguilherme1/Saturn-Lab-Datacenter), [Embracedata-downloader](https://github.com/Kaioguilherme1/Embracedata-downloader), and [Simple-Certbot-installer](https://github.com/Kaioguilherme1/Simple-Certbot-installer).

---

### Technical Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,sklearn,docker,linux,bash,git,grafana,postgres&theme=dark" alt="Core Tech Stack" />
</p>

- **Applied AI, ML & Agents:** `Scikit-Learn`, `Pandas`, `NumPy`, `SHAP`, `MCP (Model Context Protocol)`, `Hybrid RAG (BM25 + Vector)`, `LLM Agents`, `FastAPI`
- **Networking, DevOps & IaC:** `NetBox (DCIM/IPAM)`, `Docker`, `Containerlab`, `IaC`, `GitLab CI/CD`, `ISC BIND 9`, `IPv6`, `BGP`, `VLAN / DMZ / VPN`, `Ubiquiti UniFi (UDM Pro)`, `pfSense`, `dnsperf`
- **Observability & Data:** `Zabbix`, `Grafana`, `Telegraf`, `SNMP`, `ELK Stack`, `InfluxDB`, `IPFIX/NetFlow`, `PostgreSQL`, `Wireshark`, `Tcpdump`
