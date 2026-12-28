# Computer Networks — Interview Notes

By **Rishab Kumar** — final-year BCA student, CIMAGE Professional College, Patna.

## OSI model (7 layers)
| Layer | Name | Job | Example |
|---|---|---|---|
| 7 | Application | User-facing protocols | HTTP, DNS, FTP, SMTP |
| 6 | Presentation | Encoding, encryption, compression | SSL/TLS, JPEG |
| 5 | Session | Start/manage/end sessions | NetBIOS, RPC |
| 4 | Transport | End-to-end delivery, ports | TCP, UDP |
| 3 | Network | Routing between networks, IP addresses | IP, routers |
| 2 | Data Link | Frames, MAC addresses, error detection | Ethernet, switches |
| 1 | Physical | Bits over cable/air | Cables, hubs, Wi-Fi radio |

Memory trick (top to bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

## TCP vs UDP
| Point | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Guaranteed, ordered delivery | No guarantee, may lose/duplicate packets |
| Speed | Slower (overhead) | Faster |
| Use cases | Web (HTTP), email, file transfer | Video streaming, online games, DNS, VoIP |

TCP 3-way handshake: **SYN → SYN-ACK → ACK**.

## HTTP basics
- HTTP is a request-response protocol; HTTPS = HTTP + TLS encryption.
- Common methods: `GET` (read), `POST` (create), `PUT` (replace), `PATCH` (partial update), `DELETE` (remove).
- Status codes: `200` OK, `201` Created, `301` Moved Permanently, `400` Bad Request, `401` Unauthorized, `403` Forbidden, `404` Not Found, `500` Internal Server Error.
- HTTP is stateless — cookies/sessions/tokens (like JWT) keep login state.

## DNS
- DNS converts domain names (github.com) into IP addresses.
- Steps: browser cache → OS cache → recursive resolver → root server → TLD server → authoritative server → IP returned.
- Record types: `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail), `TXT` (verification text).

## IP addressing
- IPv4: 32-bit, written as 4 numbers (192.168.1.1). IPv6: 128-bit, hexadecimal.
- Private IP ranges: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 — used inside home/office networks.
- NAT lets many private IPs share one public IP (your home router does this).
- MAC address: hardware address of a network card, works at Data Link layer; IP address is logical and can change.

## Important terms
- **Bandwidth:** maximum data rate of a link. **Latency:** delay for data to travel.
- **Switch:** connects devices in one network using MAC addresses. **Router:** connects different networks using IP addresses.
- **Firewall:** filters traffic by rules to block unwanted access.
- **VPN:** encrypted tunnel over the internet for private communication.
- **Load balancer:** distributes traffic across servers so none is overloaded.

## What happens when you type a URL and press Enter?
1. Browser checks cache, then asks DNS for the IP address.
2. TCP connection opens (3-way handshake); for HTTPS, TLS handshake follows.
3. Browser sends an HTTP GET request.
4. Server processes it and returns HTML/CSS/JavaScript.
5. Browser renders the page and fetches extra resources (images, scripts).

## Interview questions
1. **Difference between TCP and UDP?** — TCP is reliable and connection-oriented; UDP is fast and connectionless. Use TCP for web/email, UDP for streaming/games.
2. **What is the OSI model and why is it used?** — A 7-layer reference model that separates networking jobs so protocols and devices can work together.
3. **HTTP vs HTTPS?** — HTTPS adds TLS encryption and server identity verification; HTTP sends data in plain text.
4. **What is DNS?** — The phonebook of the internet: it maps domain names to IP addresses.
5. **Difference between a switch and a router?** — Switch works inside one network (MAC), router connects networks (IP).
6. **What is a MAC address vs IP address?** — MAC is fixed hardware identity (Layer 2); IP is logical, assigned by network (Layer 3).
7. **Explain the TCP 3-way handshake.** — SYN, SYN-ACK, ACK — both sides agree to start and sync sequence numbers.
8. **What does a 404 error mean?** — The server is reachable but the requested resource does not exist.
