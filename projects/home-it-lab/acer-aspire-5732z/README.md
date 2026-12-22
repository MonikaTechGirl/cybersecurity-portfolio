# Acer Aspire 5732Z — Hardware Diagnostics, SSD Upgrade and Debian

> Personal Home IT Lab · Project 02 · Sessions 01–05 · 18–22 December 2026  
> Status: Hardware and Debian setup completed on 22 December 2026. Ready for local Linux practice.

## Objective

Before replacing hardware or installing Linux, I wanted to establish what the existing Windows system could tell me about the laptop's performance, storage and memory.

The device is an Acer Aspire 5732Z with an Intel Pentium P6200, 4 GB DDR3 memory and originally a 500 GB Hitachi 5400 RPM hard disk.

## What I checked

| Observation | Check | Verified result |
| --- | --- | --- |
| 001 | Task Manager and Resource Monitor baseline | Disk activity briefly reached 100% while Windows background services were active. A later snapshot was lower. This was not treated as proof of hardware failure. |
| 002 | Basic HDD status with WMIC | Hitachi HTS547550A9E384 reported `OK`. This is a limited status query, not a complete drive test. |
| 003 | SMART failure prediction | `PredictFailure FALSE`; `Reason 0`. No failure was predicted by this Windows query. |
| 004 | Read-only CHKDSK | Completed without file-system problems and reported 0 KB in bad sectors. I did not use `/f` or `/r`. |
| 005 | Windows System log review | Historical Disk 1 / volume D: warnings were found. Old disk numbers and drive letters were not enough to attribute them to the current Disk 0. |
| 006 | CrystalDiskInfo SMART attributes | Health: Good; temperature: 41 °C. Reallocated, pending, uncorrectable and CRC error raw values were zero. |
| 007 | Windows Memory Diagnostic | Event Viewer IDs 1101 and 1201 both reported that the memory was tested and no errors were detected. |

## Selected evidence

### Performance baseline

![Task Manager showing high disk activity while Windows background services were active](evidence/task-manager-disk-activity.jpg)

The first snapshot showed heavy disk use, led by Windows background work including Microsoft Defender. Because this was only a snapshot, I recorded it as a performance observation rather than diagnosing a failed drive.

### Current disk layout

![Disk Management showing the current Hitachi drive as Disk 0](evidence/disk-management.jpg)

Disk Management showed the current 465.76 GB drive as Disk 0. Historical records referring to Disk 1 or volume D: could not safely be mapped to this current drive from the identifiers alone.

### Memory test and verification

![Windows Memory Diagnostic running pass 1 of 2](evidence/memory-diagnostic-running.jpg)

![Event Viewer result for MemoryDiagnostics-Results Event ID 1101](evidence/memory-event-1101.jpg)

![Event Viewer result for MemoryDiagnostics-Results Event ID 1201](evidence/memory-event-1201.jpg)

The diagnostic restarted the laptop and completed two passes. I verified the result in Event Viewer rather than relying only on the absence of an on-screen error.

## Diagnostic reasoning

- A passing status query answers only the question that tool checks.
- High disk activity can be caused by background work and does not by itself prove physical failure.
- Historical event-log identifiers must not be assumed to describe the current hardware.
- A negative search is stronger when a positive control confirms that the same method can retrieve a known matching record.
- Results were compared across WMIC, SMART data, CHKDSK, Event Viewer, Disk Management and Windows Memory Diagnostic.

## Conclusion

Within the scope of these checks, I found no evidence of RAM errors, file-system corruption or SMART failure on the current HDD.

The laptop is still slow, and the 5400 RPM hard disk is the likely performance bottleneck. The planned SSD is therefore documented as a performance upgrade, not as a repair for a confirmed failed drive.

## Session 02 — CPU temperature and Debian USB (19 December 2026)

