# HTTP Investigation Report

## Project 01 – Network Traffic Analysis

| Detail | Observation |
|---|---|
| Tool | Wireshark and Terminal |
| Test command | `curl -v http://neverssl.com` |
| Destination port | 80 |
| HTTP result | `HTTP/1.1 200 OK` |

## 1. Objective

Generate and inspect an HTTP request and response to understand the structure of HTTP communication and identify information visible in an unencrypted HTTP exchange.

## 2. Method

The following command was run in Terminal:

```bash
curl -v http://neverssl.com
```

The resulting traffic was inspected in Wireshark.

## 3. Findings

| Frame | Observation |
|---|---|
| 929 | HTTP request: `GET / HTTP/1.1` |
| 940 | HTTP response: `HTTP/1.1 200 OK` |

Recorded connection details:
- Host: `neverssl.com`
- Client IP: `192.168.1.3`
- Server IP: `34.223.124.45`
- Destination port: `80`
- Server header: `Apache/2.4.68`
- Content type: `text/html`
- Content length: `3961`

The response body was inspected using Wireshark's reassembled HTTP data.

## 4. Security Observation

Ordinary HTTP does not encrypt the request or response. Consequently, HTTP headers and response content may be readable to an observer who can capture the traffic. HTTPS uses TLS to protect application data in transit.

## 5. Conclusion

The test demonstrated an HTTP GET request and a successful HTTP 200 response. Packet inspection showed how HTTP request and response headers and the returned HTML content can be examined in Wireshark.

## 6. Evidence

Add the supporting screenshots to `screenshots/HTTP/`:
- Terminal output from the curl command.
- Frame 929 showing the HTTP GET request.
- Frame 940 showing the HTTP 200 OK response.
- Reassembled HTTP response body.

---
**Project:** Network Traffic Analysis | **Tool:** Wireshark
