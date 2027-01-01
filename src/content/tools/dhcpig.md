---
name: "dhcpig"
tagline: "DHCP exhaustion and network-hardening validation tool"
categories: ["impact"]
platforms: ["Linux"]
lastVerified: 2027-01-01
docsUrl: "https://www.kali.org/tools/dhcpig/"
downloadUrl: "https://github.com/kamorin/DHCPig"
repoUrl: "https://salsa.debian.org/pkg-security-team/dhcpig"
commonlyOn: ["Kali Linux"]
gettingStarted: "See the official Kali tool page and upstream homepage linked above for installation and usage details."
---

DHCPig checks whether a network is hardened against DHCP pool exhaustion, forced lease release and gratuitous-ARP disruption. It drains a DHCP pool, releases and re-acquires neighbouring leases, evicts hosts from their addresses using forged RFC 5227 ARP conflicts, and reports whether the network defended itself. It can also passively fingerprint hosts on the segment.

Only use this tool against systems you own or are explicitly authorized to test — see the [disclaimer](/disclaimer).
