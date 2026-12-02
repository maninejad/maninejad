# Hi, I'm Mani 👋

**Cyber security graduate (RMIT University) · Melbourne, Australia**

I came to cyber security from digital design. Design taught me to think about how people actually use systems; security taught me how those systems break. I now spend most of my time building labs on real infrastructure, attacking my own setup, and writing up what I find in plain English.

🔭 **Currently:** Google Cybersecurity Certificate → CompTIA Security+ (SY0-701) · practising on TryHackMe and Hack The Box

🎯 **Looking for:** entry-level security roles (SOC, security analyst, associate security engineer)

🌐 **Lab write-ups:** [lab.maninejad.com](https://lab.maninejad.com/)

---

## 🛡️ What I work with

| Area | Tools and skills |
|---|---|
| Detection and monitoring | Wazuh SIEM (OpenSearch indexer, rules, dashboard), MITRE ATT&CK mapping, Splunk (SPL) |
| Offensive / pentesting | Kali Linux, Nmap, Nikto, Searchsploit, Metasploit, Wireshark, DVWA, TryHackMe, Hack The Box |
| Cloud | AWS VPC, public/private subnets, route tables, Internet Gateway, EC2, security groups, Elastic IP, Route 53, IAM |
| Network security | Tailscale / WireGuard, VLAN segmentation, site-to-site VPN design, Cisco ASA 5505, zone-based firewall, IPS, ACLs |
| Web and server | nginx, Apache, Let's Encrypt TLS, FastAPI, Linux server hardening (Ubuntu, Amazon Linux) |
| Identity | Active Directory DS and DNS design, OU-based access control |
| Scripting | Python, Bash, Git / GitHub |
| Governance and frameworks | ASD Essential Eight, ISM, NIST CSF, ISO 27001, PCI DSS / NIST 800-53 mappings, risk assessment, incident response planning |
| Infrastructure | VMware Workstation, VirtualBox, Incus containers, LVM, Ollama (local LLM inference) |

---

## 🔬 Labs on real infrastructure ([lab.maninejad.com](https://lab.maninejad.com/))

### 🟢 [Wazuh SIEM monitoring a live AWS host](https://lab.maninejad.com/network-security/)
Self-hosted Wazuh 4.9.2 (manager, OpenSearch indexer, dashboard) on a VMware VM behind home NAT, with an agent on the production EC2 server that runs this site. Manager and agent talk over a Tailscale (WireGuard) mesh, so nothing on the home network is exposed.
- Within hours of going live, Wazuh caught real background internet scanning (rule 31101) probing /config.json and /sitemap.xml, mapped to PCI DSS, GDPR and NIST 800-53.
- A staged SSH login for a non-existent user from Kali appeared in the agent's auth.log alerts within seconds, confirming the pipeline end to end.
- Troubleshooting: expanded an undersized LVM disk (growpart, pvresize, lvextend, resize2fs) and recovered a half-installed package with broken maintainer scripts.
- Next: custom brute-force rule for the FastAPI /api/chat endpoint, file integrity monitoring on /var/www/html and /etc/nginx, nginx log ingestion.

### 🔍 [External reconnaissance of my own web server](https://lab.maninejad.com/websecurity/)
Attacker's-eye view of lab.maninejad.com (nginx on Ubuntu, AWS, Let's Encrypt).
- Full 65,535-port Nmap scan with version detection: only 80 and 443 open, everything else filtered by the security group.
- Nikto scan: strong TLS cipher suite, valid certificate, no dangerous files or misconfigurations.
- Searchsploit review of nginx results, each ruled out against the deployed version.
- One finding: server version disclosed in the Server header. Remediation documented (server_tokens off).

### ☁️ [AWS security lab](https://lab.maninejad.com/aws-security-lab/)
- Built a two-tier VPC with a public subnet routed through an Internet Gateway and an isolated private subnet, an EC2 web server (Apache on Amazon Linux), Elastic IP and a Route 53 A record. Verified the full path from DNS to Apache with curl, dig and browser tests.
- Diagnosed a security group gap (SSH worked, HTTP failed silently) and fixed the inbound rules.
- Designed a hybrid Active Directory and disaster-recovery architecture for a client: onsite domain controller, NAS and Wazuh SIEM on segmented VLANs, a private-only AWS DR VPC, a site-to-site VPN and OU-based access control.

### 🤖 [AI lab](https://lab.maninejad.com/chat/)
Experimental AI chat workspace with a FastAPI backend on AWS, with requests logged for security research. It's also a target for the monitoring work above.

---

## 🎓 Coursework and earlier labs

- **Kali → Metasploitable penetration test:** Nmap, Wireshark, Telnet exploitation, DVWA web vulnerabilities and the vsftpd 2.3.4 backdoor via Metasploit, written up with risk ratings and remediation.
- **Secure network perimeter (Cisco Packet Tracer):** three-site design with ASA 5505 (NAT, DHCP), zone-based firewall and IPS, and a site-to-site IPsec VPN, tested against Telnet brute force and a ping flood.
- **Essential Eight security plan:** risk management, incident response, third-party vendor assessment and maturity mapping for a fictional organisation.
- **Threat analysis and compliance:** threat landscape report (ransomware, AI-powered phishing, supply chain, nation-state) and a comparison of two organisations' IT security policies.
- **Python network tooling:** ping sweeps (subprocess, ping3), hostname checks and automation scripts.

### Repositories
- [Active-Directory-Lab](https://github.com/maninejad/Active-Directory-Lab)
- [aws-cyber-lab](https://github.com/maninejad/aws-cyber-lab)
- [hermes-agent-docs](https://github.com/maninejad/hermes-agent-docs): self-hosted AI agent in an Incus container on Kali with local LLM inference (Ollama)
- CTF: [invisible-ink](https://github.com/maninejad/invisible-ink)

---

## 📜 Education and certifications

- **Cyber Security, RMIT University** (graduated 2026)
- **CCNA coursework**, Cisco Networking Academy
- **Google Cybersecurity Professional Certificate** (in progress)
- **CompTIA Security+ SY0-701** (in progress)
- Google UX/UI Certificate · Google Generative AI Certificate
- Bachelor of Visual Communication, Monash University · Bachelor of Computer Applications, Bangalore University

## 💼 Before security

Senior Digital Designer and Web Designer roles at Blackmagic Design, Officeworks and ASRC, plus freelance WordPress / WooCommerce work with Stripe and Zeller payment integrations. Years of explaining technical decisions to non-technical stakeholders.

---

## 📫 Contact

- Website and CV: [lab.maninejad.com](https://lab.maninejad.com/)
