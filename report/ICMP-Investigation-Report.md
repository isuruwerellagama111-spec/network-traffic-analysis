# ICMP Investigation Report

## Project 01 – Network Traffic Analysis

| Detail | Observation |
|---|---|
| Tool | Terminal and Wireshark |
| Test destination | `8.8.8.8` |
| Command | `ping -c 5 8.8.8.8` |

## 1. Objective

Use ICMP Echo Request and Echo Reply messages to test IP connectivity and inspect the corresponding packets in Wireshark.

## 2. Method

The following command was run in Terminal:

```bash
ping -c 5 8.8.8.8
```

The resulting ICMP traffic was inspected in Wireshark.

## 3. Results

The terminal output showed:
- 5 packets transmitted.
- 5 packets received.
- 0% packet loss.
- Average round-trip time: 44.737 ms.
- Minimum round-trip time: 43.531 ms.
- Maximum round-trip time: 47.161 ms.

Wireshark showed Echo Request and Echo Reply traffic between the local host `192.168.1.3` and `8.8.8.8`.

## 4. ICMP Packet Observations

- ICMP Echo Request uses Type 8.
- ICMP Echo Reply uses Type 0.
- ICMP is carried directly within IP and does not use TCP or UDP port numbers.
- The observed outgoing packet TTL was 64 and the reply TTL was 113. These are TTL values seen in the capture, not proof of the sender's original TTL.

## 5. Conclusion

The ping test received replies to all five Echo Requests, with no packet loss in this test. Wireshark inspection demonstrated the corresponding ICMP request and reply messages and provided practical experience identifying ICMP packet types.

## 6. Evidence

Add the supporting screenshots to `screenshots/ICMP/`:
- Terminal output from `ping -c 5 8.8.8.8`.
- Wireshark packet list showing Echo Requests and Echo Replies.
- Expanded ICMP packet details showing Type and Code.

---
**Project:** Network Traffic Analysis | **Tool:** Wireshark
