# Project 01 – Network Traffic Analysis & DNS Investigation

A hands-on cybersecurity project analysing DNS traffic using **Wireshark** and a publicly available sample packet capture.

## Project Overview

This project investigates how the Domain Name System (DNS) works by examining DNS queries, responses, record types and unsuccessful name-resolution requests.

**Capture file:** `dns.cap`  
**Packets in capture:** 38  
**Tool:** Wireshark  
**Environment:** macOS

## Objectives

- Identify DNS queries and responses.
- Understand common DNS record types.
- Examine DNS response information.
- Investigate unsuccessful DNS lookups.
- Develop practical network packet-analysis skills.

## DNS Record Types Analysed

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| MX | Identifies mail servers |
| TXT | Stores text information, including SPF data |
| CNAME | Identifies a domain alias |
| PTR | Maps an IP address to a hostname |
| NS | Identifies DNS name servers |
| SRV | Provides network service-discovery information |

## Key Findings

- Examined A and AAAA records for IPv4 and IPv6 resolution.
- Investigated MX records and mail-server priorities.
- Identified TXT records containing SPF-related information.
- Examined CNAME aliases and NS records.
- Investigated PTR reverse DNS resolution.
- Analysed LDAP-related SRV queries.
- Identified NXDOMAIN responses for unsuccessful DNS lookups.

## Tools Used

- Wireshark
- DNS sample capture (`dns.cap`)
- macOS

## Repository Structure

```text
network-traffic-analysis/
├── report/
│   └── DNS-Investigation-Report.md
├── screenshots/
│   ├── DNS query and response screenshots
│   └── Additional investigation evidence
└── README.md
```

## Detailed Report

The full investigation, including packet numbers, DNS responses and observations, is available here:

[DNS Investigation Report](report/DNS-Investigation-Report.md)

## Skills Demonstrated

- Network traffic analysis
- DNS investigation
- Protocol identification
- Packet inspection using Wireshark
- DNS query and response interpretation
- Technical documentation

## Ethical Scope

This project uses a publicly available, pre-recorded sample capture for educational purposes. The capture was not collected from my personal network. No unauthorised network monitoring or interception was performed.

---

**Project 01 | Cybersecurity Portfolio | Wireshark**
