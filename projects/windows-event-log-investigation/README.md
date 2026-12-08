# Windows Event Viewer — Sleep, Wake and Logon Investigation

**Date:** 3 December 2026  
**Environment:** Personal Windows computer  
**Status:** Investigation in progress; source of the unexpected sound not established.

## 60-second summary

- **Problem:** Investigate an unexpected sound associated with Windows use and sleep/wake activity.
- **My work:** Reviewed System and Security logs, event IDs and timestamps.
- **Outcome:** System events supported a sleep/wake sequence; the sound source and any compromise were not established.
- **Next step:** Correlate additional records and reproduce the sound under controlled conditions.

## Objective
Investigate an unexpected sound associated with computer use or a sleep/wake/unlock sequence, and distinguish routine system events from potential security indicators.

## Tools and approach
Windows Event Viewer, System and Security logs, event IDs, logon types, event details/XML and timestamp correlation.

## Recorded findings

| Log / provider | Event ID | Finding |
| --- | --- | --- |
| System / Kernel-Power | 42 | Sleep sequence recorded. |
| System / Power-Troubleshooter | 1 | Return from a low-power state; wake source reported as a USB host controller. |
| System / Netwtw10 | 6062 | A wireless-driver warning appeared immediately after wake. |
| Security | 4624 | A Type 7 workstation unlock was recorded in the prior conversation notes; original event details were not available in the reference report. |

The first three entries are identified as screenshot-verified in the saved investigation report. The unlock entry is a conversation note, not independently verified from the original screenshot here.

## Interpretation
The System log supports a sleep/wake sequence. A USB controller identified as a wake source does not establish which attached device caused the wake or the source of the sound. A driver warning is not evidence of compromise. A single logon event is also insufficient to establish unauthorized access.

## Next verification steps
Correlate relevant security and system records, identify the wake trigger, and reproduce the sound under controlled conditions. These steps remain pending.

## Skills demonstrated
Windows log filtering, event correlation, distinction between audit outcomes and severity, interpreting logon types, and communicating uncertainty.

## Evidence
Sanitized summary of the saved 3 December investigation report. Account identifiers, device identifiers, exact timestamps and raw screenshots are not included.
