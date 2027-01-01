# Home Network Simulation — Complete Study Notes

**Cisco Packet Tracer | 31 December 2026 – 1 January 2027 | Monika's Home IT Lab**

## 1. Goal and final topology

Build a simulated version of the home Wi-Fi network; connect each endpoint, create a simulated ISP and external server, configure addressing, DHCP, DNS and HTTP, then secure Wi-Fi and verify every endpoint. This was a guided learning lab, with independent troubleshooting suggestions, repeated checks and active recall. It was not a connection to the real Internet.

- 5 Laptop-PT devices: EliteBook, HP ProBook, Acer Aspire, Lenovo, Lenovo ThinkPad.
- 2 Smartphone-PT devices: iPhone1 and iPhone2.
- 1 TabletPC-PT: Tablet PC0 (iPad).
- 1 Linksys WRT300N wireless router; 1 Cisco 2911 ISP Router; 1 Server-PT (Server0).
- The TV was omitted: the available TV model did not provide the desired wireless option in this simulation. No separate physical switch or access point was required; the WRT300N provides integrated LAN switching, routing and Wi-Fi.
- Final topology: eight Wi-Fi clients → WRT300N → ISP Router → Server0. The two inter-device links are wired, all eight endpoint links are wireless.

## 2. Final address and cable plan

| Device / interface | IPv4 address | Subnet mask | Default gateway / next hop |
|---|---|---|---|
| WRT300N LAN | 192.168.0.1 | 255.255.255.0 | — |
| WRT300N Internet (WAN) | 203.0.113.2 | 255.255.255.0 | 203.0.113.1 |
| ISP Router GigabitEthernet0/0 | 203.0.113.1 | 255.255.255.0 | Directly connected |
| ISP Router GigabitEthernet0/1 | 198.51.100.1 | 255.255.255.0 | Directly connected |
| Server0 GigabitEthernet0 | 198.51.100.2 | 255.255.255.0 | 198.51.100.1 |
| Wi-Fi endpoints | DHCP: 192.168.0.100–149 | 255.255.255.0 | 192.168.0.1 |

- LAN subnet: 192.168.0.0/24. WAN subnet: 203.0.113.0/24. Server subnet: 198.51.100.0/24. The latter two are documentation ranges, used only inside the simulation.
- DHCP enabled on the home router: starting address 192.168.0.100, maximum 50 clients. DNS distributed by DHCP: 198.51.100.2. Addresses are leases, not static assignments.
- SSID: Default. Final security: WPA2-Personal / WPA2-PSK, AES; key renewal 3600 seconds. Password omitted deliberately.
- DNS A record: www.home.example → 198.51.100.2. HTTP: http://www.home.example.

| End A | End B | Connection |
|---|---|---|
| WRT300N Internet port | ISP Router GigabitEthernet0/0 | Copper Straight-Through |
| ISP Router GigabitEthernet0/1 | Server0 GigabitEthernet0 | Copper Straight-Through |
| WRT300N wireless access point | All eight endpoints | Wi-Fi, SSID Default |

## 3. Session 1 — Build the home LAN (31 December)

1. Open Cisco Packet Tracer and add the endpoint devices. Rename the laptops and smartphones to the corresponding lab devices. The initial wired-router/switch idea was replaced by the wireless home router because household endpoints use Wi-Fi.
2. Place the WRT300N (Wireless Router0), which combines a router, LAN switch and wireless access point. No endpoint Ethernet cables are required.
3. For each virtual laptop, open Physical. Turn off the device, remove the existing wired network module, insert the WPC300N wireless NIC in its module slot, then turn the device back on.
4. Open Desktop → PC Wireless → Connect. Refresh the available networks, select Default, and connect. Repeat for the other laptops.
5. Connect phones and tablet using their wireless settings. Use Wireless0 and the same SSID; select DHCP for IPv4.
6. On the home router check GUI → Setup → Basic Setup. LAN IP 192.168.0.1, subnet mask 255.255.255.0; DHCP Server enabled. The router automatically allocates endpoint IP configuration.
7. On the EliteBook open Desktop → Command Prompt. Use ipconfig /all to check the address, mask, default gateway and DNS. Initially EliteBook received 192.168.0.106; DNS was 0.0.0.0. The Acer had 192.168.0.109 at the first LAN test.
8. Test the home gateway and another endpoint. Both tests returned four replies with 0% packet loss; no ISP connection was needed for local communication.

