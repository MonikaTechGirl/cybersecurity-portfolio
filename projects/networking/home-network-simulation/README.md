# Home Network Simulation — Cisco Packet Tracer

**Completed guided lab:** 31 December 2026 – 1 January 2027

A practical simulation inspired by my home network, built as part of my IT & Cybersecurity Mastery Challenge. I wanted to understand networking through hands-on configuration and troubleshooting rather than memorize definitions alone.

![Final topology: five laptops, two smartphones and one tablet connected wirelessly to a WRT300N; the WRT300N connects to a Cisco 2911 ISP router and external server.](evidence/34-final-topology.webp)

## Scope and implementation

- Configured eight wireless endpoints using a WRT300N, including installing virtual WPC300N laptop adapters.
- Implemented a simulated ISP using a Cisco 2911 router, two Copper Straight-Through uplinks, and an external Server-PT.
- Configured IPv4 subnets, static WAN and server addresses, DHCP for clients, DNS A record and HTTP service.
- Enabled WPA2-Personal / AES, reconnected endpoints and retested the network.

| Network | Addressing |
|---|---|
| Home LAN | 192.168.0.0/24; gateway 192.168.0.1; DHCP .100–.149 |
| WAN | 203.0.113.0/24; ISP .1; WRT WAN .2 |
| Server subnet | 198.51.100.0/24; ISP .1; DNS/HTTP server .2 |

**DNS:** www.home.example → 198.51.100.2. **HTTP:** http://www.home.example. These are simulated services, not the real public Internet.

## Troubleshooting

The initial WAN test failed with 100% packet loss even though the ISP interface was up/up. I inspected interface status and ARP, questioned the physical connection, and found the cable attached to the WRT300N's LAN Ethernet1 instead of its Internet port. After reconnecting it, repeated pings succeeded. I also corrected a mistyped subnet mask, incorrect CLI mode, wrong device/interface configuration and a mistyped destination IP. The latter was found because I decided to verify every endpoint rather than stop after the first success.

## Validation

- Local gateway and LAN peer: 0% loss before the ISP was added.
- ISP and external server: repeated tests reached 0% loss after configuration and cabling corrections.
- Following WPA2 configuration: **8/8 endpoints, 32/32 successful ICMP replies (0% packet loss)** to the simulated server.
- Hostname-based HTTP: all eight reported successful; six final browser screenshots retained and both Lenovo results session-reported.
- No TLS/HTTPS, real Internet, throughput, or detailed NAT inspection claimed. The .pkt source file has not been supplied for archival. Wi-Fi credentials excluded.

## Documentation and evidence

- [Complete study notes, commands, addressing, and troubleshooting log](LAB-NOTES.md)
- [Screenshot evidence index](evidence/INDEX.md)

**What I learned:** check device and interface names, compare each IP octet, verify both ends of a cable, test layer by layer, and repeat validation after changes. I was able to recall the server IP and ping command by the end of the session. This was a guided hands-on lab; independent rebuilding and the weekly assessment remain follow-up learning.
