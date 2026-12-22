# John Danko

Cybersecurity graduate based in Greater Philadelphia pursuing an SOC Analyst role, with hands-on practice in SIEM, log analysis, network traffic analysis, and incident response.

- B.S. in Computer Information Science, Cybersecurity Specialization, Gwynedd Mercy University (Cum Laude, Fall 2024)
- Competed in the DoD Cyber Sentinel Skills Challenge (Correlation One, June 2025) in forensics, malware and reverse engineering, networking and recon, OSINT, and web security
- Wrote a malware incident response case study, SOC playbooks for five alert types, and incident reports from provided tcpdump and Wireshark logs
- Building hands-on skills in Splunk and Google Security Operations through SOC labs

**Tools:** Splunk, Google Security Operations, Microsoft Defender, Wireshark, tcpdump, Nmap, Nessus, Metasploit, Burp Suite, FTK Imager, Autopsy, John the Ripper, pfSense, OpenSSL, MariaDB, Linux CLI (chmod, sudo, sha256sum), curl, ifconfig  
**Frameworks:** NIST SP 800-61, NIST CSF, NIST SP 800-30, MITRE ATT&CK, Cyber Kill Chain, PASTA, STRIDE, OWASP Top 10, CIA Triad, AAA  
**Compliance:** PCI DSS, GDPR, HIPAA, FedRAMP, FIPS 140-3  
**Languages:** Python, Bash, C++, Java, SQL, HTML, JSON, Regex  
**Familiar with (coursework):** Suricata, Zeek, VirusTotal, IBM QRadar, Elastic, Hashcat

## 🗂️ Project Tree

