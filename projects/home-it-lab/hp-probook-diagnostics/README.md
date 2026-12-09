# HP ProBook 4510s — Hardware Diagnostics & Troubleshooting

**Home IT Lab | Project 01 | 14 November – 9 December 2026**

**Project status: COMPLETED — diagnostic learning objective.**  
**Repair status: unresolved faults remain.**  
**Next challenge: full teardown and reassembly — planned, not started.**

## Project overview

I began with an old laptop that I thought was dead. After obtaining an AC adapter, it booted into Windows 7. I wanted to understand the hardware, investigate its faults and learn how to verify the results of my own work. This was an independent, hands-on learning project on a spare physical laptop, not a professional repair job.

I completed a partial disassembly, identified and inspected components, reinstalled the hardware and successfully booted Windows again. I then investigated storage, wireless networking, firmware, memory and system performance using built-in tools.

**Key results:** BIOS F2 Start-up Test passed; Windows booted after reassembly; both RAM modules were recognized; Windows Memory Diagnostic detected no errors (Event ID 1101); all four USB ports, keyboard, touchpad and speakers worked. HDD reliability, battery detection, BIOS Recovery (500), Wi-Fi activation and clock retention remain unresolved.

## System inventory

| Component | Observed configuration |
| --- | --- |
| Laptop | HP ProBook 4510s |
| Operating system | Windows 7 Professional SP1, 32-bit |
| CPU | Intel Core 2 Duo T6570, 2.10 GHz |
| Graphics | ATI Mobility Radeon HD 4300 Series |
| RAM | 2 × 2 GB DDR2-800 SO-DIMM (ADATA and Kingston) |
| Storage | Fujitsu MJA2250BH G2, 250 GB SATA mechanical HDD |
| Optical drive | TSSTcorp CDDVDW TS-L633M |
| Wireless | Intel WiFi Link 5100 AGN |
| Ethernet | Marvell Yukon 88E8072 PCI-E Gigabit Ethernet |
| Bluetooth | HP Bluetooth Module |
| Webcam | HP Webcam [2 MP Fixed] |
| Chipset | Mobile Intel 4 Series / Intel ICH9 |
| BIOS | HP 68PZI F.06, 15 June 2009 |
| Power / clock | Removable HP Li-ion battery; CR2032 RTC cell identified |

## Investigation timeline

| Session | Work performed |
| --- | --- |
| 14 November | AC startup, battery reseat and power reset, hardware inventory, WMIC, read-only CHKDSK, BIOS inspection and successful F2 Start-up Test. |
| 21 November | F4 comprehensive HDD test stopped at 20%; WMI SMART failure-prediction query; historical Disk Event ID 7 investigated. |
| 22 November | Physical hardware access; cooling system, keyboard ribbon, RAM, HDD, connectors and HDD bay inspected; unidentified loose spring found. |
| 29 November | WLAN/BT connections and RTC cell inspected; RAM and HDD reinstalled; keyboard, palmrest and other removed parts reassembled; successful Windows boot. |
| 8 December | Repeated F4 HDD test stall at 20%; Event Viewer and network adapter/driver checks; IP and WLAN command-line diagnostics; Mobility Center wireless control investigated. |
| 9 December | Windows network troubleshooting, BIOS wireless settings, services and power management; Device Manager inventory, DirectX and performance diagnostics, physical function tests, two-pass memory test, RTC check and project closure. |

## 1. Initial power and firmware diagnostics

- Connected the newly obtained AC adapter and confirmed Windows startup.
- Reseated the main battery and performed a power reset. Windows continued to report "No battery is detected"; the battery and charging circuitry were not isolated as the cause.
- Reviewed the Microsoft AC Adapter, Microsoft ACPI-Compliant Control Method Battery and Microsoft Composite Battery entries in Device Manager. Device enumeration does not prove that the physical battery is healthy.
- Identified firmware and system information using `msinfo32` and BIOS menus.
- HP System Diagnostics **F2 Start-up Test: PASS**.
- Recorded the recurring BIOS Recovery (500) warning and an earlier incompatible StarForce driver warning. No firmware flash was attempted.