```
ipconfig /all
ping 192.168.0.1
ping 192.168.0.109
```

Learning: the default gateway is the router's LAN address, not the laptop's own address. Two Wi-Fi endpoints on the same LAN can exchange traffic even during a simulated ISP outage. Wi-Fi association does not itself mean Internet access.

## 4. Session 2 — Create the WAN (1 January)

9. Initially attach Cloud-PT (Ethernet6) to the WRT300N using a Copper Straight-Through cable. Under WRT300N GUI → Status → Router, the Internet connection was Automatic Configuration – DHCP but IP, mask and gateway were 0.0.0.0. A green link did not provide an IP configuration or a working Internet service.
10. Replace the Cloud with a Cisco 2911 router, named ISP Router. The intended cable is WRT300N Internet → ISP GigabitEthernet0/0.
11. On ISP Router Config → GigabitEthernet0/0, turn Port Status On, set IPv4 address 203.0.113.1 and mask 255.255.255.0.
12. On WRT300N GUI → Setup → Basic Setup, select Internet Connection Type: Static IP. Enter Internet IP 203.0.113.2, mask 255.255.255.0, default gateway 203.0.113.1. Save Settings. Initially 225.225.225.0 was typed instead of 255.255.255.0; the mask was corrected. Check Status → Router.
13. From EliteBook ping the ISP router. Result: 4 sent, 0 received, 100% loss, Destination host unreachable from 192.168.0.1.

```
ping 203.0.113.1
```

14. Troubleshoot from the ISP router CLI. The first attempt entered interface configuration mode and then incorrectly tried enable and enable ping. The prompt tells you the mode: Router> is user EXEC; Router# privileged EXEC; Router(config)# global configuration; Router(config-if)# interface configuration. Use end to return to privileged EXEC before running diagnostics.

```
enable
configure terminal
interface GigabitEthernet0/0
end
ping 203.0.113.2
show ip interface brief
show ip arp
```

15. Reverse ping was unsuccessful (0/5). show ip interface brief showed GigabitEthernet0/0 at 203.0.113.1, status up, protocol up. show ip arp showed the ISP's own address, not a learned WAN peer. Correct IP alone did not guarantee the intended connection.
16. Suspect cabling. Inspect the router port indicators/hover information. WRT300N Internet was down while Ethernet1 was up: the cable had been attached to a LAN switch port instead of the WAN port.
17. Delete only the incorrect cable; reconnect with Copper Straight-Through: ISP GigabitEthernet0/0 ↔ WRT300N Internet. The Internet port now showed up with 203.0.113.2/24; unused Ethernet1 down. Retest EliteBook ping: first 3/4 replies (25% loss), then 4/4 replies (0% loss).
18. Verify rather than assume. Initial loss can occur while ARP resolves a MAC address or the simulator settles; the exact cause of the initial lost packet was not captured. The wrong cable was the confirmed root cause of the persistent outage.

## 5. Add and configure the external server

