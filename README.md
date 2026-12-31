![Awesome Cybersecurity & Threat Protection Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome Cybersecurity & Threat Protection

## Best Cybersecurity, SIEM, XDR, EDR & Threat Protection Tools Ecosystem

**Curated List of Enterprise SaaS Security Platforms & Open-Source GitHub Projects**  
*Focused on SIEM, XDR/EDR, CNAPP, Network Intrusion Detection (IDS/IPS), eBPF Runtime Security, SOAR & Threat Intelligence*  
**Last updated: January 2027**

This repository tracks the top **commercial SaaS cybersecurity platforms** and **open-source threat protection projects** for modern Security Operations Centers (SOC). These tools provide real-time endpoint detection and response (EDR/XDR), security information and event management (SIEM), cloud-native application protection (CNAPP), network intrusion detection, threat intelligence aggregation, vulnerability scanning, and automated incident response (SOAR) across cloud, Kubernetes, and hybrid environments.



**Examples** include Elastic Security, CrowdStrike Falcon, Palo Alto Cortex, SentinelOne, Microsoft Defender, Wiz, Splunk Enterprise Security, Datadog Cloud Security, Recorded Future, and Rapid7 (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, host-based intrusion detection, network packet inspection, eBPF runtime security, and SOAR automation — ideal for SOC analysts, security engineers, and threat hunters building transparent, vendor-neutral defense stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global cybersecurity and threat protection market is valued at over **$200B+ annually** (with SIEM, XDR, and CNAPP representing the fastest-growing segments at ~15–20% CAGR). The sector is **moderately fragmented**: hyperscalers and platform giants (Microsoft, Palo Alto Networks, CrowdStrike) are consolidating market share through bundled XDR/CNAPP suites, while specialized vendors and open-source ecosystems thrive in niche detection, runtime eBPF security, and threat intelligence.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Defender](https://microsoft.com)** | Comprehensive cloud-native XDR and security suite protecting endpoints, identities, email, cloud apps, and multi-cloud infrastructure. | `$3/user/mo` (Defender for Business) | 30-day free trial (up to 25 users/devices) | $3.1T market cap ($25B+ security rev) |
| **[Palo Alto Cortex (XDR / XSIAM)](https://paloaltonetworks.com)** | AI-driven security operations and extended detection and response platform integrating endpoint, network, and cloud telemetry for automated SOC workflows. | `$40/endpoint/yr` (Cortex XDR Prevent) | 30-day free trial (up to 100 endpoints, guided onboarding) | $115B market cap ($8.5B+ ARR) |
| **[CrowdStrike Falcon](https://crowdstrike.com)** | Cloud-native endpoint and workload protection platform leveraging behavioral AI, threat intelligence, and lightweight agents to stop breaches in real time. | `$59.99/device/yr` (Falcon Go) | 15-day free trial (full Falcon Prevent & Insight, no CC required) | $85B market cap ($4.0B+ ARR) |
| **[Datadog Cloud Security](https://datadoghq.com)** | Unified cloud SIEM, workload protection, and posture management suite correlating infrastructure telemetry with real-time security threats. | `$15/host/mo` (Workload Security) | Free tier: up to 5 hosts (1-day retention); 14-day Pro trial | $45B market cap ($2.7B+ ARR) |
| **[Wiz](https://wiz.io)** | Agentless cloud-native application protection platform (CNAPP) providing full-stack vulnerability scanning, attack-path analysis, and runtime threat detection. | `$1,500/mo` (Enterprise CNAPP) | 14-day free trial (agentless cloud scan, guided PoC) | $32B valuation ($500M+ ARR) |
| **[Splunk Enterprise Security](https://splunk.com)** | Enterprise SIEM and security analytics solution enabling risk-based alerting, threat intelligence correlation, and large-scale incident investigation. | `$150/GB/mo` (Splunk Cloud + ES) | 14-day free trial (up to 5 GB/day ingestion) | $28B acquisition ($4.2B+ ARR) |
| **[Elastic Security](https://elastic.co)** | Unified SIEM, endpoint security (EDR/XDR), and cloud security platform built on the Elastic Stack for real-time threat detection, hunting, and automated response. | `$95/mo` (Elastic Cloud Gold) | 14-day free trial (full Elastic Cloud features, no CC required) | $10B market cap ($1.4B+ ARR) |
| **[SentinelOne Singularity](https://sentinelone.com)** | Autonomous AI cybersecurity platform delivering real-time prevention, detection, and automated rollback across endpoints, cloud workloads, and identities. | `$69.99/endpoint/yr` (Singularity Core) | 14-day free trial (full Singularity Complete features) | $8B market cap ($820M+ ARR) |
| **[Recorded Future](https://recordedfuture.com)** | Real-time threat intelligence platform aggregating open, dark web, and technical sources to proactively identify emerging cyber threats and vulnerabilities. | `$2,500/mo` (Intelligence Cloud) | 14-day free trial (browser extension & limited portal) | $2.65B acquisition ($350M+ est. rev) |
| **[Rapid7 (InsightIDR / InsightVM)](https://rapid7.com)** | Cloud security operations platform combining SIEM, vulnerability management, attack surface monitoring, and automated incident orchestration. | `$1.75/asset/mo` (InsightVM) | 30-day free trial (full InsightIDR/InsightVM features) | $2.5B market cap ($840M+ ARR) |



## 🛡️ Open-Source GitHub Projects

- **[Trivy](https://github.com/aquasecurity/trivy)** [![GitHub stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Fast, all-in-one open-source vulnerability, misconfiguration, secret, and SBOM scanner for container images, filesystems, Git repos, and Kubernetes clusters.

- **[Nuclei](https://github.com/projectdiscovery/nuclei)** [![GitHub stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social&color=white)](https://github.com/projectdiscovery/nuclei/stargazers)  
  Fast, customizable open-source vulnerability scanner powered by community-curated YAML templates to detect CVEs, misconfigurations, and exposed panels.

- **[Osquery](https://github.com/osquery/osquery)** [![GitHub stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Open-source operating system instrumentation framework exposing macOS, Windows, and Linux endpoints as a high-performance relational SQL database.

- **[OWASP ZAP](https://github.com/zaproxy/zaproxy)** [![GitHub stars](https://img.shields.io/github/stars/zaproxy/zaproxy?style=social&color=white)](https://github.com/zaproxy/zaproxy/stargazers)  
  Automated open-source web application penetration testing and Dynamic Application Security Testing (DAST) tool.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Comprehensive open-source security platform uniting XDR and SIEM capabilities for endpoint protection, log analysis, file integrity monitoring, and compliance.

- **[Kubescape](https://github.com/kubescape/kubescape)** [![GitHub stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  Open-source Kubernetes security platform providing risk analysis, security compliance, RBAC visualizer, and image vulnerability scanning.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Modern open-source, collaborative intrusion prevention system (IPS) analyzing behavior logs to block malicious IPs and share real-time threat intelligence.

- **[Sigma](https://github.com/SigmaHQ/sigma)** [![GitHub stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, vendor-agnostic SIEM detection rules convertible into Elastic, Splunk, QRadar, and OpenSearch queries.

- **[YARA](https://github.com/VirusTotal/yara)** [![GitHub stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  Industry-standard open-source pattern-matching Swiss Army knife for malware researchers to identify, classify, and hunt malware families.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF-graduated open-source cloud-native runtime security tool using Linux eBPF and kernel probes to detect anomalous container and host behavior in real time.

- **[Zeek](https://github.com/zeek/zeek)** [![GitHub stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Powerful open-source network analysis framework converting raw network traffic into structured, high-level transaction logs for deep threat hunting.

- **[OpenCTI](https://github.com/OpenCTI-Platform/opencti)** [![GitHub stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Modern open-source Cyber Threat Intelligence platform structuring technical and non-technical threat knowledge using STIX 2 standards and graph relationships.

- **[MISP (Malware Information Sharing Platform)](https://github.com/MISP/MISP)** [![GitHub stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Leading open-source threat intelligence platform for gathering, sharing, storing, and correlating Indicators of Compromise (IoCs) and threat actor data.

- **[Suricata](https://github.com/OISF/suricata)** [![GitHub stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance, multi-threaded open-source network intrusion detection (IDS), intrusion prevention (IPS), and network security monitoring engine.

- **[Snort](https://github.com/snort3/snort3)** [![GitHub stars](https://img.shields.io/github/stars/snort3/snort3?style=social&color=white)](https://github.com/snort3/snort3/stargazers)  
  Classic open-source network intrusion prevention and detection system capable of real-time traffic analysis and packet logging on IP networks.

- **[Tetragon (Cilium)](https://github.com/cilium/tetragon)** [![GitHub stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  Open-source eBPF-based security observability and runtime enforcement engine providing real-time syscall filtering and process isolation in Kubernetes.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source Security Incident Response Platform (SIRP) tightly integrated with MISP and Cortex for collaborative SOC case management.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform enabling rapid live queries across thousands of hosts.

- **[Tracee (Aqua Security)](https://github.com/aquasecurity/tracee)** [![GitHub stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers)  
  eBPF-powered Linux runtime security and forensics tracing system calls and behavioral patterns.

- **[Shuffle](https://github.com/Shuffle/Shuffle)** [![GitHub stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform enabling drag-and-drop incident response playbooks across security tools.

- **[GRR Rapid Response](https://github.com/google/grr)** [![GitHub stars](https://img.shields.io/github/stars/google/grr?style=social&color=white)](https://github.com/google/grr/stargazers)  
  Remote live forensics and incident response investigations across enterprise fleets.

- **[Coraza WAF](https://github.com/corazawaf/coraza)** [![GitHub stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers)  
  Enterprise-grade, OWASP-compatible open-source Web Application Firewall (WAF) written in Go.

- **[Security Onion](https://github.com/Security-Onion-Solutions/securityonion)** [![GitHub stars](https://img.shields.io/github/stars/Security-Onion-Solutions/securityonion?style=social&color=white)](https://github.com/Security-Onion-Solutions/securityonion/stargazers)  
  Free and open-source Linux distribution for threat hunting, enterprise security monitoring, and log management integrating Suricata, Zeek, Elastic, and Wazuh.

- **[OSSEC](https://github.com/ossec/ossec-hids)** [![GitHub stars](https://img.shields.io/github/stars/ossec/ossec-hids?style=social&color=white)](https://github.com/ossec/ossec-hids/stargazers)  
  Scalable, multi-platform open-source Host-based Intrusion Detection System (HIDS) performing log analysis, rootkit detection, and active response.

- Many community **MITRE ATT&CK detection rule packs** and **threat-hunting Jupyter notebooks** for proactive SOC operations.



**Frameworks for building custom systems**: Combine **Wazuh** (EDR/SIEM) with **Suricata + Zeek** (network telemetry), **Falco** (container runtime), **MISP / OpenCTI** (threat intel), and **TheHive + Shuffle** (case management & SOAR) for an end-to-end open-source SOC.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Active intrusion prevention (IPS), automated host isolation, and vulnerability scanners should only be deployed against authorized systems and tested in staging to prevent service disruptions.

- Self-hosted SIEM and threat detection platforms process sensitive security logs and telemetry; enforce strict encryption, role-based access control (RBAC), and tamper-evident log retention.



---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cybersecurity-Threat-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cybersecurity-Threat-Protection&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Cybersecurity & Threat Protection**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** this repository with your team and the broader security community.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)
[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

---

**Made for SOC analysts, threat hunters, security engineers, and open-source defenders.**  

Let's make cybersecurity and threat protection more open, collaborative, and resilient.
