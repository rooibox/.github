# 📦 Rooibox.net — Carrier-Grade Security Suite for ISPs

Welcome to the official GitHub Organization for **Rooibox**, an open-source ecosystem designed to provide Unified XDR/SIEM, Active DNS Threat Protection, and Autonomous AI Pentesting tailored specifically for Internet Service Providers (ISPs) and Telecom operators.

---

## ⚡ Key Pillars of the Rooibox Ecosystem

- 🛡️ **Network SIEM & XDR (`rooibox/ruleset` & `rooibox/stack`):** High-performance ingestion pipeline (Vector + Wazuh + OpenSearch) built for agentless Syslog processing from Cisco, Juniper, Huawei, MikroTik, and BNGs.
- 🔒 **Carrier-Grade DNS Security (`rooibox/dns-engine` & `rooibox/threat-feeds`):** Open-source DNS security solution. RPZ-based blocking on Knot Resolver to neutralize C2, botnets, and phishing attempts at the DNS level.
- 🎯 **Agentic AI Pentesting:** Autonomous multi-agent AI framework for continuous attack surface management and breach simulation, driven by the threat model in `rooibox/ruleset`.
- 💻 **Linux Infrastructure Protection:** Agent-based vulnerability detection, FIM, and SCA scanning for Linux servers (BNG, Billing, DNS, Virtualization).

---

## 📂 Ecosystem Repositories

| Repository | Description |
| :--- | :--- |
| **[ruleset](https://github.com/rooibox/ruleset)** | ISP threat model (34 attack scenarios across the network perimeter) plus custom Wazuh decoders & rulesets for telecom vendors (Cisco, Juniper, Huawei, MikroTik, BNG) |
| **[stack](https://github.com/rooibox/stack)** | Infrastructure-as-Code (Docker Compose & Helm Charts) with pre-configured Vector pipelines |
| **[dns-engine](https://github.com/rooibox/dns-engine)** | Knot Resolver configs, Lua sinkhole logic & custom Blockpage engine |
| **[threat-feeds](https://github.com/rooibox/threat-feeds)** | Hourly Threat Intelligence aggregator and RPZ feed builder |
| **[cli](https://github.com/rooibox/cli)** | The `rooibox-cli` tool for effortless GitOps updates and rule testing |
| **[docs](https://github.com/rooibox/docs)** | Vendor logging setup guides, architecture blueprints, and sizing calculators |

---

## 🚀 Quick Start & Deployment

Deploy the complete Rooibox Stack in a single command using our Docker Compose profile:

```bash
git clone https://github.com/rooibox/stack.git
cd stack/docker-compose
docker compose up -d
```
