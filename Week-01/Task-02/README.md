# Week 01 — Task 02: Networking Fundamentals

## Overview

This task covers two beginner-level TryHackMe rooms:

1. [What is Networking?](https://tryhackme.com/room/whatisnetworking)
2. [Introductory Networking](https://tryhackme.com/room/introtonetworking)

Together, these rooms introduce computer networks, the Internet, device addressing, network communication models, encapsulation, TCP/IP, and command-line tools used to troubleshoot connectivity and investigate domain names.

---

# Room 1: What is Networking?

[Open the TryHackMe room](https://tryhackme.com/room/whatisnetworking)

## 1. Understanding Networks

A network is a group of two or more devices connected so that they can communicate and share information or resources. In computing, networked devices can include computers, laptops, mobile phones, servers, security cameras, and smart devices.

Networks are important because they allow devices to exchange data and access shared services. Networking is also a foundation of cybersecurity because systems communicate over networks and security teams need to understand that communication to identify suspicious or unauthorised activity.

## 2. The Internet

The Internet is a global network made up of many smaller interconnected networks. These networks communicate using agreed standards and protocols.

The room introduces the distinction between:

- **Private networks:** Networks used within a home, organisation, or other limited environment.
- **Public networks:** Networks that provide connectivity beyond a private environment. The Internet is the largest example.

The room also introduces the historical development of the Internet, including ARPANET, which began in the late 1960s, and the World Wide Web, created by Tim Berners-Lee.

The Internet and the World Wide Web are related but are not the same thing: the Internet is the underlying global network, while the Web is a service that operates over it.

## 3. Identifying Devices on a Network

Devices need addresses so that data can be sent to the correct destination. The room introduces two important identifiers: IP addresses and MAC addresses.

### IP addresses

An IP (Internet Protocol) address is a logical address used to identify a device on an IP network.

**IPv4**
- Uses 32 bits.
- Is commonly written as four decimal sections separated by dots.
- Each section is called an **octet**.
- Example: `192.168.1.10`.
- Provides approximately 4.29 billion possible addresses.

**IPv6**
- Uses 128 bits.
- Was developed to provide a much larger address space.
- Is written in hexadecimal groups separated by colons.

IP addresses can be public or private:

- **Private IP address:** Used for communication inside a private network. Private addresses are not directly routed across the public Internet.
- **Public IP address:** Used for communication across the Internet and is assigned through an Internet service provider or other network provider.

A home or office network may use private addresses internally while multiple devices share a public address when accessing the Internet, commonly through Network Address Translation (NAT).

### MAC addresses

A MAC (Media Access Control) address identifies a network interface at the data-link level. It is commonly represented as six hexadecimal pairs, for example:

`a4:c3:f0:85:ac:2d`

A MAC address is associated with a network interface. The room explains that the first part can identify the manufacturer and the remaining part identifies the interface.

### MAC address spoofing

MAC spoofing means changing or impersonating the MAC address presented by a network interface. The room's interactive scenario demonstrates a network that allows one device through based on its MAC address. By making another device present the permitted MAC address, the access-control mechanism can be fooled.

**Security lesson:** MAC addresses should not be treated as strong authentication. They can be spoofed, so organisations should use stronger access-control and authentication mechanisms rather than relying on MAC filtering alone.

## 4. Ping and ICMP

Ping is a basic utility for testing whether another host appears reachable over an IP network and for measuring round-trip response time.

Ping uses **ICMP (Internet Control Message Protocol)**. It commonly sends an ICMP Echo Request and waits for an ICMP Echo Reply.

Examples:

```bash
ping 10.10.10.10
ping 8.8.8.8
```

The output can help identify:
- Whether a destination responds to the request.
- Round-trip time.
- Packet loss.

A failed ping does not always prove that a host is offline. A firewall or network policy may block ICMP while other services remain reachable.

## 5. Key Learning from Room 1

- A network connects devices so they can communicate.
- The Internet connects many smaller networks.
- IP addresses provide logical addressing.
- MAC addresses identify network interfaces on a local network.
- IPv4 and IPv6 are two versions of IP addressing.
- MAC spoofing can bypass weak MAC-based access controls.
- Ping uses ICMP to test reachability and measure response time.

---

# Room 2: Introductory Networking

[Open the TryHackMe room](https://tryhackme.com/room/introtonetworking)

## 1. The OSI Model

The OSI (Open Systems Interconnection) model is a seven-layer reference model used to understand how network communication works. Each layer has a different responsibility and provides services to the layer above it.

| Layer | Name | Main responsibility | Examples / concepts |
|---:|---|---|---|
| 7 | Application | Provides network services to applications | HTTP, FTP, DNS |
| 6 | Presentation | Formats, translates, encrypts, or compresses data | Data encoding, encryption |
| 5 | Session | Establishes and manages communication sessions | Session management |
| 4 | Transport | Provides end-to-end transport and selects TCP or UDP | TCP, UDP, ports |
| 3 | Network | Handles logical addressing and routing | IP, routers |
| 2 | Data Link | Handles local physical addressing and frame delivery; detects transmission errors | Ethernet, MAC addresses, switches |
| 1 | Physical | Transmits raw bits as electrical, optical, or radio signals | Cables, connectors, radio signals |

### Layer explanations

**Layer 7 — Application:** Provides network-related services to software applications. It is the layer closest to the user.

**Layer 6 — Presentation:** Ensures that data is represented in a format the receiving system can understand. It can handle data translation, encryption, and compression.

**Layer 5 — Session:** Establishes, manages, and coordinates communication sessions between systems.

**Layer 4 — Transport:** Manages communication between endpoints. It uses transport protocols such as TCP and UDP.

**Layer 3 — Network:** Uses logical IP addresses to identify destinations and determine how packets should travel between networks.

**Layer 2 — Data Link:** Uses MAC addresses for local network delivery. It organises data into frames and performs error detection.

**Layer 1 — Physical:** Sends and receives raw bits through the physical network medium.

A useful way to remember the OSI layers from Layer 7 down to Layer 1 is to create a mnemonic, such as: **All People Seem To Need Data Processing**.

## 2. TCP and UDP

The Transport layer commonly uses two protocols: TCP and UDP.

### TCP — Transmission Control Protocol

TCP is connection-oriented. Before data transfer, the two endpoints establish a connection using a three-way handshake.

The handshake is:

1. **SYN:** The client requests to start a connection.
2. **SYN-ACK:** The server acknowledges the request and sends its own synchronisation request.
3. **ACK:** The client acknowledges the server's response.

After the handshake, TCP provides reliable, ordered delivery. It uses acknowledgements and retransmission to recover data that is lost or corrupted.

TCP is useful when accurate and complete delivery is important, such as web sessions, file transfers, and email communication.

### UDP — User Datagram Protocol

UDP is connectionless. It does not establish a connection with a TCP-style three-way handshake and does not provide TCP's delivery guarantees or ordering.

UDP has less overhead and can be useful when speed and low delay are important, such as live audio/video, voice communication, and some real-time applications. Applications may handle reliability themselves when needed.

## 3. Encapsulation and De-encapsulation

**Encapsulation** is the process of adding protocol information as data moves down the networking layers before transmission.

The room describes the data names used at different OSI layers:

| OSI layer | Data unit |
|---|---|
| Layers 7, 6 and 5 | Data |
| Layer 4 | Segment (TCP) or Datagram (UDP) |
| Layer 3 | Packet |
| Layer 2 | Frame |
| Layer 1 | Bits |

Headers are added as data moves down the stack. The Network layer header includes logical addressing information such as source and destination IP addresses. The Transport layer header includes transport information such as source and destination ports. The Data Link layer adds local network addressing and a trailer used for error detection.

**De-encapsulation** is the reverse process. When the receiving device gets the bits, it processes the information up the layers and removes the relevant headers and trailer until the original data reaches the receiving application.

These processes allow devices with different hardware and operating systems to communicate using common networking standards.

## 4. The TCP/IP Model

The TCP/IP model describes the protocol suite used for real-world network communication. The room presents the original four-layer model:

| TCP/IP layer | Main function | Rough OSI correspondence |
|---|---|---|
| Application | Application-level network services, data representation, and session-related functions | OSI Layers 5, 6 and 7 |
| Transport | End-to-end communication using TCP or UDP | OSI Layer 4 |
| Internet | Logical addressing and routing between networks | OSI Layer 3 |
| Network Interface | Local network delivery and physical transmission | OSI Layers 1 and 2 |

Some learning resources show a five-layer version by separating the Network Interface layer into Data Link and Physical. The four-layer version is the model covered in this room.

### TCP/IP in practice

TCP/IP is a suite of protocols rather than just a diagram. TCP helps provide reliable communication between endpoints, while IP addresses and routes packets toward their destinations.

The TCP three-way handshake establishes a connection before reliable TCP data transfer begins. The sequence is SYN, SYN-ACK, and ACK.

## 5. Networking Tool: Ping

The Introductory Networking room revisits Ping as a practical connectivity tool.

Example:

```bash
ping tryhackme.com
```

Ping uses ICMP Echo Requests and Echo Replies. It can help determine whether a destination responds and how long packets take to make a round trip.

The room also introduces command options for changing the output. On Linux, `-v` is commonly used for verbose output where supported by the utility.

## 6. Networking Tool: Traceroute

Traceroute is used to identify the intermediate network hops between the source computer and a destination.

Linux example:

```bash
traceroute tryhackme.com
```

Windows example:

```powershell
tracert tryhackme.com
```

Each hop represents a router or other network device that responds along the path. Traceroute helps troubleshoot routing problems and identify where traffic may be delayed or stopped.

The room notes that Windows `tracert` uses ICMP by default, while the traditional Unix/Linux traceroute commonly uses UDP probes by default. Options can change the probe method.

## 7. Networking Tool: WHOIS

WHOIS is a query tool used to retrieve publicly available domain registration information.

Example:

```bash
whois example.com
```

Depending on the domain registry and privacy settings, a WHOIS result may contain:
- Registrar information.
- Domain registration and expiry dates.
- Nameserver information.
- Registrant or administrative contact details, where publicly available.

WHOIS is useful in domain research and OSINT. However, privacy protection and redaction may hide personal information.

## 8. Networking Tool: DIG and DNS

DNS (Domain Name System) translates human-readable domain names into IP addresses and provides other domain-related records.

For example, DNS helps a computer find the IP address associated with a domain such as `tryhackme.com`.

### DNS resolution flow

The room explains this general lookup sequence:

1. The computer checks its local **Hosts file** for a manually configured domain-to-IP mapping.
2. It checks its local DNS cache.
3. If no answer is available, it sends the query to a **recursive DNS resolver**.
4. If the resolver does not have a cached answer, it queries a **root name server**.
5. The root server directs it to the relevant **Top-Level Domain (TLD) server**, such as the server responsible for `.com`.
6. The TLD server directs it to the domain's **authoritative name server**.
7. The authoritative server provides the requested DNS record, and the resolver returns the answer to the client.

The recursive resolver may cache the answer to make later lookups faster.

### DNS server roles

- **Recursive resolver:** Receives the client's query and obtains the answer, using its cache or querying other DNS servers.
- **Root name server:** Directs queries toward the correct TLD name servers.
- **TLD name server:** Handles a domain extension such as `.com` or `.org` and directs queries to authoritative servers.
- **Authoritative name server:** Stores the DNS records for a domain and provides authoritative answers.

### Using DIG

The `dig` command can be used to query DNS servers manually.

Example:

```bash
dig example.com
dig example.com @8.8.8.8
```

The second command sends the query to the specified DNS server.

Important parts of the output include:
- **ANSWER SECTION:** Contains the DNS answer returned by the server.
- **TTL (Time To Live):** Indicates how long a DNS record may remain in cache before it should be queried again.

DNS TTL values are measured in seconds. For example, 24 hours is:

`24 × 60 × 60 = 86400 seconds`

## 9. Key Learning from Room 2

- The OSI model explains networking through seven layers.
- The TCP/IP model groups networking functions into four layers in the version covered by the room.
- TCP provides connection-oriented, reliable delivery; UDP provides connectionless transport with lower overhead.
- Encapsulation adds protocol information before transmission; de-encapsulation processes and removes it at the receiver.
- Ping checks reachability using ICMP.
- Traceroute displays the path traffic takes through intermediate network hops.
- WHOIS provides domain registration information.
- DNS resolves domain names, while DIG allows manual DNS queries and inspection of records and TTL values.

---

# Overall Learning Outcomes

After studying these two rooms, I developed a foundation in:

1. Understanding what networks and the Internet are.
2. Differentiating private and public IP addresses.
3. Understanding IPv4, IPv6, MAC addresses, and MAC spoofing.
4. Explaining the seven OSI layers and the four TCP/IP layers.
5. Understanding TCP, UDP, and the TCP three-way handshake.
6. Describing encapsulation and de-encapsulation.
7. Using basic network utilities such as Ping, Traceroute, WHOIS, and DIG.
8. Understanding how DNS resolution works and how TTL supports DNS caching.

These concepts provide a foundation for further study of network administration, network troubleshooting, penetration testing, and defensive cybersecurity.

## References

- [TryHackMe — What is Networking?](https://tryhackme.com/room/whatisnetworking)
- [TryHackMe — Introductory Networking](https://tryhackme.com/room/introtonetworking)

---

*This report documents the topics covered in the two TryHackMe rooms. Room-specific interactive flags and account completion evidence are not included because they are unique to the learner's session.*
