# TCP Investigation Report

## Project 01 – Network Traffic Analysis

| Detail | Observation |
|---|---|
| Tool | Wireshark |
| Display filter | `tcp.stream eq 13` |
| Client | `192.168.1.3:61230` |
| Server | `15.252.30.218:443` |
| Protocol context | TCP connection carrying TLS traffic |

## 1. Objective

Inspect TCP connection establishment and subsequent data transfer in Wireshark. The investigation focuses on the TCP three-way handshake, selected TCP header fields, and the relationship between TCP and TLS.

## 2. TCP Three-Way Handshake

The following packets were identified in the capture:

| Frame | Direction | Flags | Observed details |
|---|---|---|---|
| 854 | `192.168.1.3:61230 → 15.252.30.218:443` | SYN, ECE, CWR | Relative sequence number 0; acknowledgment number 0; TCP header length 44 bytes; window size 65535 |
| 857 | `15.252.30.218:443 → 192.168.1.3:61230` | SYN, ACK, ECE | Relative sequence number 0; relative acknowledgment number 1; TCP header length 40 bytes; window size 62643 |
| 858 | `192.168.1.3:61230 → 15.252.30.218:443` | ACK | Relative sequence number 1; relative acknowledgment number 1; TCP header length 32 bytes; window size 2057; calculated window size 131648 |

### Handshake interpretation

1. **SYN (frame 854):** The client initiated a TCP connection to the server on port 443. The ECE and CWR flags were also present, indicating ECN-related negotiation.
2. **SYN-ACK (frame 857):** The server responded with SYN and ACK, acknowledging the client's initial sequence number.
3. **ACK (frame 858):** The client acknowledged the server's response. The three-way handshake was therefore visible in the capture.

## 3. TCP Data Transfer

Frame 860 was inspected after the handshake:

| Field | Observed value |
|---|---|
| Frame | 860 |
| TCP stream | 13 |
| Source port | 61230 |
| Destination port | 443 |
| Relative sequence number | 1401 |
| Relative acknowledgment number | 1 |
| Flags | PSH, ACK |
| TCP header length | 32 bytes |
| TCP segment payload | 142 bytes |
| Window size | 2057 |
| Calculated window size | 131648 |

The packet was associated with the TLS Client Hello. This demonstrates application-layer handshake data being carried over the established TCP connection.

Frame 868 was also inspected as part of the same stream. The packet list showed PSH, ACK flags and a TCP payload length of 1400 bytes. The stream also contained subsequent TLS handshake and encrypted-record traffic.

## 4. Stream and Termination Check

The display filter `tcp.stream eq 13` was used to isolate the connection. A further filter for FIN or RST flags returned no matching packets:

```wireshark
tcp.stream eq 13 && (tcp.flags.fin == 1 || tcp.flags.reset == 1)
```

This means no FIN or RST termination packet was visible for this stream in the captured packets. It does not establish why the end of the connection was absent.

## 5. Key Findings

- A complete TCP three-way handshake was identified in frames 854, 857 and 858.
- The client used source port 61230 to connect to server port 443.
- The initial SYN included ECE and CWR flags; the SYN-ACK included ECE.
- TCP data transfer followed the handshake.
- TLS communication was carried over the established TCP stream.
- No FIN or RST packet for this stream was found in the captured portion.

## 6. Conclusion

The Wireshark investigation demonstrated TCP connection establishment through the SYN, SYN-ACK and ACK sequence. Inspection of the same stream showed subsequent TCP segments carrying TLS handshake and encrypted traffic. The capture did not contain a visible FIN or RST termination packet for this stream.

## 7. Evidence

Add the supporting Wireshark screenshots to `screenshots/TCP/`, including:
- Filtered SYN/SYN-ACK packet list.
- Frame 854 TCP header details.
- Frame 857 TCP header details.
- Frame 858 TCP header details.
- Frame 860 TCP data details.
- Full view of TCP stream 13.

---
**Project:** Network Traffic Analysis | **Tool:** Wireshark
