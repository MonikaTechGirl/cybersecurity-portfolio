# Home IT Lab — HP ProBook 4510s Diagnostics and Hardware Investigation

**Sessions:** 14, 21, 22 and 29 November; 8 and 9 December 2026  
**Environment:** Spare physical laptop; non-production personal learning lab  
**Status:** Diagnostic learning project completed; reassembly and basic functions verified; unresolved faults remain.

## 60-second summary

- **Problem:** Investigate an unused laptop and assess its basic operation.
- **My work:** Performed firmware and Windows diagnostics, hardware inspection, disassembly and reassembly.
- **Outcome:** Windows booted after reassembly; 4 GB RAM, memory diagnostic and all four USB ports verified, along with keyboard, touchpad, speakers and DVD eject. Battery, BIOS, drive and Wi-Fi findings remain unresolved.
- **Next step:** Close the diagnostic learning project; next main lab project: Acer Aspire 5732Z Linux & Server Administration.

## Objective
Learn practical laptop hardware inspection, Windows diagnostics and systematic troubleshooting without replacing parts or accessing previous-owner data.

## System inventory
HP ProBook 4510s, Intel Core 2 Duo T6570, 4 GB RAM, 250 GB SATA mechanical HDD, Windows 7 Professional SP1 (32-bit).

## Work performed and findings
- **14 November:** Powered on using an AC adapter and confirmed Windows boot. Identified the installed battery, but Windows displayed "No battery is detected" after reseating. Incorrect system date and BIOS Recovery (500) were recorded.
- **21 November:** Started the built-in comprehensive F4 HDD test. Manually aborted it at 20% after no displayed progress for at least 10 minutes; neither pass nor fail was recorded. A read-only SMART failure-prediction query reported FALSE / Reason 0. Windows Event Viewer showed Disk Event ID 7, indicating a recorded bad-block error. These results do not prove the disk is healthy.
- **22 November:** Accessed and inspected internal components with power disconnected. Removed the keyboard, HDD and two RAM modules; examined cooling, connectors and component placement. An unidentified loose spring was found.
- **29 November:** Reseated both RAM modules, reinstalled the HDD, inspected Wi-Fi antenna and Bluetooth connections, and reassembled the laptop. The BIOS Recovery (500) message recurred, but Windows boot was confirmed.


### 9 December — Post-reassembly diagnostics and functional verification

- **Wireless:** Windows detected the Intel WiFi Link 5100 AGN and its driver. Network Connections showed the adapter as not connected rather than disabled. WLAN scanning reported that the interface was powered down, and Windows Mobility Center could not turn wireless on. The BIOS wireless button and embedded WLAN settings were enabled; LAN/WLAN switching was disabled. WLAN AutoConfig was started and set to Automatic. The adapter's power-management settings were inspected; no successful wireless enable was confirmed. HP Wireless Assistant and HP Connection Manager were not found in the installed-programs list. Wireless investigation was stopped within the learning scope; the root cause remains undetermined.
- **Device inventory:** Reviewed Device Manager, including graphics, audio, Bluetooth, webcam, input, USB, storage and system controllers. No warning icons were visible in the reviewed entries. Identified the ATI Mobility Radeon HD 4300 Series, HP Bluetooth Module, HP Webcam [2 MP Fixed] and Intel ICH9 USB controllers. Device detection alone does not establish full functional health.
- **DirectX Diagnostic Tool (dxdiag):** Display, Sound and Input reported no problems found. Display mode was 1280 × 720 at 60 Hz. The reported approximate total graphics memory was 1769 MB, not necessarily dedicated VRAM.
- **Performance:** Task Manager and Resource Monitor showed 4096 MB installed RAM, 3036 MB usable by Windows and 1060 MB hardware reserved. Both CPU cores were visible, CPU utilization was 1–5%, memory utilization was 30–32%, and disk active time was 0–1% in the captured snapshots. These are point-in-time observations, not stress tests or proof of disk health.
- **RAM reinstallation:** The two previously removed modules were reinstalled and the full 4 GB was recognized after reassembly. Windows Memory Diagnostic (mdsched.exe) completed two passes and reported no errors. Event Viewer, System log, source MemoryDiagnostics-Results, Event ID 1101 confirms the result. The event timestamp is unreliable because the system clock was incorrect.

## Post-reassembly verification

| Component or function | Result |
| --- | --- |
| Windows startup | PASS — booted successfully |
| RAM reinstallation and detection | PASS — 4 GB recognized; Windows Memory Diagnostic detected no errors (Event ID 1101) |
| Keyboard | PASS — user-confirmed operation |
| Touchpad and both buttons | PASS — user-confirmed operation |
| Speakers | PASS — user-confirmed audio output |
| USB ports | PASS — all four ports functionally tested by the user |
| Optical drive | PASS — tray eject verified; disc reading/writing not tested |
| Graphics, webcam and Bluetooth | Detected; graphics diagnostics reported no problems; camera capture and Bluetooth pairing not tested |
| HDMI / VGA | Not tested |
| Wi-Fi | Unresolved — wireless radio remains off |
| Ethernet | Adapter detected; cable disconnected; connectivity not tested |

**RTC retention check:** The date/time was set to 9 December 2026, 22:15. After restart the screenshot showed the same date but 02:18. Correct time retention failed under the observed restart conditions. Full power isolation was not independently confirmed; RTC cell voltage was not measured and the cause remains unconfirmed.

The HDD health, battery detection, BIOS Recovery (500), incorrect clock, Wi-Fi and unidentified loose spring remain unresolved. The repeated HDD self-test stall at 20% and historical Disk Event ID 7 support further investigation if needed; they do not establish the precise root cause. No component replacement or full repair is claimed. The exact screw placement and sustained cooling performance were not independently verified. The diagnostic learning objective is completed; full teardown is a separate optional project, not started. The next main lab project is Acer Aspire 5732Z Linux & Server Administration.

## Safety and evidence handling
The legacy operating system is kept out of normal internet use. Previous-owner personal files and credentials were not accessed for the project. Original photographs, hardware identifiers and private reports remain in the private evidence archive; only this sanitized technical summary is included.

## Skills demonstrated
Hardware identification, safe disassembly/reassembly, firmware diagnostics, Windows Event Viewer, basic storage-health investigation, Windows network diagnostics, Device Manager hardware inventory, DirectX diagnostics, resource monitoring, functional verification and documenting observed versus unverified results.
