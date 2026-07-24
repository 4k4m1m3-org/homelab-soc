# 🛡️ Homelab SOC

<p align="center">
  <img src="banner.png" alt="Homelab SOC Banner" width="100%">
</p>

<p align="center">
  <strong>An open-source journey to build, operate and improve a modern Security Operations Center.</strong>
</p>

<p align="center">
  <a href="https://github.com/4k4m1m3-org/homelab-soc">
    <img src="https://img.shields.io/badge/status-active-success.svg" alt="Status">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  </a>
  <a href="https://4k4m1m3.com/homelab-soc/">
    <img src="https://img.shields.io/badge/Documentation-4k4m1m3.com-0A66C2?logo=bookstack&logoColor=white" alt="Documentation">
  </a>
  <a href="https://github.com/4k4m1m3-org">
    <img src="https://img.shields.io/badge/GitHub-4k4m1m3--org-181717?logo=github" alt="GitHub Organization">
  </a>
</p>

---

# 📖 Overview

Welcome to the public repository of my **Homelab SOC** project.

This repository serves as the central hub for the open-source resources developed throughout the project.

The objective is to design, build and continuously improve a realistic **Security Operations Center (SOC)** using open-source technologies while documenting every stage of the journey.

Although the complete technical documentation is published on my blog, this repository will gradually include reusable resources such as:

- Detection rules
- Automation scripts
- Dashboards
- Playbooks
- Utilities
- Configuration examples
- Documentation

📚 **Complete documentation**

https://4k4m1m3.com/homelab-soc/

---

# 🏗️ Architecture

```text
                          Internet
                              │
                              ▼
                   OPNsense Firewall
                   Suricata IDS / IPS
                              │
            ┌─────────────────┴─────────────────┐
            │                                   │
            ▼                                   ▼
      Windows 11                         Ubuntu Server
       Sysmon Agent                        Linux Logs
            │                                   │
            └─────────────────┬─────────────────┘
                              ▼
                          Wazuh SIEM
                   Detection & Correlation
                  Dashboards & Alerting
                              │
                              ▼
                Investigation & Response
```

---

# 🎯 Objectives

This project aims to:

- Build a practical SOC laboratory
- Learn Blue Team methodologies
- Improve detection engineering skills
- Practice incident response
- Simulate real attack scenarios
- Integrate multiple security technologies
- Develop security automation
- Apply MITRE ATT&CK techniques
- Share knowledge with the cybersecurity community

---

# 🚀 Current Roadmap

## Phase 1 — Infrastructure

- ✅ VirtualBox Lab
- ✅ Network Design
- ✅ Debian Server
- ✅ Windows 11
- ✅ Ubuntu Server

## Phase 2 — Security Stack

- ✅ Wazuh SIEM
- ✅ Windows Agent
- ✅ Sysmon
- ✅ OPNsense Firewall
- ✅ Suricata IDS
- ✅ MITRE ATT&CK

## Phase 3 — Operations

- ⏳ Detection Rules
- ⏳ Dashboards
- ⏳ Automation
- ⏳ Incident Response Playbooks
- ⏳ Purple Team Exercises
- ⏳ Threat Hunting

---

# 🛠️ Technologies

| Category | Technologies |
|----------|--------------|
| SIEM | Wazuh |
| Firewall | OPNsense |
| IDS/IPS | Suricata |
| Endpoint | Sysmon |
| Virtualization | VirtualBox |
| Operating Systems | Linux, Windows |
| Offensive Security | Kali Linux |
| Frameworks | MITRE ATT&CK |
| Languages | Bash, Python |

---

# 📂 Repository

Currently this repository only contains the project overview.

Over time it will evolve into a collection of resources similar to:

```text
.
├── README.md
├── scripts/
├── dashboards/
├── rules/
├── playbooks/
├── automation/
├── docs/
└── examples/
```

---

# 🌐 Ecosystem

This repository is part of the **4k4m1m3 Open Source Ecosystem**, where I share projects focused on cybersecurity, automation and IT operations.

## 🌍 Website

https://4k4m1m3.com

## 📚 Homelab Documentation

https://4k4m1m3.com/homelab-soc/

## 🐙 GitHub Organization

https://github.com/4k4m1m3-org

## 👤 Personal GitHub

https://github.com/wuilmerbolivar

## 💼 LinkedIn

https://linkedin.com/in/wuilmerbolivar/

---

# 🔗 Related Projects

## 📦 log-analyzer

A lightweight command-line utility designed to parse, filter and analyze logs efficiently.

Repository

https://github.com/4k4m1m3-org/log-analyzer

More projects will be added as the ecosystem grows.

---

# 🤝 Contributing

Suggestions, ideas and contributions are always welcome.

If you have recommendations for:

- Detection Rules
- Wazuh Integrations
- Dashboards
- Automation
- Threat Hunting
- Documentation
- New Features

feel free to open an Issue or submit a Pull Request.

---

# ⭐ Support

If you find this project useful, consider:

- ⭐ Starring the repository
- 🍴 Forking it
- 📢 Sharing it with the community
- 👤 Following the organization for future projects

---

# 📄 License

This project is licensed under the MIT License.

---

<p align="center">

Built with ❤️ by <strong>Wuilmer Bolivar</strong>

Building • Detecting • Learning • Sharing

</p>