- **Observation 008:** Core Temp showed 49/46 °C at low load. At one snapshot with both cores at 100%, temperatures were 65/63 °C and the CPU ran at about 2.13 GHz. The recorded maxima were 65/64 °C. A later snapshot was 50/47 °C. This was a short check. Sustained temperatures and fan operation were not independently verified.
- **Firmware access:** F2 requested a setup password. The F12 one-time boot menu was available and listed the installer USB as USB HDD: MIMOBOT.
- **Installer verification:** Rufus ISO Image mode failed with an invalid cluster size error. DD Image mode completed on the 2 GB USB. The Acer then reached the Debian 13 installer menu in BIOS mode. I stopped at the menu with the original HDD still installed.

## Session 03 — SSD upgrade and Debian installation (21 December 2026)

**Goal:** Replace the existing mechanical drive, verify the replacement independently of the USB installer, then install Debian and confirm a successful first boot on the Acer.

| Observation | Action and result |
| --- | --- |
| 009 — Physical SSD replacement | I removed the original Hitachi HDD, transferred the original metal mounting rails to the WD Green 240 GB 2.5-inch SATA SSD and secured it in the drive bay. The rails did not initially sit flush; I checked the seating and alignment rather than using the screws to force them into place. |
| 010 — Firmware detection | Before starting the Debian installer, I entered the F12 Boot Manager and found the WD Green model listed. A subsequent boot attempt displayed “No bootable device.” The firmware could see the SSD, but it did not yet have a bootable operating system. |
| 011 — Installer disk verification and partitioning | I started the Debian 13 amd64 USB in legacy BIOS mode. The installer identified the WD SSD as `/dev/sda` (240.1 GB) and the installer USB as `/dev/sdb` (2.0 GB). I used guided partitioning only on the SSD, reviewed the proposed changes, then confirmed a 236.1 GB ext4 root partition and 3.9 GB swap. The installer displayed ext4 creation on `/dev/sda`, not the USB. |
| 012 — Installation and first boot | I selected English and a Danish keyboard, configured Wi‑Fi and used a regular user account with administrative access through `sudo` rather than setting a root password. After package installation, I selected the whole SSD (`/dev/sda`) for GRUB. The installer reported completion. On reboot I saw GRUB, startup service messages, the Debian 13 login, and the Debian GNU/Linux 13 (trixie) welcome screen after signing in. |

### Selected evidence — Session 03

- ![Original HDD seated in the Acer drive bay](evidence/session-03-original-hdd.jpg)
- ![Original HDD removed, with its SATA connector visible](evidence/session-03-hdd-removed.jpg)
- ![WD Green 240 GB SSD secured in the original drive bay](evidence/session-03-ssd-installed.jpg)
- ![Acer F12 Boot Manager listing the replacement SSD](evidence/session-03-ssd-detected.jpg)
- ![Debian partitioning summary for the 240.1 GB SSD](evidence/session-03-partition-plan.jpg)
- ![Debian GNU/Linux 13 welcome screen after first boot](evidence/session-03-debian-first-boot.jpg)

**Status:** SSD replacement, installation and boot to the graphical session verified. This is a learning project and a performance upgrade, not a repair for a confirmed drive failure. No before-and-after performance benchmark, post-install networking check or extended stability test was performed during this session.

## Session 04 — Debian checks and authentication logs (21 December 2026)

Debian practice 01 · I checked the installation and used my own terminal activity to interpret the logs.

### 013 — Debian and kernel

I checked /etc/os-release and uname -r. The Acer runs Debian GNU/Linux 13.8 (trixie) with kernel 6.12.122+deb13-amd64 and the GNOME desktop.

### 014 — Processor and memory

lscpu identified an Intel Pentium P6200 at 2.13 GHz with two cores and two threads. Linux reported VMX unsupported and flagged MDS as vulnerable. The microcode question remains open. With free -h I saw 1.3 GiB used and 2.2 GiB available out of 3.5 GiB. Swap use was zero.

### 015 — Where Debian runs

lsblk identified the WD Green WDS240G2G0A-00JH30 as /dev/sda (223.6 GiB, ROTA 0). The root partition was /dev/sda1 and swap was /dev/sda5 (3.7 GiB). df -h / showed 5.0 GiB used and 200 GiB available on the 216 GiB filesystem (3% used).