19. Add Server-PT (Server0), which will provide simulated DNS and HTTP. Use Copper Straight-Through: ISP GigabitEthernet0/1 ↔ Server0 GigabitEthernet0. Do not select an unused server interface; the actual model's connected interface is GigabitEthernet0 (not FastEthernet0).
20. ISP Router → Config → GigabitEthernet0/1: Port Status On, IP 198.51.100.1, subnet mask 255.255.255.0. The two ISP router interfaces must remain on their respective networks.
21. Server0 → Desktop → IP Configuration. Select GigabitEthernet0 and Static. IP 198.51.100.2, mask 255.255.255.0, default gateway 198.51.100.1. DNS was 0.0.0.0 on Server0; it serves DNS for the clients.
22. During configuration the wrong server interface was selected, and the server IP was accidentally entered in the ISP Router window (GigabitEthernet0/0). Recheck device/window title and interface; restore ISP Gi0/0 to 203.0.113.1 and Gi0/1 to 198.51.100.1. Keep the server IP only on Server0's connected Gi0. No extra ISP default gateway is required for these directly connected simulation subnets.
23. From EliteBook, test server IP reachability. First attempt 2/4 replies (50% loss); the repeat succeeded with 4/4 (0% loss). Both wired links were operational. This shows simulated routing to a remote subnet; the WRT's NAT and routing internals were not separately inspected.
24. Server0 → Services → HTTP: ensure HTTP is enabled. EliteBook → Desktop → Web Browser: open http://198.51.100.2. Before DNS was configured, the page was reachable by IP.

```
ping 198.51.100.2
```

## 6. Configure DNS and renew client leases

25. Server0 → Services → DNS. DNS was off; switch it On. Create a record: Name www.home.example, Type A Record, Address 198.51.100.2. Click Add. DNS resolves names to IP addresses; DHCP supplies IP configuration. They are different services.
26. WRT300N → GUI → Setup → Basic Setup → DHCP Server Settings: Static DNS 1 = 198.51.100.2. Save Settings. This tells DHCP clients which DNS server to use.
27. EliteBook → Desktop → Command Prompt. Release and renew the lease; then verify the complete configuration. A release temporarily shows 0.0.0.0. Renewal assigned 192.168.0.105, mask 255.255.255.0, gateway 192.168.0.1, DNS 198.51.100.2. The address changed from .106 to .105; DHCP leases may change.

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

28. Open http://www.home.example in Desktop → Web Browser. The Cisco Packet Tracer server page loaded. This verifies name resolution and HTTP together. The URL is HTTP, not HTTPS; TLS was not tested.
29. Repeat IP inspection, external server ping and browser test on all endpoints. On Lenovo, correct the command typo ipcnfig to ipconfig. On iPhone1, typing 198.50.100.2 instead of 198.51.100.2 caused 100% packet loss even though the web page loaded. Correct address → 4/4 replies. The browser test helped identify an input error, not a network-wide failure.

## 7. Secure the wireless network

30. Open WRT300N → GUI → Wireless → Wireless Security. Initially WPA-Personal was selected; change to WPA2-Personal with AES. Enter a lab-only pre-shared key, set key renewal to 3600 seconds, and save settings. The actual key is intentionally not recorded or published.
31. Reconnect every laptop: Desktop → PC Wireless → Connect → Refresh → Default. The WPA2-Personal prompt asks for the pre-shared key. Enter the matching lab key, then connect.
32. For iPhone1, iPhone2 and Tablet PC0: Config → Wireless0, SSID Default, Authentication WPA2-PSK, AES, enter the matching lab key; keep IPv4 DHCP. The matching security settings are necessary for association.
33. Confirm that each device associates again. Repeat configuration inspection as needed, ping the remote server and load the named HTTP page. Do not rely on the topology's link indicator alone.

## 8. Final validation after WPA2

All eight endpoints returned exactly four replies from 198.51.100.2 in the final ping tests (0% loss). Browser checks by hostname succeeded according to the completed session; six are evidenced by the retained final browser screenshots, and the two Lenovo browser results are session-reported, not separately evidenced in this set.

