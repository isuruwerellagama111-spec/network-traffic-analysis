# Project 01 – Network Traffic Analysis

A hands-on cybersecurity project investigating network traffic and common protocols using **Wireshark** on macOS.

The project focuses on understanding how devices communicate across a network by inspecting packet structure, protocol behaviour, requests and responses, and encrypted traffic.

## Project Scope

The investigations cover:

- **DNS** – queries, responses, record types and unsuccessful name lookups.
- **TCP** – inspection of TCP traffic and connection behaviour.
- **HTTP** – request and response analysis, including visible headers and response content.
- **TLS/HTTPS** – examination of the TLS handshake and encrypted records.
- **ICMP** – Echo Request and Echo Reply traffic using `ping`.

## Tools and Environment

- Wireshark
- macOS
- Terminal utilities, including `curl` and `ping`
- Publicly available, pre-recorded DNS sample capture (`dns.cap`)

## Protocol Investigations

### 1. DNS

A 38-packet sample capture named `dns.cap` was analysed to investigate DNS queries, responses and record types.

The investigation covered A, AAAA, MX, TXT, CNAME, PTR, NS and SRV records, as well as unsuccessful lookups returning NXDOMAIN.

Examples documented in the detailed DNS report include:
- An A-record response for `www.netbsd.org` returning `204.152.190.12`.
- An AAAA-record response for `www.netbsd.org`.
- An MX query for `google.com`.
- A PTR lookup resolving `1.0.0.127.in-addr.arpa` to `localhost`.
- NXDOMAIN responses for unsuccessful name lookups.

**Detailed report:** [DNS Investigation Report](report/DNS-Investigation-Report.md)

### 2. TCP

TCP traffic was inspected in Wireshark as part of the protocol analysis. This investigation forms part of the project's work on transport-layer communication and connection behaviour.

### 3. HTTP

An HTTP request was generated using:

```bash
curl -v http://neverssl.com
```

The request received an `HTTP/1.1 200 OK` response.

Recorded observations:
- The client sent a `GET /` request to `neverssl.com`.
- The request used destination port `80`.
- The response included HTTP headers such as `Server`, `Content-Type` and `Content-Length`.
- The response body could be inspected in Wireshark.

This demonstrates that ordinary HTTP traffic is not encrypted: request details, headers and response content can be visible to someone able to capture the traffic.

### 4. TLS/HTTPS

A TLS handshake was examined in Wireshark.

Recorded observations:
- The Client Hello included the Server Name Indication (SNI) `api.whatsapp.net`.
- The client offered TLS 1.3 and TLS 1.2.
- The Server Hello selected TLS 1.3.
- The negotiated cipher suite was `TLS_CHACHA20_POLY1305_SHA256`.
- The selected key share was `X25519MLKEM768`.
- Subsequent TLS records were observed as encrypted records in the capture.

TLS protects data in transit by encrypting the communication after the handshake establishes the session. Without the relevant session secrets, the encrypted contents cannot simply be read from the packet capture.

### 5. ICMP

ICMP traffic was examined using:

```bash
ping -c 5 8.8.8.8
```

The command reported:
- 5 packets transmitted
- 5 packets received
- 0% packet loss
- Average round-trip time: approximately 44.737 ms

Wireshark showed ICMP Echo Requests travelling from the local host to `8.8.8.8` and Echo Replies returning. ICMP Echo Request uses Type 8 and Echo Reply uses Type 0. ICMP does not use TCP or UDP port numbers.

## Skills Demonstrated

- Network traffic analysis with Wireshark
- Protocol identification and packet inspection
- DNS query and response interpretation
- TCP traffic inspection
- HTTP request and response analysis
- TLS handshake and encrypted traffic inspection
- ICMP connectivity testing
- Technical documentation and evidence-based analysis

## Repository Structure

```text
network-traffic-analysis/
├── report/
│   └── DNS-Investigation-Report.md
├── screenshots/
│   └── Investigation evidence
└── README.md
```

## Ethical Scope

The DNS investigation used a publicly available, pre-recorded sample capture. HTTP, TLS and ICMP observations were made for educational protocol analysis. This project does not involve unauthorised network access, interception or monitoring.

---

**Project 01 | Cybersecurity Portfolio | Wireshark**