## 2. Storage investigation — when diagnostic results disagree

The disk was detected and Windows booted, but several checks raised concerns. I compared results instead of interpreting any single positive result as proof of hardware health.

| Check | Observed result | Interpretation |
| --- | --- | --- |
| `wmic diskdrive get model,status` | Fujitsu MJA2250BH G2 ATA Device; OK | Limited reported status, not a comprehensive hardware test. |
| `chkdsk C:` | Read-only check completed; no file-system problems; 0 KB bad sectors reported | No file-system issue found by this check; not a full surface scan. |
| WMI SMART failure prediction | PredictFailure = FALSE; Reason = 0 | No failure predicted by this query; does not rule out disk problems. |
| HP F4 comprehensive HDD test | Repeatedly stalled at 20%; manually stopped | INCONCLUSIVE. No pass/fail result. Quick-test final result not captured. |
| Event Viewer, Windows Logs > System | Disk, Event ID 7 | Historical bad-block error. System clock was unreliable, so the recorded date cannot establish the true event date. |

Recorded Event ID 7 message:

> The device, \Device\Harddisk0\DR0, has a bad block.

**Conclusion:** HDD reliability remains a concern. I did not establish a definitive failure mechanism or claim a successful repair. No further stress tests or component replacement were performed.

**Learning:** A clean file-system check and a positive status indicator do not cancel out a historical disk error or an incomplete hardware diagnostic.

## 3. Physical hardware inspection and reassembly

With power disconnected, I accessed the laptop's internal components and documented their location, connections and purpose.

- Removed the keyboard, HDD, both memory modules and optical drive during the partial teardown.
- Inspected the keyboard ribbon and ZIF connector, RAM slots and contacts, SATA connector and HDD caddy, accessible motherboard components and internal wiring.
- Identified the cooling fan, ventilation fins and fan connection. The fan was dusty but rotated freely by hand. Sustained cooling performance was not tested.
- Identified the Wi-Fi card and MAIN/AUX antenna connections, Bluetooth module and internal connectors, and the CR2032 RTC cell.
- Found an unidentified loose spring in the HDD bay. Its original location and significance were not confirmed.
- Reinstalled the two RAM modules, HDD, optical drive, keyboard and removed covers. Checked the resulting boot and physical functions rather than assuming reassembly had succeeded.

**Result:** Windows booted successfully after reassembly, despite the recurring BIOS Recovery warning. Exact screw placement and long-term reliability were not independently verified.

## 4. Wireless networking investigation

**Problem:** Windows recognized the wireless adapter but the wireless radio remained off.

I investigated multiple layers of the problem: physical connections, device detection, driver capabilities, Windows configuration, services and firmware.

| Tool / action | Observed result |
| --- | --- |
| Device Manager | Intel WiFi Link 5100 AGN and Marvell Ethernet adapter detected; no visible warning icons in the reviewed entries. |
| `ipconfig /all` | Physical network adapters had DHCP enabled; media disconnected. |
| `netsh wlan show interfaces` | Intel wireless interface detected; disconnected. |
| `netsh wlan show drivers` | Driver version 13.1.1.1, dated 13 January 2010. Driver and wireless capabilities enumerated. |
| `netsh wlan show networks` | Windows reported that the WLAN interface was powered down and could not perform the requested operation. |
| Windows Mobility Center | Wireless off; attempting to enable it did not resolve the issue. |
| Windows Network Troubleshooter | Wireless capability is turned off — not fixed. Ethernet cable was unplugged; cable damage was not established. |
| `ncpa.cpl` | Wireless connection not connected, rather than disabled. |
| Adapter Advanced and Power Management | Inspected driver settings; unchecked the option allowing Windows to turn off the adapter to save power. Wireless still did not enable. |
| BIOS (F10), Built-In Device Options | Wireless Button State and Embedded WLAN enabled; LAN/WLAN Switching disabled. |
| `services.msc` | Verified WLAN AutoConfig was already running and set to Automatic. I did not start or restart the service. |
| Start menu and `appwiz.cpl` | HP Wireless Assistant / HP Connection Manager not found in inspected locations. |

