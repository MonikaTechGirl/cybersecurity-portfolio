# Ticket 004 — Hidden SSID Troubleshooting

**Environment:** SysDesks simulated help desk  
**Date:** December 6, 2026  
**Priority:** P3 – Moderate  
**Status:** Resolved; requester confirmed functionality.

## 60-second summary

- **Problem:** A simulated requester could not see the required warehouse Wi-Fi network.
- **My work:** Diagnosed a hidden SSID and manually configured the wireless profile.
- **Outcome:** Windows showed Connected and the simulated requester confirmed access to stock counts.
- **Next step:** Check the hidden-network connection setting and monitor SLA deadlines.

## Objective
Restore access to a wireless network required for viewing warehouse stock counts.

## Diagnosis
The required network was missing from the available Wi-Fi list, while the office Wi-Fi connection worked. The simulator confirmed that the required SSID was not broadcast.

## Actions performed
- Established a remote desktop session.
- Navigated to Settings > Network & internet > Wi-Fi > Manage known networks.
- Manually added the wireless profile using the supplied network name and key, with WPA2-Personal security and automatic connection.
- Verified that Windows displayed the new network as Connected.
- Documented the resolution and requested confirmation by email.

## Verification
The simulated requester confirmed that the network was connected and stock counts were accessible. The platform marked the ticket resolved. The SLA had already been breached.

## Skills demonstrated
Wireless troubleshooting, hidden SSID configuration, remote desktop support, technical documentation and requester communication.

## Lessons learned
A missing SSID does not necessarily mean a network is down. When configuring a hidden network, enable connection even when the network is not broadcasting. Verify actual service functionality and monitor SLA deadlines.

## Evidence
Session screenshots show the connected network, requester confirmation and resolved status. Credentials and requester identifiers are omitted. The final non-broadcasting checkbox state was not separately captured.
