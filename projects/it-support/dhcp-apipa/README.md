# Ticket 001 — DHCP and APIPA Troubleshooting

**Date:** 30 November 2026  
**Environment:** SysDesks simulated help desk, Windows  
**Status:** Platform ticket completed; DHCP configuration restored. End-to-end connectivity not independently verified.

## 60-second summary

- **Problem:** A simulated Windows workstation had an APIPA address and missing gateway/DNS configuration.
- **My work:** Inspected the IP configuration, released the address, renewed the DHCP lease and rechecked settings.
- **Outcome:** A valid private IPv4 lease, gateway and DNS settings were recorded; internet access was not tested.
- **Next step:** Test gateway reachability, DNS and internet connectivity.

## Objective
Diagnose a workstation that failed to obtain an IPv4 configuration and restore a DHCP lease.

## Evidence and diagnosis
- Initial IPv4 address was in the 169.254.x.x APIPA range.
- DHCP was enabled, but the default gateway and DNS servers were missing.
- The underlying cause of the original DHCP failure was not established.

## Actions performed

| Command | Observed result |
| --- | --- |
| `ipconfig /all` | Identified APIPA and incomplete network configuration. |
| `ipconfig /release` | Released the address; subsequent output displayed 0.0.0.0. |
| `ipconfig /renew` | Successfully obtained a DHCP lease. |
| `ipconfig /all` | Confirmed a private IPv4 address, subnet mask, default gateway and DNS servers. |

## Verification
A valid private IPv4 configuration and a 24-hour lease were recorded. Actual gateway reachability, DNS resolution and internet connectivity were not independently tested. These would be the next checks in a production support scenario.

## Skills demonstrated
Windows Command Prompt, TCP/IP configuration, APIPA diagnosis, DHCP lease renewal, and evidence-based support documentation.

## Evidence
Private training handbook and original exercise records. Internal addresses have been omitted from this portfolio version.