### 016 — Current state and earlier errors

systemctl --failed returned zero failed system units. The journal still contained earlier errors. I saw four entries with journalctl -p err -b --no-pager. My account belonged to sudo but neither adm nor systemd-journal. Running the query with sudo also showed ALSA rules and a GNOME Keyring message alongside PipeWire video and GNOME startup errors. Their impact remains unverified.

### 017 — Tracing my own sudo attempts

I thought the terminal had frozen when the password prompt showed no characters. I compared the boot error log with sudo journalctl -b _COMM=sudo --no-pager. The errors at 23:13:06 and 23:15:15 matched interrupted prompts. At 23:16:25 a root session opened and closed for my journal query. At 23:22:06 the follow-up query opened another session. Two messages per interruption made four error lines. Counting lines alone would have overstated the number of attempts.

### Selected evidence — Session 04

![GNOME System Monitor during the first Debian session](evidence/session-04-resources.jpg)

![WD Green SSD and partition sizes reported by lsblk](evidence/session-04-storage.jpg)

![No failed system units at the time of the check](evidence/session-04-services.jpg)

## Session 05 — Debian verification (22 December 2026)

### 018 — SSD self-test

SMART reported PASSED. The first test log was empty, so I checked again. The short self-test then showed Completed without error. I recorded raw values of 49 for attributes 5 and 170 for future comparison.

### 019 — Weekly TRIM

The weekly fstrim timer was enabled and waiting. A manual run trimmed 210.3 GiB. This figure describes the ranges reported to the SSD, not space recovered.

### 020 — Debian updates

I upgraded six WebKitGTK and JavaScriptCore packages. The follow-up check listed no pending upgrades.

### 021 — CPU protection

The boot log confirmed a microcode update from 0x2 to 0x7. Linux still reported MDS as vulnerable with SMT disabled. MMIO stale data status remained unknown.

### 022 — USB mouse

A brief disconnect and automatic reconnection matched the USB mouse. It worked afterwards. The cause remains unclear.

### 023 — Speaker test

Debian detected the ALC272X audio device. The stereo test completed, but I heard crackling instead of speech. I deferred the speaker issue.

### 024 — Wi-Fi and DNS

The gateway and an external IP each answered all four pings. Average round-trip times were 8.099 ms and 27.296 ms respectively. The name lookup returned six unique IPv4 addresses. Ethernet was untested.

### 025 — Battery wear

The battery showed 97% charge but retained only 30% of its design capacity (14.256 of 47.52 Wh). I plan to keep the charger nearby.

### 026 — Listening services

I checked the firewall rules and listening sockets. CUPS was listening on TCP 631 on loopback only. I also identified Avahi and DHCPv6 sockets.

### 027 — Firewall setup

I enabled UFW at startup and verified the active defaults. Incoming connections are denied by default and outgoing connections are allowed. Logging was set to low.

### 028 — Final system check

The CPU cores measured 49 °C and 44 °C. These were spot readings. At the final check, systemctl --failed listed zero failed system units. Earlier journal errors remain documented.

### Selected evidence — Session 05

![The SSD short self-test completed without error.](evidence/session-05-smart.jpg)

![UFW status and default traffic policies.](evidence/session-05-firewall.jpg)

![CPU temperatures and the final systemd check.](evidence/session-05-health.jpg)

### Project 02 outcome

The Acer is ready for local Debian practice. I kept the original HDD as a fallback. Battery wear, unreliable audio and incomplete CPU protection remain documented. I did not run a sustained cooling test or a controlled speed comparison.

## Privacy and evidence limits

The public images are selected, privacy-safe copies. The computer name and drive serial number are not published. Original photographs and the detailed private session record remain outside this public repository.

## Skills practised

Windows diagnostics, Task Manager, Resource Monitor, Command Prompt, WMIC, CHKDSK, Event Viewer, Disk Management, Linux administration, journal filtering, event correlation, SMART interpretation, evidence validation and technical documentation.