**Outcome:** UNRESOLVED. The radio remained off; the root cause was not confirmed. No Wi-Fi or Ethernet connectivity was verified.

**Learning:** A detected adapter, installed driver, running service and enabled BIOS configuration do not necessarily mean the wireless radio is operational. Troubleshooting requires checking the evidence at each layer.

## 5. Windows hardware and performance diagnostics

I used Device Manager, DirectX Diagnostic Tool, Task Manager and Resource Monitor to inspect the system after reassembly.

### Device inventory and DirectX

- Graphics, sound, input devices, Bluetooth, webcam, storage interfaces, USB controllers and system devices were enumerated. No yellow warning icons were visible in the reviewed Device Manager entries.
- Identified six Intel ICH9 USB Universal Host Controllers, two USB2 Enhanced controllers and eight USB Root Hubs.
- Identified ACPI thermal zones, embedded controller, PCIe root ports, DRAM controller, CMOS/RTC and HP Mobile Data Protection Sensor.
- `dxdiag` Display: ATI Mobility Radeon HD 4300 Series; 1280 × 720, 60 Hz; approximate total graphics memory 1769 MB (not dedicated VRAM); driver 8.632.1.2000, dated 18 August 2009. DirectDraw, Direct3D and AGP texture acceleration enabled. No problems found.
- `dxdiag` Sound and Input reported no problems; keyboard and mouse were detected. Physical checks were performed separately.

### Resource monitoring

| Measurement | Observed result |
| --- | --- |
| CPU activity | Both CPU cores active; 1% in Task Manager and 5% in Resource Monitor |
| Processes | 58 in Task Manager snapshot |
| Installed RAM | 4096 MB |
| Usable RAM | 3036 MB |
| Hardware reserved | 1060 MB |
| Memory utilization | 30–32% |
| Disk active time | 0–1% |
| Network utilization | 0% |
| Hard faults/sec | 0 in the captured Resource Monitor snapshot |

These values are point-in-time observations, not a benchmark, stress test or proof of hardware health. Resource Monitor hard faults are not physical RAM errors.

## 6. Memory verification — all 4 GB showed up

After reinstalling both 2 GB RAM modules, Resource Monitor confirmed the full 4096 MB installed memory.

I ran `mdsched.exe`, restarted the laptop and completed the two-pass Windows Memory Diagnostic. After Windows restarted, I checked Event Viewer to verify the result independently of the notification.

| Evidence | Result |
| --- | --- |
| Source | MemoryDiagnostics-Results |
| Log | System |
| Event ID | 1101 |
| Level | Information |
| Diagnostic outcome | PASS — no errors detected in the executed test |

Recorded event message:

> The Windows Memory Diagnostic tested the computer's memory and detected no errors.

The event timestamp is unreliable because the system clock was incorrect. The successful memory diagnostic and full capacity recognition verify the reinstallation within the scope of these checks.

## 7. RTC and clock retention

The initial Windows date showed 1980-01-01. I used `timedate.cpl` to set the date and time to 9 December 2026, 22:15. After restart, the displayed date was retained but the time was 02:18.

**Result:** FAIL for correct time retention under the observed restart conditions. The RTC cell or clock circuitry is suspected, but the cell voltage and full power isolation were not independently confirmed. No replacement was performed. A connection to BIOS Recovery (500) was not established.

## 8. Post-reassembly functional verification