| Endpoint | Observed DHCP lease* | Server ping | HTTP by hostname |
|---|---|---|---|
| EliteBook | 192.168.0.105 | 4/4, 0% loss | Pass, screenshot |
| HP ProBook | 192.168.0.112 | 4/4, 0% loss | Pass, screenshot |
| Acer Aspire | 192.168.0.108 | 4/4, 0% loss | Pass, screenshot |
| Lenovo ThinkPad | 192.168.0.113 | 4/4, 0% loss | Reported pass |
| Lenovo | 192.168.0.109 | 4/4, 0% loss | Reported pass |
| iPhone1 | 192.168.0.103 | 4/4, 0% loss | Pass, screenshot |
| iPhone2 | 192.168.0.101 | 4/4, 0% loss | Pass, screenshot |
| Tablet PC0 | 192.168.0.102 | 4/4, 0% loss | Pass, screenshot |

*Observed during the session; leases may change. The iPhone2 and tablet addresses are from the session's configuration checks, rather than the retained final ping-only images. Common mask 255.255.255.0, gateway 192.168.0.1, DNS 198.51.100.2. Final ping total: 32/32 replies across eight devices. Final screenshot shows eight wireless links and two operational wired links.

The .pkt source project was saved earlier during the session according to Monika; no final .pkt file was supplied for archival or independent replay. The project is documented from the screenshots and chat. Not tested: actual public Internet, TLS/HTTPS, throughput, packet capture, invalid-key rejection, or detailed NAT/route-table inspection.

## 9. Troubleshooting record — mistakes and lessons

| Observation / mistake | Diagnostic result | Correction / lesson |
|---|---|---|
| Confused LAN connectivity with Internet access | Local ping worked without ISP | LAN and WAN are distinct; ISP outage need not stop local traffic |
| Cloud link green but WAN IP 0.0.0.0 | No usable WAN lease shown | Replace with explicitly configured simulated ISP router |
| 225.225.225.0 entered | Incorrect mask | Use 255.255.255.0 (/24); verify each octet |
| 100% loss to ISP | Host unreachable; reverse ping 0/5 | Inspect interfaces, ARP and both cable ends |
| enable / enable ping in config-if | Invalid input | end then ping in Router#; inspect prompt |
| ISP up/up but WRT Internet down | WRT Ethernet1 connected | Move cable from LAN Ethernet1 to Internet/WAN |
| Early ping losses | Repeat test 0% | Retest; initial ARP is possible, not proven |
| Wrong server interface / wrong device window | Server IP entered on ISP Gi0/0 | Check exact device and interface; restore correct address plan |
| DNS off and client DNS 0.0.0.0 | Name resolution not configured | Enable DNS, add A record, set DHCP DNS and renew lease |
| ipcnfig typo | Incorrect command | Type ipconfig /all carefully |
| 198.50.100.2 typed instead of 198.51.100.2 | 100% loss despite successful hostname page | Compare address octet by octet; correct and retest |
| WPA instead of WPA2 | Older security choice | Select WPA2-Personal + AES; use matching settings on clients |
| HTTP called HTTPS in chat | URL begins http:// | HTTP is not TLS-encrypted HTTPS; do not claim HTTPS tested |

## 10. Essential commands for handwritten notes

| Command | Where / purpose |
|---|---|
| ipconfig | Endpoint: display IPv4 information |
| ipconfig /all | Endpoint: detailed interface, DHCP, DNS, gateway and MAC information |
| ipconfig /release | Endpoint: release its DHCP lease |
| ipconfig /renew | Endpoint: request a fresh lease and options |
| ping 192.168.0.1 | Endpoint: test reachability of home gateway |
| ping 192.168.0.109 | Endpoint: example local peer test at the time of first LAN session |
| ping 203.0.113.1 | Endpoint: test simulated ISP interface |
| ping 203.0.113.2 | ISP Router#: test WRT WAN interface |
| ping 198.51.100.2 | Endpoint: test remote server by IP |
| enable | IOS Router>: enter privileged EXEC |
| configure terminal | IOS Router#: enter global configuration |
| interface GigabitEthernet0/0 | IOS config: enter specific interface configuration |
| end | IOS config: return to Router# |
| show ip interface brief | IOS Router#: address, interface status and protocol |
| show ip arp | IOS Router#: inspect IPv4 to MAC address mappings |