<pre>
<b>john-danko-cyber/</b>
├── <b>Incident Response</b>
│   ├── <a href="https://github.com/john-danko-cyber/SOC-Incident-Response-Playbook">SOC-Incident-Response-Playbook</a>              # NIST 800-61 + MITRE ATT&amp;CK playbooks
│   ├── <a href="https://github.com/john-danko-cyber/SOC-Workstation-Triage-Lab">SOC-Workstation-Triage-Lab</a>                  # CompTIA course lab, Wazuh SIEM triage, false positive
│   ├── <a href="https://github.com/john-danko-cyber/SOC-Triage-App">SOC-Triage-App</a> | <a href="https://soc-triage-app.vercel.app">Live demo</a>                  # Web app that triages raw security logs and scores incidents with CISA NCISS severity levels
│   ├── <a href="https://github.com/john-danko-cyber/Attack-Surface-Assessment-Lab">Attack-Surface-Assessment-Lab</a>               # CompTIA Security+ course lab, email, host, network border
│   ├── <a href="https://github.com/john-danko-cyber/Phishing-Email-Triage-Lab">Phishing-Email-Triage-Lab</a>                   # CompTIA Security+ course lab, keep or delete phishing emails
│   ├── <a href="https://github.com/john-danko-cyber/Malware-Incident-Response">Malware-Incident-Response</a>                   # DLL sideloading case study
│   ├── <a href="https://github.com/john-danko-cyber/incident-handlers-journal">incident-handlers-journal</a>                   # Ransomware incident, 5 W's
│   ├── <a href="https://github.com/john-danko-cyber/virustotal-pyramid-of-pain">virustotal-pyramid-of-pain</a>                  # VirusTotal IoCs, Pyramid of Pain
│   ├── <a href="https://github.com/john-danko-cyber/phishing-alert-triage">phishing-alert-triage</a>                       # Phishing playbook, ticket escalation
│   ├── <a href="https://github.com/john-danko-cyber/incident-response-journal">incident-response-journal</a>                   # Full journal, links all 6 labs
│   ├── <a href="https://github.com/john-danko-cyber/cybersecurity-framework-incident-response">cybersecurity-framework-incident-response</a>   # NIST CSF, ICMP flood
│   ├── <a href="https://github.com/john-danko-cyber/access-control-incident-investigation">access-control-incident-investigation</a>       # Unauthorized payroll payment
│   ├── <a href="https://github.com/john-danko-cyber/Billing-Account-Threat-Hunt">Billing-Account-Threat-Hunt</a>                 # Defender KQL threat hunt, compromised billing account
│   ├── <a href="https://github.com/john-danko-cyber/Broken-Guardrail-Threat-Hunt">Broken-Guardrail-Threat-Hunt</a>                # Cyber Range KQL threat hunt, Azure AD + AI guardrail bypass
│   └── <a href="https://github.com/john-danko-cyber/Advanced-Honey-Pot-Live-Breach">Advanced-Honey-Pot-Live-Breach</a>              # Cyber Range honeypot, Windows VM and MySQL exposed to the internet
├── <b>Network Traffic Analysis</b>
│   ├── <a href="https://github.com/john-danko-cyber/wireshark-packet-analysis">wireshark-packet-analysis</a>                   # Wireshark display filters
│   ├── <a href="https://github.com/john-danko-cyber/suricata-alerts-and-logs">suricata-alerts-and-logs</a>                    # Suricata rules, fast.log + eve.json
│   ├── <a href="https://github.com/john-danko-cyber/dns-icmp-traffic-analysis">dns-icmp-traffic-analysis</a>                   # tcpdump, DNS/ICMP
│   ├── <a href="https://github.com/john-danko-cyber/website-redirect-malware-analysis">website-redirect-malware-analysis</a>           # tcpdump, malicious redirect
│   └── <a href="https://github.com/john-danko-cyber/syn-flood-attack-analysis">syn-flood-attack-analysis</a>                   # Wireshark, SYN flood DoS
├── <b>Risk, Threats &amp; Vulnerabilities</b>
│   ├── <a href="https://github.com/john-danko-cyber/pasta-threat-modeling">pasta-threat-modeling</a>                       # PASTA, 7 stages
│   ├── <a href="https://github.com/john-danko-cyber/vulnerability-assessment-report">vulnerability-assessment-report</a>             # NIST SP 800-30, MySQL
│   ├── <a href="https://github.com/john-danko-cyber/network-hardening-risk-assessment">network-hardening-risk-assessment</a>           # MFA, passwords, firewall
│   ├── <a href="https://github.com/john-danko-cyber/Internal-Security-Audit">Internal-Security-Audit</a>                     # Controls + compliance
│   ├── <a href="https://github.com/john-danko-cyber/parking-lot-usb-exercise">parking-lot-usb-exercise</a>                    # USB baiting assessment
│   └── <a href="https://github.com/john-danko-cyber/file-integrity-verification">file-integrity-verification</a>                 # CompTIA Security+ course lab, PowerShell MD5 hash comparison
├── <b>Security Architecture</b>
│   ├── <a href="https://github.com/john-danko-cyber/bitlocker-drive-encryption">bitlocker-drive-encryption</a>                  # CompTIA Security+ course lab, BitLocker FDE with a TPM
│   ├── <a href="https://github.com/john-danko-cyber/bitlocker-tpm-activation">bitlocker-tpm-activation</a>                    # CompTIA Security+ course lab, TPM activation and BitLocker FDE
│   ├── <a href="https://github.com/john-danko-cyber/certificate-authority-management">certificate-authority-management</a>            # CompTIA Security+ course lab, Windows CA certificate management
│   ├── <a href="https://github.com/john-danko-cyber/configure-cryptographic-solutions">configure-cryptographic-solutions</a>           # CompTIA Security+ course lab, CA trust, EFS, and SHA-256 hashing
│   ├── <a href="https://github.com/john-danko-cyber/provision-user-accounts">provision-user-accounts</a>                     # CompTIA Security+ course lab, AD OU, groups, GPOs, computer and user accounts
│   └── <a href="https://github.com/john-danko-cyber/apply-access-controls">apply-access-controls</a>                       # CompTIA Security+ course lab, AD role groups, NTFS drop box, HR audit, logon restrictions
└── <b>Linux, SQL &amp; Python</b>
    ├── <a href="https://github.com/john-danko-cyber/tcpdump-packet-capture">tcpdump-packet-capture</a>                      # tcpdump capture + filters
    ├── <a href="https://github.com/john-danko-cyber/linux-file-permissions">linux-file-permissions</a>                      # chmod, least privilege
    ├── <a href="https://github.com/john-danko-cyber/linux-file-hashing">linux-file-hashing</a>                          # SHA-256 comparison
    ├── <a href="https://github.com/john-danko-cyber/linux-file-decryption">linux-file-decryption</a>                       # Caesar + OpenSSL AES-256
    ├── <a href="https://github.com/john-danko-cyber/sql-filters-security-investigation">sql-filters-security-investigation</a>          # MariaDB login filters
    └── <a href="https://github.com/john-danko-cyber/python-security-automation">python-security-automation</a>                  # 9 Python labs: conditionals, loops, functions, strings, lists, regex, file I/O, allow-list automation
</pre>

📫 [LinkedIn](https://www.linkedin.com/in/john-danko-cyber) | [Portfolio Website](https://john-danko.netlify.app) | [Download Resume](https://github.com/john-danko-cyber/john-danko-cyber/raw/main/John_Danko_Resume.pdf)
