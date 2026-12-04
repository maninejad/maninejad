# Hi, I'm Mani 👋

**Cyber security graduate (RMIT University) · Melbourne, Australia**

I came to cyber security from digital design. Design taught me to think about how people actually use systems; security taught me how those systems break. I now spend most of my time building labs, breaking things on purpose, use AI agent to understand how they break into systems.

🔭 **Currently:** Google Cybersecurity Certificate → CompTIA Security+ (SY0-701) · practising on TryHackMe and Hack The Box

🎯 **Looking for:** entry-level security roles (SOC, security analyst, associate security engineer)

🌐 **Lab write-ups:** [lab.maninejad.com](https://lab.maninejad.com/)

---

## 🛡️ What I work with

| Area | Tools and skills |
|---|---|
| Offensive / pentesting | Kali Linux, Nmap, Metasploit, Wireshark, DVWA, TryHackMe, Hack The Box |
| Network security | Cisco Packet Tracer, ASA 5505 firewalls, zone-based firewalls, IPS, site-to-site IPsec VPN, VLANs, SSH hardening |
| Detection and monitoring | Splunk (SPL, indexes, knowledge objects) |
| Cloud and identity | AWS lab environment, Active Directory lab |
| Scripting | Python (network tooling, automation), Bash, Git / GitHub |
| Governance and frameworks | ASD Essential Eight, ISM, NIST CSF, risk assessment, incident response planning, policy compliance analysis |
| Web | WordPress, WooCommerce, Stripe and Zeller payment integrations (freelance) |
| Infrastructure | VirtualBox, Incus containers, Ollama (local LLM inference) |

---

## 🔬 Projects and labs

### [Wazuh SIEM monitoring a live AWS host](https://lab.maninejad.com/network-security/)
Self-hosted Wazuh 4.9.2 (manager, OpenSearch indexer, dashboard) on a VMware VM, with an agent on the EC2 server that runs lab.maninejad.com, connected over a Tailscale (WireGuard) mesh so the home network isn't exposed. It caught real internet scanning within hours of going live, and a staged SSH login from Kali showed up in alerts within seconds.

### [External reconnaissance of my own web server](https://lab.maninejad.com/websecurity/)
Nmap full-port scan, Nikto and Searchsploit against lab.maninejad.com (nginx, AWS, Let's Encrypt). Only ports 80 and 443 open, strong TLS, no exploitable vulnerabilities. One finding, server version disclosure, with remediation documented.

### [AI lab](https://lab.maninejad.com/chat/)
Experimental AI chat workspace with a FastAPI backend on AWS, with requests logged for security research.

### Kali → Metasploitable penetration test
Full attack chain against a deliberately vulnerable host: reconnaissance with Nmap, traffic analysis in Wireshark, Telnet exploitation, DVWA web vulnerabilities, and the vsftpd 2.3.4 backdoor via Metasploit. Findings written up as a pentest report with risk ratings and remediation.

### Secure network perimeter (Cisco Packet Tracer)
Designed and documented a three-site enterprise perimeter: routers, switches and an ASA 5505 with NAT and DHCP, a zone-based firewall and IPS on the branch router, and a site-to-site IPsec VPN. Tested it with a Telnet brute-force attempt, a ping flood caught by IPS, and VPN encryption checks.

### [Active-Directory-Lab](https://github.com/maninejad/Active-Directory-Lab)
Home Active Directory environment for practising identity administration and attack/defence scenarios.

### [aws-cyber-lab](https://github.com/maninejad/aws-cyber-lab)
Cloud security lab on AWS: a two-tier VPC (public subnet through an Internet Gateway, isolated private subnet), an EC2 web server with Elastic IP and Route 53, and security group troubleshooting. Also a hybrid Active Directory and disaster-recovery design with a private AWS DR VPC and site-to-site VPN. Write-up: [AWS security lab](https://lab.maninejad.com/aws-security-lab/).

### [hermes-agent-docs](https://github.com/maninejad/hermes-agent-docs)
Documentation for a self-hosted AI agent running in an Incus container on a Kali VM with local LLM inference (Ollama): architecture, environment, session log and runbook.

### Security plan aligned to the ASD Essential Eight
Security plan for a fictional organisation covering risk management, incident response, third-party vendor assessment and Essential Eight maturity.

### Threat analysis and compliance
Threat landscape analysis (ransomware, AI-powered phishing, supply chain attacks, nation-state actors) and a compliance comparison of two organisations' IT security policies.

### Python network tooling
Small scripts for network checks: ping sweeps (subprocess, ping3), hostname checks and conditional automation.

---

## 🏁 Practice and CTFs

- **TryHackMe** and **Hack The Box:** regular practice on offensive and defensive rooms
- CTF: [invisible-ink](https://github.com/maninejad/invisible-ink)

---

## 📜 Education and certifications

- **Cyber Security, RMIT University** (graduated 2026)
- **Google Cybersecurity Professional Certificate** (in progress)
- **CompTIA Security+ SY0-701** (in progress)

---

## 📫 Contact

- Website: [lab.maninejad.com](https://lab.maninejad.com/)
