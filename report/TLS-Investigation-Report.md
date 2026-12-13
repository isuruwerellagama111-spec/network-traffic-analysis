# TLS Investigation Report

## Project 01 – Network Traffic Analysis

| Detail | Observation |
|---|---|
| Tool | Wireshark |
| Client Hello frame | 119 |
| Server Hello frame | 126 |
| Server Name Indication | `api.whatsapp.net` |

## 1. Objective

Inspect a TLS handshake in Wireshark and identify the negotiated protocol version, cipher suite and key-share information. Observe how encrypted TLS records appear in a packet capture.

## 2. Client Hello

Frame 119 contained a TLS Client Hello with:
- Server Name Indication (SNI): `api.whatsapp.net`
- Offered TLS versions: TLS 1.3 and TLS 1.2
- Key shares offered: `X25519MLKEM768` and X25519
- Multiple cipher suites offered by the client

The Client Hello communicates supported options and handshake information to the server.

## 3. Server Hello

Frame 126 contained the Server Hello. The observed negotiated parameters were:
- TLS version: TLS 1.3
- Cipher suite: `TLS_CHACHA20_POLY1305_SHA256`
- Selected key share: `X25519MLKEM768`

A Change Cipher Spec compatibility message was also observed.

## 4. Encrypted Records

Subsequent TLS records were displayed by Wireshark as Application Data / encrypted records. In TLS 1.3, handshake messages after the Server Hello are encrypted. Without the relevant session secrets, the packet capture alone does not reveal the protected application content.

Therefore, the report describes the records as encrypted TLS traffic and does not claim to have read their application payload.

## 5. Key Findings

- The Client Hello advertised TLS 1.3 and TLS 1.2 support.
- The server selected TLS 1.3.
- The negotiated cipher suite was `TLS_CHACHA20_POLY1305_SHA256`.
- The selected key share was `X25519MLKEM768`.
- Encrypted TLS records followed the handshake.

## 6. Conclusion

The Wireshark analysis demonstrated the negotiation phase of a TLS connection and identified the selected protocol version, cipher suite and key share. It also showed that subsequent TLS communication is protected by encryption and cannot be interpreted as plaintext without appropriate session secrets.

## 7. Evidence

Add the supporting screenshots to `screenshots/TLS/`:
- Frame 119 Client Hello details.
- Frame 126 Server Hello details.
- TLS encrypted-record / Application Data packet list.

---
**Project:** Network Traffic Analysis | **Tool:** Wireshark
