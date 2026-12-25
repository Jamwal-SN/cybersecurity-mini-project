# cybersecurity-mini-project
# Cybersecurity Mini-Project: Vulnerability Assessment (Metasploitable 2)

**Author:** Sidhi Jamwal  
**Environment:** Windows 11 Host | VMware Workstation | Kali Linux (Attacker) | Metasploitable 2 (Target)  
**Network Mode:** Isolated Host-Only Network  
**Target IP:** `192.168.88.129`

---

## 1. Objective & Scope
Conduct a structured, non-destructive reconnaissance and vulnerability assessment against an intentionally vulnerable lab target (**Metasploitable 2**) inside an isolated Host-only VMware network. No exploits were executed; all findings are documented via read-only enumeration, version detection, and `searchsploit` lookups.

---

## 2. Methodology & Artifacts
| Phase | Task | Saved Log / Artifact |
| :--- | :--- | :--- |
| **Lab Setup** | Isolated Host-only VMware setup (Kali & Metasploitable 2) | `S1.jpg` |
| **Passive Recon** | WHOIS, DNS, and subdomain enumeration | `whois.txt`, `dns.txt`, `subdomains.txt`, `S2.png` |
| **Discovery & Scanning** | Quick scan, full port scan, version detection, default scripts | `quick.txt`, `allports.txt`, `ver.txt`, `scripts.txt`, `S3.png`, `S4.png` |
| **Vulnerability Analysis** | FTP, Samba, Web (`whatweb`/`nikto`), and `searchsploit` lookups | `ftp_anon.txt`, `ftp_vuln.txt`, `smb_os.txt`, `smb_vuln.txt`, `whatweb.txt`, `nikto.txt`, `searchsploit.txt`, `S5.png`, `S6.png` |
| **Challenge Services** | Service & security analysis of Telnet, IRC, and VNC | `challenge_telnet.txt`, `challenge_irc.txt`, `challenge_vnc.txt` |

---

## 3. Key Findings & Remediation

### A. Core Services (`searchsploit` & Automated Scans)
| Port / Service | Detected Version | Vulnerability / Reference | Risk | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **21/tcp — FTP** | `vsftpd 2.3.4` | Backdoor Command Execution (**CVE-2011-2523**; Exploit-DB `49757.py`, `17491.rb`) | **Critical** | Immediately remove/upgrade `vsftpd` to a clean, patched version or disable FTP in favor of SFTP/SCP. |
| **139/445/tcp — Samba** | `Samba 3.0.20` | Username map script Command Execution (**CVE-2007-2447**; Exploit-DB `16320.rb`) | **Critical** | Upgrade Samba to a supported release and restrict SMB access with firewall rules. |
| **80/tcp — HTTP** | `Apache 2.2.8` | Outdated/EOL server; multiple advisories including `OPTIONS` Memory Leak (`< 2.2.34`), `mod_setenvif` Integer Overflow (`< 2.2.21`), and `Apache + PHP < 5.3.12` RCE | **High** | Upgrade Apache and PHP to currently supported versions, disable unnecessary modules/headers, and review Nikto findings. |

*Note: Automated SMB vulnerability scripts did not flag Samba 3.0.20 directly; manual version lookup via `searchsploit` was essential to identify **CVE-2007-2447**.*

### B. Challenge Services Investigation
| Port / Service | Version / Protocol | Finding | Risk | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **23/tcp — Telnet** | `Linux telnetd` | Transmits credentials and commands in **plain text** (no encryption). | **High** (~7.5) | Disable Telnet and migrate to **SSH (`22/tcp`)** for encrypted remote administration. |
| **6667/tcp — IRC** | `UnrealIRCd` (`irc.Metasploitable.LAN`) | Known backdoor in UnrealIRCd 3.2.8.1 allowing remote command execution (**CVE-2010-2075**). | **Critical** (~9.8–10.0) | Remove the compromised installation, verify official checksums on upgrade, or disable port `6667/tcp`. |
| **5900/tcp — VNC** | RFB `3.3` (`VNC Authentication (2)`) | Password handshake only; session traffic (screen, keystrokes) is typically **unencrypted** and legacy RFB uses weak 8-character password limits. | **Medium–High** (~6.5–7.5) | Disable VNC if unused, enforce strong passwords, restrict port `5900/tcp`, and tunnel VNC over **SSH or VPN**. |

---

## 4. Cleanup & Safety
- All testing was strictly limited to the local **Host-only** lab VM (`192.168.88.129`).
- No exploit payloads were executed against the target or any external network.
