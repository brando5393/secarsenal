---
name: "naabu"
tagline: "Fast port scanner with a focus on reliability and simplicity"
categories: ["network-information","network-service-discovery"]
platforms: ["Linux"]
lastVerified: 2027-01-01
docsUrl: "https://www.kali.org/tools/naabu/"
downloadUrl: "https://github.com/projectdiscovery/naabu"
repoUrl: "https://gitlab.com/kalilinux/packages/naabu"
commonlyOn: ["Kali Linux"]
gettingStarted: "Install on Kali Linux with `sudo apt install naabu`. See the official Kali tool page and upstream homepage linked above for full usage and configuration details."
---

This package contains a port scanning tool written in Go that allows you to enumerate valid ports for hosts in a fast and reliable manner. It is a really simple tool that does fast SYN/CONNECT scans on the host/list of hosts and lists all ports that return a reply. Main features are:

Only use this tool against systems you own or are explicitly authorized to test — see the [disclaimer](/disclaimer).
