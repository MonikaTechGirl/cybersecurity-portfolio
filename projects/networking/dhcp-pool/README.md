# IBM SkillsBuild — Customer Network Troubleshooting

**Date:** 3 December 2026  
**Environment:** Guided training simulation  
**Status:** DHCP configuration change recorded; all-device connectivity not independently verified.

## 60-second summary

- **Problem:** Some simulated customer devices could not obtain connectivity.
- **My work:** Used fault isolation to identify a likely DHCP pool limitation and expanded the pool in a guided router exercise.
- **Outcome:** Configuration change recorded; all-device connectivity not independently verified.
- **Next step:** Reconnect affected devices and verify their IP configuration and connectivity.

## Objective
Investigate intermittent connectivity affecting several customer devices and practice router configuration and customer communication.

## Diagnostic reasoning
Some devices could connect while others could not, and the affected devices alternated. This suggested that the internet connection and individual devices were not the most likely primary cause. The working diagnosis was an insufficient DHCP address pool on the customer router.

## Actions performed
The training-session notes record accessing the simulated ASUS ZenWiFi AX router, opening LAN > DHCP Server, expanding the available address range and applying the change. The workflow included warning the customer about possible service interruption before rebooting.

## Verification and limitations
The final DHCP range and successful configuration change were recorded in the earlier session review. The original pool endpoint and individual connectivity results for every device were not established in that review. The appropriate final verification is to reconnect the affected devices, confirm their assigned IP configurations and test connectivity before closing the case.

## Skills demonstrated
Logical fault isolation, DHCP pool configuration, router administration, troubleshooting multiple devices, and professional customer communication.

## Evidence
Summary based on the learner's recorded conclusions and prior exercise notes. Original training screenshots remain private; the full course exercise has not been reproduced.
