# Home IT Lab — HP ProBook 4510s Diagnostics and Hardware Investigation

**Sessions:** 14, 21, 22 and 29 November 2026  
**Environment:** Spare physical laptop; non-production personal learning lab  
**Status:** Reassembled and booted successfully; several diagnostic findings remain open.

## 60-second summary

- **Problem:** Investigate an unused laptop and assess its basic operation.
- **My work:** Performed firmware and Windows diagnostics, hardware inspection, disassembly and reassembly.
- **Outcome:** Windows booted after reassembly; battery, BIOS and drive warnings remain unresolved.
- **Next step:** Complete storage, power and peripheral verification before claiming repair.

## Objective
Learn practical laptop hardware inspection, Windows diagnostics and systematic troubleshooting without replacing parts or accessing previous-owner data.

## System inventory
HP ProBook 4510s, Intel Core 2 Duo T6570, 4 GB RAM, 250 GB SATA mechanical HDD, Windows 7 Professional SP1 (32-bit).

## Work performed and findings
- **14 November:** Powered on using an AC adapter and confirmed Windows boot. Identified the installed battery, but Windows displayed "No battery is detected" after reseating. Incorrect system date and BIOS Recovery (500) were recorded.
- **21 November:** Started the built-in comprehensive F4 HDD test. Manually aborted it at 20% after no displayed progress for at least 10 minutes; neither pass nor fail was recorded. A read-only SMART failure-prediction query reported FALSE / Reason 0. Windows Event Viewer showed Disk Event ID 7, indicating a recorded bad-block error. These results do not prove the disk is healthy.
- **22 November:** Accessed and inspected internal components with power disconnected. Removed the keyboard, HDD and two RAM modules; examined cooling, connectors and component placement. An unidentified loose spring was found.
- **29 November:** Reseated both RAM modules, reinstalled the HDD, inspected Wi-Fi antenna and Bluetooth connections, and reassembled the laptop. The BIOS Recovery (500) message recurred, but Windows boot was confirmed.

## Verification and unresolved findings
The successful post-reassembly boot confirms basic operation, not a complete hardware health check. HDD health, battery detection, the BIOS recovery warning, clock retention, the loose spring's origin and post-reassembly peripheral testing remain unresolved. No repair completion or replacement of components is claimed.

## Safety and evidence handling
The legacy operating system is kept out of normal internet use. Previous-owner personal files and credentials were not accessed for the project. Original photographs, hardware identifiers and private reports remain in the private evidence archive; only this sanitized technical summary is included.

## Skills demonstrated
Hardware identification, safe disassembly/reassembly, firmware diagnostics, Windows Event Viewer, basic storage-health investigation, documenting observed versus unverified results.