| Component or function | Verified outcome |
| --- | --- |
| Windows startup and built-in display | PASS — Windows booted and displayed an image |
| RAM | PASS — 4 GB detected; Windows Memory Diagnostic, Event ID 1101, no errors |
| Keyboard | PASS — physically checked |
| Touchpad and both buttons | PASS — physically checked |
| Speakers | PASS — sound confirmed |
| USB ports | PASS — 4/4 basic function; transfer speed and integrity not tested |
| Optical drive | Eject mechanism verified; disc reading/writing not tested |
| GPU | Detected; basic display and DirectX checks completed; no load test |
| Webcam / Bluetooth | Detected only; camera capture and pairing not tested |
| Ethernet | Detected only; no cable/link or connectivity test |
| HDMI / VGA | Not tested by choice |
| Wi-Fi | Unresolved; radio remains off |
| Sustained thermal performance | Not tested |

## 9. Final unresolved findings

| Finding | Disposition |
| --- | --- |
| Main battery | Detection issue unresolved after reseat and power reset |
| HDD | Repeated comprehensive-test stalls and historical Disk Event ID 7; reliability concern |
| BIOS Recovery (500) | Recurring warning, cause unconfirmed |
| RTC | Incorrect time after restart, cause unconfirmed |
| Wi-Fi | Radio remains off, cause unconfirmed |
| Mechanical | Loose spring origin and exact screw placement unverified |
| Cooling | Dust observed; no sustained thermal-load test |

I closed the diagnostic learning project because its objectives were achieved, not because every fault was fixed.

## 10. Tools and skills demonstrated

| Tool / method | Purpose |
| --- | --- |
| HP BIOS / F2 / F4 | Firmware configuration, startup and storage diagnostics |
| `msinfo32` | System and firmware inventory |
| `wmic diskdrive get model,status`, WMI SMART query, `chkdsk C:` | Storage status and file-system checks |
| `eventvwr.msc` | System log analysis, Disk Event 7 and memory Event 1101 |
| `devmgmt.msc` | Hardware and driver inventory |
| `ipconfig /all`, `netsh wlan show interfaces`, `netsh wlan show drivers`, `netsh wlan show networks` | Network configuration, driver capabilities and wireless state |
| Windows Mobility Center, Network Troubleshooter, `ncpa.cpl` | Wireless and adapter troubleshooting |
| `services.msc`, `appwiz.cpl` | Service status and installed software checks |
| `dxdiag` | Graphics, audio and input diagnostics |
| Task Manager, Resource Monitor | CPU, memory, disk and network observation |
| `mdsched.exe` | Memory error diagnostic |
| `timedate.cpl` | Date and time configuration |
| Physical inspection and functional testing | Component identification, safe reassembly and verification |

## 11. Lessons learned

- Record the original symptom, check plausible causes systematically and verify changes instead of assuming they work.
- Compare diagnostic results from different tools; understand what each test actually measures.
- Use Event Viewer to corroborate a result. Distinguish reliable log contents from unreliable timestamps.
- Distinguish detected hardware from tested functionality and an observed symptom from a proven root cause.
- Confirm successful hardware reinstallation through boot, capacity recognition, diagnostic tests and physical function checks.
- Document unresolved and untested items as carefully as successful results.

## 12. Next challenge

**HP Full Teardown & Reassembly — PLANNED, NOT STARTED**

My next hardware challenge is to disassemble the laptop further into its serviceable components, identify their roles and connections, document their placement and rebuild it using my knowledge and notebook. I will record the actual power-on outcome rather than assume it will boot.

One successful reassembly down. One potentially disastrous full teardown to go. 😂

The next main lab project remains Acer Aspire 5732Z — Linux & Server Administration.

## Evidence and privacy

This public case study is based on the private final diagnostic report (14 November–9 December 2026), notebook Observations 001–071 and Additional Note 014, session records and photographic evidence. The memory result is documented in Observation 069, RTC in Observation 070 and project closure in Observation 071. A full website/evidence audit is separate from the diagnostic project and is not claimed complete here.

The original photos, detailed private notebook and sensitive hardware identifiers remain in the private evidence archive. This README records the verified technical findings and exact diagnostic messages without exposing previous-owner personal data. Windows 7 is kept offline; no important data should be stored on the suspect HDD.
