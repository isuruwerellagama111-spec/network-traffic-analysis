# DNS Investigation Report

## Project 01 – Network Traffic Analysis

| Detail | Information |
|---|---|
| Tool | Wireshark |
| Capture file | `dns.cap` |
| Total packets in capture | 38 |
| Analysis type | DNS traffic analysis |

## 1. Introduction

This investigation examines Domain Name System (DNS) traffic using Wireshark. A publicly available, pre-recorded sample capture named `dns.cap` was analysed to understand how DNS queries and responses work.

The investigation focused on identifying DNS record types, examining responses, and understanding successful and unsuccessful name-resolution requests.

## 2. Objectives

- Identify DNS queries and responses.
- Understand common DNS record types.
- Examine DNS response information.
- Identify unsuccessful DNS lookups.
- Develop practical packet-analysis skills using Wireshark.

## 3. Tools and Environment

- Wireshark
- Publicly available sample capture: `dns.cap`
- macOS

The capture was pre-recorded and was not collected from my personal network.

## 4. DNS Record Types Investigated

| Record | Purpose |
|---|---|
| A | Maps a domain name to an IPv4 address |
| AAAA | Maps a domain name to an IPv6 address |
| MX | Identifies mail servers |
| TXT | Stores text information, including SPF information |
| CNAME | Identifies an alias for another domain |
| PTR | Maps an IP address to a hostname |
| NS | Identifies DNS name servers |
| SRV | Provides information about network services |

## 5. Investigation Findings

### 5.1 TXT Record – Google

- Packet 1 contained a TXT query for `google.com`.
- Packet 2 contained the corresponding DNS response.
- The TXT information included `v=spf1 ptr ?all`.
- This is an SPF-related record used in email sender validation.

### 5.2 MX Record – Google

- Packet 3 contained an MX query for `google.com`.
- Packet 4 returned six MX records.
- MX records identify the mail servers responsible for receiving email.
- Lower preference values indicate higher priority.

### 5.3 A Record – NetBSD

- Packet 9 queried the A record for `www.netbsd.org`.
- Packet 10 returned the IPv4 address `204.152.190.12`.
- The response TTL was 82159 seconds.

### 5.4 AAAA Record – NetBSD

- Packet 11 queried the AAAA record for `www.netbsd.org`.
- Packet 12 returned the IPv6 address:

`2001:4f8:4:7:2e0:81ff:fe52:9a6b`

- The response TTL was 86400 seconds.

### 5.5 CNAME Record – Google

- Packet 15 queried the CNAME record for `www.google.com`.
- Packet 16 identified `www.l.google.com` as the alias target.
- The response TTL was 633 seconds.

### 5.6 NXDOMAIN Response

- Packet 21 queried an AAAA record for `www.example.notgihn`.
- Packet 22 returned an NXDOMAIN response.
- The response contained zero answers.

NXDOMAIN indicates that the queried domain name does not exist according to the DNS response.

### 5.7 PTR Record – Reverse DNS

- Packet 25 contained a PTR query for `1.0.0.127.in-addr.arpa`.
- Packet 26 returned the hostname `localhost`.
- The response TTL was 3600 seconds.
- The response time was approximately 588 microseconds.

This demonstrates reverse DNS lookup behaviour.

### 5.8 NS Record – ISC

- Packet 27 contained an NS query for `isc.org`.
- Packet 29 returned visible name-server records, including:
  - `ns-ext.nrt1.isc.org`
  - `ns-ext.sth1.isc.org`
  - `ns-ext.lga1.isc.org`
- The visible records had a TTL of 3600 seconds.

### 5.9 SRV Records – LDAP Service Discovery

The capture contained several LDAP-related SRV queries.

- Packets 28 and 30: Site-specific LDAP SRV query and NXDOMAIN response.
- Packets 31 and 32: LDAP SRV query and NXDOMAIN response.
- Packets 33 and 34: GUID-based LDAP SRV query and NXDOMAIN response.

These queries attempted to locate LDAP-related services within the `utelsystems.local` domain.

The responses indicated that the specific queried names were not found.

### 5.10 GRIMM DNS Queries

- Packet 35 queried the A record for `GRIMM.utelsystems.local`.
- Packet 36 returned NXDOMAIN.
- Packet 37 contained another A-record query for the same hostname.
- Packet 38 returned another NXDOMAIN response.

The two queries had different transaction IDs. Both responses indicated that the queried hostname was not found.

## 6. Key Observations

1. The capture demonstrated several common DNS record types.
2. DNS responses provided IPv4 and IPv6 address information.
3. MX records demonstrated how DNS identifies mail servers.
4. TXT records contained SPF-related information.
5. PTR records demonstrated reverse DNS resolution.
6. NXDOMAIN responses showed unsuccessful DNS lookups.
7. SRV queries demonstrated service-discovery requests.

## 7. Conclusion

This investigation provided practical experience analysing DNS traffic using Wireshark.

By examining the sample capture, I developed an understanding of DNS record types, query-response relationships, reverse DNS lookups, service discovery and unsuccessful DNS resolutions.

The project strengthened my foundational knowledge of network protocols and practical packet analysis.

## 8. Evidence

Supporting screenshots are available in the project's `screenshots/` directory.

The screenshots document selected DNS queries, responses, record types and investigation findings.

## 9. Ethical Scope

This project used a publicly available, pre-recorded sample packet capture for educational purposes. No unauthorised network monitoring or interception was performed.

---

**Project:** Network Traffic Analysis & DNS Investigation  
**Tool:** Wireshark  
**Project Number:** 01
