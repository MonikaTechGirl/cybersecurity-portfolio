# Monika | IT & Cybersecurity Portfolio

I'm developing practical technical skills through personal lab work, simulated help desk tickets, guided training and defensive security investigations.

**Current goal:** Entry-level IT Support / Help Desk, building toward defensive cybersecurity and SOC analysis.

## Start here

| Project | What I did and found | Status |
| --- | --- | --- |
| [Acer Aspire 5732Z · SSD and Debian 13](projects/home-it-lab/acer-aspire-5732z/README.md) | Replaced the HDD, installed Debian, verified SMART and TRIM, tested networking and configured UFW. | Setup completed in five sessions |
| [Hidden SSID Troubleshooting](projects/it-support/hidden-ssid/README.md) | Configured a hidden Wi-Fi network and confirmed access with the requester. | Resolved in simulation |
| [HP ProBook 4510s Diagnostics](projects/home-it-lab/hp-probook-diagnostics/README.md) | Reassembled the laptop and checked Windows startup, 4 GB RAM detection and four USB ports. | Diagnostics complete, faults documented |
| [Linux Log Analysis](projects/linux-log-analysis/README.md) | Reviewed authentication and web logs and counted 718 matching password failure entries. | Praxexa training exercise |
| [Real-World Phishing Investigation](projects/real-world-phishing-investigation/README.md) | Compared authentication results, IP reputation and historical URL scans across six emails. | Passive investigation complete |

## IT Support and Networking

| Project | Focus | Verification |
| --- | --- | --- |
| [Home Network Simulation](projects/networking/home-network-simulation/README.md) | Guided Wi-Fi LAN, WAN, DHCP, DNS, HTTP, WPA2 and troubleshooting lab | Completed; all 8 endpoints achieved 0% final packet loss; HTTP results documented |
| [SysDesks Help Desk Professional](projects/it-support/sysdesks-help-desk-professional/README.md) | Practical Windows, account, networking and hardware support simulations | Certificate earned 30 Dec 2026; No Loose Ends achievement: 25 fault-free closures |
| [Getting Started with Cisco Packet Tracer](projects/networking/cisco-packet-tracer/README.md) | Simulated Ethernet, Wi-Fi, DHCP and IPv4 troubleshooting | Course completed; practical 4/4; final passed |
| [DHCP and APIPA](projects/it-support/dhcp-apipa/README.md) | Windows IP configuration and lease renewal | Lease restored; internet not tested |
| [Active Directory New Hire](projects/it-support/ad-new-hire/README.md) | User provisioning and organizational units | Account properties checked; sign-in not tested |
| [Hidden SSID](projects/it-support/hidden-ssid/README.md) | Wi-Fi profile configuration and user communication | Simulated requester confirmed access |
| [Display Resolution](projects/it-support/display-resolution/README.md) | Windows display settings and remote support | Simulated requester confirmed readability |
| [DHCP Pool Troubleshooting](projects/networking/dhcp-pool/README.md) | IBM guided router configuration exercise | Change recorded; all-device connectivity unverified |

## Defensive Cybersecurity and SOC

| Project | Focus | Status |
| --- | --- | --- |
| [Passive Malware Triage](projects/passive-malware-triage/README.md) | Hash-based report analysis, ATT&CK validation, evidence grading | Completed passive investigation; attribution unconfirmed |
| [Phishing Investigation](projects/real-world-phishing-investigation/README.md) | Email security, OSINT, IOC analysis and threat correlation | Completed within passive scope |
| [Cold Boot — TryHackMe](projects/tryhackme/cold-boot/README.md) | Virtual hardware assembly, boot verification and simulated evidence recovery | Completed guided simulation |
| [Windows Event Viewer Investigation](projects/windows-event-log-investigation/README.md) | Sleep/wake events, logon types and timestamp correlation | In progress; sound source unknown |

## Home IT Lab

[HP ProBook 4510s Diagnostics](projects/home-it-lab/hp-probook-diagnostics/README.md) — physical hardware, firmware and Windows troubleshooting. The laptop booted after reassembly; RAM detection, keyboard, touchpad, speakers, DVD eject and all four USB ports were verified. Windows Memory Diagnostic detected no errors (Event ID 1101). The diagnostic learning project is complete; battery, BIOS, drive health, RTC and Wi-Fi findings remain unresolved.

[Acer Aspire 5732Z — SSD upgrade and Debian 13](projects/home-it-lab/acer-aspire-5732z/README.md) — I documented 28 observations across five sessions. After checking Windows, the original disk and RAM, I installed a 240 GB SSD and Debian 13. The short SMART test completed without error. I checked weekly TRIM, applied updates, tested Wi-Fi and DNS, and verified that UFW was active and enabled for startup. The setup was completed on 22 December 2026. Battery wear, unreliable audio and the CPU's reported MDS vulnerability remain documented.

## Linux and technical foundations

[Linux Log Analysis and Parsing](projects/linux-log-analysis/README.md) — I used `grep` to count 718 lines matching `Failed password` in a Praxexa training log. The count alone cannot establish an attack. I also reviewed system, package and web server logs.

[Debian journal investigation](projects/home-it-lab/acer-aspire-5732z/README.md#017--tracing-my-own-sudo-attempts) — I matched timestamps and process IDs to my own interrupted sudo prompts. Two interruptions produced four error lines.

[Linux Fundamentals](projects/linux-fundamentals/README.md) — Praxexa training module, 40/40 exercises passed. The full SOC track is still in progress.

## Tools and skills

Windows Event Viewer, Command Prompt, Active Directory (simulated), TCP/IP, DHCP, Wi-Fi troubleshooting, Debian, Bash, journalctl, SMART, UFW, DNS, Gmail header analysis, AbuseIPDB, IPinfo and urlscan.io.

## Documentation standards

Every case describes the problem, actions, findings, verification and next steps. Projects are labelled as personal lab work, simulations, guided coursework or passive investigations. Some evidence is maintained privately; public summaries identify the limits of verification.

- [Project README template](docs/PROJECT-README-TEMPLATE.md)
- [Pre-publication checklist](docs/PRE-PUBLICATION-CHECKLIST.md)

## Learning roadmap

My current focus is Windows support, networking and Linux administration. I also practise SQL and Python for data filtering and log analysis. Cloud security, governance, risk and compliance (GRC), and AI governance are longer-term interests, not claimed professional experience.

This is a learning portfolio, not a record of professional employment. No account credentials, raw private emails or personal account data are intentionally published.