route print was discussed as a Windows routing-table command; it was not the command that tested connectivity. route all is not the correct command here. The GUI was used to enter IP addresses; the following is an equivalent IOS learning example for the ISP, not a claim that the full sequence was typed during the session:

```
enable
configure terminal
interface GigabitEthernet0/0
ip address 203.0.113.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 198.51.100.1 255.255.255.0
no shutdown
end
show ip interface brief
```

## 11. Networking concepts to remember

- LAN (Local Area Network): a local network. WAN (Wide Area Network): connects networks over a wider geographical scope; not necessarily the public Internet.
- Router: forwards packets between IP networks. Switch: forwards Ethernet frames between devices on a LAN using MAC addresses. Access Point: lets wireless devices join a LAN. ISP: provider of Internet connectivity.
- IP address: logical network address. MAC address: link-layer interface identifier. DHCP: leases IP address, mask, gateway, DNS and other settings. DNS: resolves domain names to IP addresses.
- Subnet mask: identifies network and host portions. /24 means the first 24 bits are network bits; 255.255.255.0. Default gateway: next-hop router for destinations outside the local subnet.
- ARP (Address Resolution Protocol): finds the link-layer MAC address for a local IPv4 next hop. ICMP echo (ping): checks reachability, not DNS, TCP ports or HTTP.
- TCP provides an ordered, reliable byte stream. UDP is connectionless and does not guarantee delivery or ordering. TCP is not inherently faster than UDP. Ports identify transport-layer endpoints/services; IP addresses identify network-layer destinations. HTTP commonly uses TCP 80, HTTPS TCP 443; DNS commonly UDP/TCP 53.
- SSID: Wi-Fi network name. NIC: network interface card. WPA2-PSK: Wi-Fi authentication using a shared secret; AES encrypts wireless traffic. It does not replace HTTPS.
- OSI layers: Physical, Data Link, Network, Transport, Session, Presentation, Application. This lab exercised cabling/Wi-Fi, addresses/MAC, routing/ICMP and services/DNS/HTTP.

## 12. Quick troubleshooting checklist

1. Confirm exact device, destination, spelling and IP; which service is failing?
2. Check physical link, power, cable type and the correct port at both ends. For Wi-Fi, check SSID and association/security.
3. Inspect client IP, mask, gateway and DNS. Check whether DHCP furnished the settings.
4. Ping local gateway; ping a local peer if appropriate; then ping the ISP/remote IP. Note the exact messages and loss.
5. On router, inspect show ip interface brief and show ip arp. Compare addresses to the planned subnets; up/up is necessary but does not prove end-to-end connectivity.
6. If remote IP responds but hostname fails, check DNS server, A record, client DNS and renewed lease. If hostname resolves but page fails, check HTTP service and URL.
7. Change one thing at a time; repeat the failed test. Verify independently on every affected endpoint, not just one.
8. Document symptom, evidence, confirmed cause, fix and post-fix verification. Never share credentials.

## 13. Active recall — close these notes before answering

- Explain why the two laptops could ping each other when the ISP was absent.
- Draw the entire topology and name the exact two wired port pairs.
- Explain DHCP versus DNS, and explain what 192.168.0.1, 203.0.113.1 and 198.51.100.2 represent.
- Explain why a green cable and up/up interface can coexist with a failed ping.
- Describe the evidence that identified the wrong WAN cable. What was corrected?
- Give the commands to refresh DHCP and verify DNS configuration.
- A browser works but ping fails. What should you verify before changing the network?
- Explain why HTTP and HTTPS are different, and why the final tests do not establish HTTPS.
- Rebuild the lab from a blank Packet Tracer file and validate all endpoints without the notes. This is the next independent assessment, not yet completed.

Learning milestone: Monika recalled ping and the server IP by the end, identified a potential cable problem herself, and chose to test every device. That decision caught the mistyped destination. These are practical troubleshooting habits, not yet proof of mastery of all networking fundamentals.
