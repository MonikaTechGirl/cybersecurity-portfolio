# Acer Aspire 5732Z — Windows Hardware Baseline

> Personal Home IT Lab · Project 02 · Session 01 · 18 December 2026  
> Status: Session complete; wider Acer project remains in progress.

## Objective

Before replacing hardware or installing Linux, I wanted to establish what the existing Windows system could tell me about the laptop's performance, storage and memory.

The device is an Acer Aspire 5732Z with an Intel Pentium P6200, 4 GB DDR3 memory and a 500 GB Hitachi 5400 RPM hard disk.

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

## Next step

Replace the existing HDD with the WD Green 240 GB 2.5-inch SATA SSD. Boot the verified Debian 13.8 amd64 netinst USB and confirm the installer detects the SSD before installation.

## Privacy and evidence limits

The public images are selected, privacy-safe copies. The computer name and drive serial number are not published. Original photographs and the detailed private session record remain outside this public repository.

## Skills practised

Windows diagnostics, Task Manager, Resource Monitor, Command Prompt, WMIC, CHKDSK, Event Viewer, Disk Management, SMART interpretation, evidence validation and technical documentation.
