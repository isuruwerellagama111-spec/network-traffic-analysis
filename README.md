# Project 01 – Network Traffic Analysis

A hands-on cybersecurity project investigating network communication and common protocols using **Wireshark** on macOS.

## Protocol Investigations

| Protocol | Focus | Detailed report |
|---|---|---|
| DNS | Queries, responses, record types and NXDOMAIN | [DNS report](report/DNS-Investigation-Report.md) |
| TCP | Three-way handshake, TCP header fields, data transfer and stream inspection | [TCP report](report/TCP-Investigation-Report.md) |
| HTTP | GET request, HTTP response, headers and visible response body | [HTTP report](report/HTTP-Investigation-Report.md) |
| TLS/HTTPS | Client Hello, Server Hello, negotiated TLS parameters and encrypted records | [TLS report](report/TLS-Investigation-Report.md) |
| ICMP | Echo Requests, Echo Replies and connectivity testing | [ICMP report](report/ICMP-Investigation-Report.md) |

## Evidence & Screenshots

The 50 numbered Wireshark screenshots are organised by the protocol shown in each capture. Original image quality, numbering and timestamps are retained.

- [TCP evidence (33 images)](screenshots/network-traffic-analysis-evidence/screenshots/TCP/)
- [HTTP evidence (5 images)](screenshots/network-traffic-analysis-evidence/screenshots/HTTP/)
- [TLS evidence (10 images)](screenshots/network-traffic-analysis-evidence/screenshots/TLS/)
- [ICMP evidence (2 images)](screenshots/network-traffic-analysis-evidence/screenshots/ICMP/)
- [DNS evidence](screenshots/) — named DNS query and response screenshots
- [Evidence package README](screenshots/network-traffic-analysis-evidence/README.md)

The numbered batch contains TCP, HTTP, TLS and ICMP evidence. DNS evidence is maintained separately as named screenshots.

## Tools and Environment

- Wireshark on macOS
- Terminal utilities: `curl` and `ping`
- Publicly available, pre-recorded DNS sample capture (`dns.cap`)

## Selected Findings

### DNS
A 38-packet sample capture was analysed. The investigation covered A, AAAA, MX, TXT, CNAME, PTR, NS and SRV records, including unsuccessful lookups returning NXDOMAIN.

### TCP
A complete TCP three-way handshake was identified in frames 854, 857 and 858 for the connection between `192.168.1.3:61230` and `15.252.30.218:443`. The same TCP stream contained TLS handshake and encrypted-record traffic. No FIN or RST termination packet was visible in the captured portion.

### HTTP
A request generated with `curl -v http://neverssl.com` received `HTTP/1.1 200 OK`. The investigation recorded the GET request, response headers and reassembled HTML response.

### TLS/HTTPS
The observed TLS handshake included SNI `api.whatsapp.net`. The server selected TLS 1.3 with cipher suite `TLS_CHACHA20_POLY1305_SHA256` and key share `X25519MLKEM768`. Subsequent records were encrypted; their protected application contents were not claimed as readable.

### ICMP
A test using `ping -c 5 8.8.8.8` reported 5 packets transmitted, 5 received and 0% packet loss. The average round-trip time was approximately 44.737 ms.

## Repository Structure

```text
network-traffic-analysis/
├── report/ (five protocol investigation reports)
└── screenshots/
    ├── dns-*.png and ad-ldap-srv-*.png
    └── network-traffic-analysis-evidence/
        ├── README.md
        └── screenshots/
            ├── TCP/  (33)
            ├── HTTP/ (5)
            ├── TLS/  (10)
            └── ICMP/ (2)
```

## Skills Demonstrated

- Wireshark packet capture and display filtering
- Protocol identification and packet inspection
- DNS query and response interpretation
- TCP connection establishment and header analysis
- HTTP request and response analysis
- TLS handshake and encrypted traffic inspection
- ICMP connectivity testing
- Technical reporting and evidence-based analysis

## Ethical Scope

The DNS investigation used a publicly available, pre-recorded sample capture. Other tests were performed for educational protocol analysis. The project does not involve unauthorised network access, interception or monitoring.

---

**Project 01 | Cybersecurity Portfolio | Wireshark**
