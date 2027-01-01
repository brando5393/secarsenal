---
name: "syft"
tagline: "CLI tool for generating a SBOM from container images and filesystems"
categories: ["vulnerability-scanning"]
platforms: ["Linux"]
lastVerified: 2027-01-01
docsUrl: "https://www.kali.org/tools/syft/"
downloadUrl: "https://github.com/anchore/syft"
repoUrl: "https://gitlab.com/kalilinux/packages/syft"
commonlyOn: ["Kali Linux"]
gettingStarted: "Install on Kali Linux with `sudo apt install syft`. See the official Kali tool page and upstream homepage linked above for full usage and configuration details."
---

This package contains a CLI tool and Go library for generating a Software Bill of Materials (SBOM) from container images and filesystems. Exceptional for vulnerability detection when used with a scanner like Grype.

Only use this tool against systems you own or are explicitly authorized to test — see the [disclaimer](/disclaimer).
