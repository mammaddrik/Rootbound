<p align="center">
  <img src="../../media/images/Linux/Day-12/image_01.png" alt="RootBound-Day-12">
</p>

# Day 12 — Networking

## Table of Contents

- [Day 12 — Networking](#day-12--networking)
  - [Table of Contents](#table-of-contents)
  - [Networking Fundamentals](#networking-fundamentals)
    - [Understanding Computer Networks](#understanding-computer-networks)
      - [Why Computer Networks Are Important](#why-computer-networks-are-important)
      - [Types of Computer Networks](#types-of-computer-networks)
      - [Network Topologies](#network-topologies)
      - [Basic Network Components](#basic-network-components)
      - [Client-Server and Peer-to-Peer Networks](#client-server-and-peer-to-peer-networks)
      - [Basic Network Communication in Linux](#basic-network-communication-in-linux)
    - [Understanding Network Models](#understanding-network-models)
      - [The OSI Model](#the-osi-model)
      - [Understanding the TCP/IP Model](#understanding-the-tcpip-model)
      - [OSI vs. TCP/IP](#osi-vs-tcpip)
      - [Understanding Data Encapsulation](#understanding-data-encapsulation)
      - [Understanding Networking Data Units](#understanding-networking-data-units)
    - [Understanding Network Protocols](#understanding-network-protocols)
      - [Internet Protocol (IP)](#internet-protocol-ip)
      - [Transmission Control Protocol (TCP)](#transmission-control-protocol-tcp)
      - [User Datagram Protocol (UDP)](#user-datagram-protocol-udp)
      - [TCP vs. UDP](#tcp-vs-udp)
      - [Internet Control Message Protocol (ICMP)](#internet-control-message-protocol-icmp)
      - [Hypertext Transfer Protocol (HTTP)](#hypertext-transfer-protocol-http)
      - [Hypertext Transfer Protocol Secure (HTTPS)](#hypertext-transfer-protocol-secure-https)
      - [Domain Name System (DNS)](#domain-name-system-dns)
      - [Dynamic Host Configuration Protocol (DHCP)](#dynamic-host-configuration-protocol-dhcp)
      - [Secure Shell (SSH)](#secure-shell-ssh)
      - [File Transfer Protocols](#file-transfer-protocols)
      - [Common Network Protocols and Ports](#common-network-protocols-and-ports)
      - [How Network Protocols Work Together](#how-network-protocols-work-together)
    - [Understanding Network Ports and Sockets](#understanding-network-ports-and-sockets)
      - [Understanding IP Addresses and Ports](#understanding-ip-addresses-and-ports)
      - [Port Number Categories](#port-number-categories)
      - [Understanding Network Sockets](#understanding-network-sockets)
      - [Types of Sockets](#types-of-sockets)
      - [Understanding Socket Addresses](#understanding-socket-addresses)
      - [Understanding Listening and Established Sockets](#understanding-listening-and-established-sockets)
      - [Inspecting Ports and Sockets in Linux](#inspecting-ports-and-sockets-in-linux)
      - [Understanding Port Conflicts](#understanding-port-conflicts)
      - [Understanding Localhost and Loopback Sockets](#understanding-localhost-and-loopback-sockets)
      - [TCP and UDP Port Binding](#tcp-and-udp-port-binding)
      - [Summary of Networking Fundamentals](#summary-of-networking-fundamentals)
      - [Best Practices](#best-practices)
      - [Additional Resources](#additional-resources)
  - [TCP/IP and IP Addressing](#tcpip-and-ip-addressing)
    - [Understanding the TCP/IP Model](#understanding-the-tcpip-model-1)
    - [Understanding IPv4 and IPv6](#understanding-ipv4-and-ipv6)
    - [Understanding Subnetting and CIDR](#understanding-subnetting-and-cidr)
    - [Understanding Public and Private IP Addresses](#understanding-public-and-private-ip-addresses)
    - [Inspecting IP Addresses and Network Interfaces](#inspecting-ip-addresses-and-network-interfaces)
  - [Network Interfaces and Ethernet](#network-interfaces-and-ethernet)
    - [Understanding Network Interfaces](#understanding-network-interfaces)
    - [Managing Network Interfaces](#managing-network-interfaces)
    - [Understanding MAC Addresses](#understanding-mac-addresses)
    - [Understanding Ethernet](#understanding-ethernet)
    - [Understanding ARP and RARP](#understanding-arp-and-rarp)
  - [Network Configuration](#network-configuration)
    - [Understanding Network Configuration](#understanding-network-configuration)
    - [Configuring IP Addresses](#configuring-ip-addresses)
    - [Configuring Network Routes](#configuring-network-routes)
    - [Understanding Default Gateways](#understanding-default-gateways)
    - [Managing Network Configuration with NetworkManager](#managing-network-configuration-with-networkmanager)
  - [DHCP](#dhcp)
    - [Understanding DHCP](#understanding-dhcp)
    - [Understanding the DHCP Process](#understanding-the-dhcp-process)
    - [Managing DHCP Clients](#managing-dhcp-clients)
    - [Understanding DHCP Reservations](#understanding-dhcp-reservations)
  - [IP Routing](#ip-routing)
    - [Understanding IP Routing](#understanding-ip-routing)
    - [Inspecting the Routing Table](#inspecting-the-routing-table)
    - [Managing Static Routes](#managing-static-routes)
    - [Understanding Packet Forwarding](#understanding-packet-forwarding)
  - [DNS](#dns)
    - [Understanding the Domain Name System](#understanding-the-domain-name-system)
    - [Understanding DNS Records](#understanding-dns-records)
    - [Understanding DNS Resolution](#understanding-dns-resolution)
    - [Configuring DNS on Linux](#configuring-dns-on-linux)
    - [Troubleshooting DNS Issues](#troubleshooting-dns-issues)
  - [Netfilter and Firewall Management](#netfilter-and-firewall-management)
    - [Understanding Netfilter](#understanding-netfilter)
    - [Understanding iptables](#understanding-iptables)
    - [Understanding nftables](#understanding-nftables)
    - [Managing Firewall Rules](#managing-firewall-rules)
    - [Understanding UFW and firewalld](#understanding-ufw-and-firewalld)
  - [SSH and Remote Access](#ssh-and-remote-access)
    - [Understanding SSH](#understanding-ssh)
    - [Connecting to Remote Systems](#connecting-to-remote-systems)
    - [Managing SSH Keys](#managing-ssh-keys)
    - [Configuring the SSH Server](#configuring-the-ssh-server)
    - [Securing SSH Connections](#securing-ssh-connections)
  - [Network File Transfer](#network-file-transfer)
    - [Transferring Files with SCP](#transferring-files-with-scp)
    - [Transferring Files with SFTP](#transferring-files-with-sftp)
    - [Synchronizing Files with rsync](#synchronizing-files-with-rsync)
    - [Understanding FTP and TFTP](#understanding-ftp-and-tftp)
  - [Network Troubleshooting and Monitoring](#network-troubleshooting-and-monitoring)
    - [Testing Connectivity with ping](#testing-connectivity-with-ping)
    - [Tracing Routes with traceroute](#tracing-routes-with-traceroute)
    - [Inspecting Connections with ss](#inspecting-connections-with-ss)
    - [Inspecting Network Traffic](#inspecting-network-traffic)
    - [Monitoring Network Usage](#monitoring-network-usage)
  - [Practical Exercises](#practical-exercises)

---


## Networking Fundamentals

Networking is one of the fundamental components of modern operating systems and computer infrastructure. It allows computers, servers, virtual machines, and other devices to communicate with each other, exchange information, and access shared resources.

In Linux, networking is essential for many system administration tasks, including remote server management, software installation, file sharing, service communication, security configuration, and troubleshooting connectivity problems.

Understanding networking fundamentals helps system administrators identify how data moves between devices, how communication protocols work, and how network services communicate with other systems.

### Understanding Computer Networks

A computer network is a collection of interconnected devices that communicate and exchange data through wired or wireless communication technologies.

These devices may include:

- Desktop computers and laptops.
- Servers and virtual machines.
- Routers and switches.
- Firewalls and network gateways.
- Wireless access points.
- Printers and network storage devices.
- Internet of Things (IoT) devices.

Devices communicate through network interfaces using standardized protocols that define how data is transmitted, received, and interpreted.

#### Why Computer Networks Are Important

Computer networks provide several important capabilities:

**1. Resource Sharing**

Networks allow multiple devices to access shared resources such as files, printers, storage systems, and applications.

For example, multiple Linux servers can access a shared storage system instead of maintaining separate copies of the same data.

**2. Communication**

Networks enable communication between users, applications, and systems through technologies such as email, messaging, remote terminals, and video conferencing.

**3. Centralized Management**

Administrators can manage multiple systems remotely instead of accessing every machine physically.

For example, SSH allows administrators to connect to remote Linux servers and execute commands.

**4. Data Exchange**

Applications and services can exchange information over a network using protocols such as HTTP, HTTPS, FTP, and SSH.

**5. Scalability**

Networks allow organizations to add new devices, servers, and services without requiring every system to operate independently.

**6. Remote Access**

Users and administrators can access resources located in different geographical locations through private networks, VPNs, and the Internet.

#### Types of Computer Networks

Computer networks are commonly categorized according to their geographical coverage and purpose.

| Network Type | Description | Example |
|---|---|---|
| PAN | Personal Area Network | Bluetooth devices |
| LAN | Local Area Network | Office network |
| WLAN | Wireless Local Area Network | Wi-Fi network |
| CAN | Campus Area Network | University network |
| MAN | Metropolitan Area Network | City-wide network |
| WAN | Wide Area Network | Internet |

**Personal Area Network (PAN)**

A PAN connects devices within a very small geographical area, usually around an individual.

Examples include:

- Connecting a smartphone to wireless headphones.
- Connecting a laptop to a Bluetooth mouse.
- Sharing an Internet connection through a mobile hotspot.

**Local Area Network (LAN)**

A LAN connects devices within a limited geographical area, such as a home, office, or building.

Characteristics:

- Usually provides high-speed communication.
- Is commonly managed by a single organization or individual.
- Uses Ethernet or Wi-Fi technologies.
- Can operate independently of the Internet.

Example:

A Linux server, several workstations, and a network printer connected through an office switch form a LAN.

**Wireless Local Area Network (WLAN)**

A WLAN provides local network connectivity through wireless communication technologies, most commonly Wi-Fi.

Wireless access points allow devices to connect without physical Ethernet cables.

**Campus Area Network (CAN)**

A CAN connects multiple LANs across a larger organization or campus.

For example, a university may connect networks in different buildings through a high-speed backbone.

**Metropolitan Area Network (MAN)**

A MAN connects networks across a city or metropolitan region.

It is commonly used by service providers, government organizations, and large institutions.

**Wide Area Network (WAN)**

A WAN connects networks across large geographical distances, potentially between countries and continents.

The Internet is the most well-known example of a global WAN.

#### Network Topologies

Network topology describes how devices and communication links are physically or logically arranged within a network.

Common network topologies include:

**1. Bus Topology**

All devices share a single communication cable.

Characteristics:

- Simple physical design.
- Requires less cabling.
- A failure in the main cable can affect the entire network.
- Is rarely used in modern Ethernet networks.

**2. Star Topology**

All devices connect to a central device, usually a network switch or wireless access point.

Characteristics:

- Easy to manage and expand.
- Failure of one endpoint cable usually affects only that device.
- Failure of the central device can affect the entire network segment.
- Common in modern LAN environments.

**3. Ring Topology**

Devices are connected in a circular arrangement, with each device connected to neighboring devices.

Characteristics:

- Data follows a defined path around the ring.
- Some implementations use token-based communication.
- A link or device failure can disrupt communication unless redundancy mechanisms exist.

**4. Mesh Topology**

Devices connect through multiple communication paths.

Characteristics:

- Provides redundancy.
- Can improve fault tolerance.
- Requires more connections and configuration.
- Common in wireless mesh networks and resilient infrastructure.

**5. Tree Topology**

Multiple star networks are connected through a hierarchical structure.

It is commonly used in enterprise networks where access switches connect to distribution and core network layers.

#### Basic Network Components

Understanding network components is essential for working with Linux systems and troubleshooting connectivity.

**Network Interface Card (NIC)**

A NIC is a hardware or virtual component that allows a device to connect to a network.

In Linux, network interfaces can be inspected using:

```bash
ip link show

ip -br link
```

Common interface names include:

```text
eth0
ens33
enp0s3
wlan0
wlp2s0
lo
```

The exact naming convention depends on the system and its configuration.

**Switch**

A network switch connects devices within a LAN and forwards Ethernet frames based on destination MAC addresses.

Modern Ethernet switches commonly operate at Layer 2 of the OSI model, although Layer 3 switches can also perform IP routing.

**Router**

A router connects different IP networks and forwards packets according to its routing table.

For example, a home router commonly connects a private LAN to an Internet service provider.

**Firewall**

A firewall controls network traffic according to configured security rules.

It can allow, reject, or drop connections based on addresses, ports, protocols, connection states, and other criteria.

**Access Point**

A wireless access point allows wireless devices to connect to a network through Wi-Fi.

**Modem**

A modem provides communication with an Internet service provider through a particular access technology, such as cable or DSL.

Some devices combine modem, router, switch, firewall, and wireless access point functionality.

#### Client-Server and Peer-to-Peer Networks

Two common network communication architectures are client-server and peer-to-peer.

**Client-Server Architecture**

In a client-server architecture, clients request services or resources from centralized servers.

For example:

- A web browser requests a webpage from a web server.
- An SSH client connects to an SSH server.
- A Linux workstation retrieves files from an NFS server.
- A DNS resolver requests information from a DNS server.

The server listens for incoming requests and provides the requested service.

**Peer-to-Peer Architecture**

In a peer-to-peer (P2P) network, devices can communicate and share resources directly without relying on a single centralized server for every operation.

Each peer can act as both a client and a server.

Examples include:

- BitTorrent.
- Distributed file-sharing systems.
- Some decentralized communication applications.

#### Basic Network Communication in Linux

Linux provides several commands for inspecting network configuration and connectivity.

**Display Network Interfaces**

```bash
ip link show
```

**Display IP Addresses**

```bash
ip addr show
```

**Display the Routing Table**

```bash
ip route show
```

**Display Network Connections**

```bash
ss -tuln
```

**Test Network Connectivity**

```bash
ping -c 4 8.8.8.8
```

These commands provide a starting point for understanding the network configuration of a Linux system.

---

### Understanding Network Models

Network models describe how communication takes place between devices by dividing networking operations into separate layers.

Each layer has specific responsibilities and interacts with the layers above and below it.

Network models make it easier to understand, design, troubleshoot, and implement communication systems.

The two most important networking models are:

- OSI Model.
- TCP/IP Model.

#### The OSI Model

The Open Systems Interconnection (OSI) model is a conceptual framework developed by the International Organization for Standardization (ISO).

It divides network communication into seven layers.

Each layer performs specific functions and provides services to the layer above it.

The seven OSI layers are:

| Layer | Name | Main Responsibility |
|---|---|---|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data representation and encryption |
| 5 | Session | Managing communication sessions |
| 4 | Transport | End-to-end communication |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Frames and MAC addressing |
| 1 | Physical | Transmission of raw bits |

**Layer 1 — Physical Layer**

The Physical Layer is responsible for transmitting raw bits over a physical communication medium.

It defines electrical, optical, and radio transmission characteristics.

Responsibilities include:

- Physical transmission of bits.
- Cable and connector specifications.
- Signal encoding.
- Transmission rates.
- Physical network interfaces.

Examples:

- Ethernet cables.
- Fiber-optic cables.
- Radio signals.
- Physical network ports.

**Layer 2 — Data Link Layer**

The Data Link Layer provides communication between devices on the same local network segment.

It organizes transmitted data into frames and uses hardware addressing, commonly MAC addresses.

Responsibilities include:

- Frame creation and processing.
- MAC addressing.
- Local network communication.
- Error detection at the frame level.
- Media access control.

Examples:

- Ethernet.
- Wi-Fi MAC.
- VLAN tagging.
- ARP, which supports IPv4 address-to-MAC resolution on local networks.

Common Linux tools:

```bash
ip link show

ip neigh show

ethtool eth0
```

**Layer 3 — Network Layer**

The Network Layer is responsible for logical addressing and routing packets between different networks.

Its main responsibilities include:

- IP addressing.
- Packet forwarding.
- Routing decisions.
- Network path selection.
- Fragmentation behavior where applicable.

Examples:

- IPv4.
- IPv6.
- ICMP.
- IPsec.

Common Linux commands:

```bash
ip addr show

ip route show

ping -c 4 8.8.8.8
```

**Layer 4 — Transport Layer**

The Transport Layer provides communication between applications running on different devices.

It uses port numbers to identify application endpoints.

Its responsibilities include:

- End-to-end data delivery.
- Segmentation and reassembly.
- Flow control where supported.
- Reliability where supported.
- Connection management.

The two most important transport protocols are:

- TCP (Transmission Control Protocol).
- UDP (User Datagram Protocol).

Examples:

- TCP port 22 for SSH.
- TCP port 443 for HTTPS.
- UDP port 53 for DNS queries, commonly.
- TCP port 53 for DNS operations requiring TCP.

**Layer 5 — Session Layer**

The Session Layer is responsible for establishing, managing, and terminating communication sessions between applications.

Its conceptual responsibilities include:

- Session establishment.
- Session management.
- Session termination.
- Synchronization and recovery points.

In modern networking implementations, these responsibilities are often handled by application protocols and libraries rather than a separate OSI session layer.

**Layer 6 — Presentation Layer**

The Presentation Layer describes how data is represented and interpreted between communicating systems.

Its responsibilities include:

- Data encoding.
- Data serialization.
- Character representation.
- Data compression.
- Data encryption and decryption.

Examples of technologies associated with these functions include:

- UTF-8.
- JSON.
- XML.
- ASN.1.
- TLS encryption functions.

These technologies do not necessarily operate exclusively at OSI Layer 6; the OSI model is a conceptual classification.

**Layer 7 — Application Layer**

The Application Layer provides network services used directly by applications.

It defines how applications communicate and exchange information.

Examples include:

- HTTP and HTTPS.
- DNS.
- SSH.
- FTP.
- SMTP.
- DHCP.
- SNMP.

Linux applications interact with these protocols through sockets and networking libraries.

#### Understanding the TCP/IP Model

The TCP/IP model describes the protocol architecture used by the Internet and most modern IP networks.

Unlike the seven-layer OSI model, the commonly used four-layer TCP/IP model groups some OSI responsibilities together.

| TCP/IP Layer | Corresponding OSI Layers | Main Responsibility |
|---|---|---|
| Application | 5, 6, 7 | Application-level communication |
| Transport | 4 | End-to-end communication |
| Internet | 3 | IP addressing and routing |
| Network Access | 1, 2 | Local network communication |

**Application Layer**

Provides protocols and services used by applications.

Examples:

- HTTP.
- HTTPS.
- DNS.
- SSH.
- FTP.
- SMTP.

**Transport Layer**

Provides communication between application endpoints.

Main protocols:

- TCP.
- UDP.

**Internet Layer**

Handles logical addressing and packet routing between networks.

Main protocols:

- IPv4.
- IPv6.
- ICMP.

**Network Access Layer**

Handles communication over the local network and the underlying transmission medium.

Examples:

- Ethernet.
- Wi-Fi.
- Network interface technologies.

#### OSI vs. TCP/IP

The OSI model is primarily a conceptual reference model, while TCP/IP describes the practical protocol architecture used by the Internet.

| Feature | OSI Model | TCP/IP Model |
|---|---|---|
| Number of Layers | 7 | Commonly 4 |
| Purpose | Reference model | Protocol architecture |
| Development | ISO | DARPA research |
| Layer Separation | More detailed | More practical grouping |
| Usage | Education and troubleshooting | Real-world networking |

Both models are useful for understanding how network communication works.

#### Understanding Data Encapsulation

Data encapsulation describes how each networking layer adds its own control information when data is transmitted.

As data moves down the network stack, each layer may add a header and, at some layers, a trailer.

For example, when a client sends an HTTPS request:

1. The application creates application data.
2. The transport layer adds a TCP header.
3. The Internet layer adds an IP header.
4. The network access layer creates an Ethernet frame.
5. The physical medium transmits the resulting bits.

The reverse process occurs when the receiving system processes the incoming data.

This process is known as decapsulation.

A simplified representation:

```text
Application Data
       |
       v
+----------------------+
| TCP Header           |
| Application Data     |
+----------------------+
       |
       v
+----------------------+
| IP Header            |
| TCP Header           |
| Application Data     |
+----------------------+
       |
       v
+----------------------+
| Ethernet Header      |
| IP Packet            |
| Ethernet Trailer     |
+----------------------+
       |
       v
   Physical Medium
```

#### Understanding Networking Data Units

Different networking layers use different names for the data they process.

| Layer | Data Unit |
|---|---|
| Application | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Internet / Network | Packet |
| Data Link | Frame |
| Physical | Bits |

These names help describe how information is structured as it moves through the network stack.

---

### Understanding Network Protocols

A network protocol is a set of rules that defines how devices communicate and exchange information over a network.

Protocols specify how data is formatted, transmitted, received, interpreted, and sometimes secured.

Without standardized protocols, devices and applications would not be able to communicate reliably.

Protocols operate at different networking layers and serve different purposes.

#### Internet Protocol (IP)

The Internet Protocol is responsible for logical addressing and packet delivery between networks.

It provides the foundation for communication across IP networks.

Two major versions are:

**IPv4**

Uses 32-bit addresses, commonly written in dotted-decimal notation.

Example:

```text
192.168.1.10
```

**IPv6**

Uses 128-bit addresses, written in hexadecimal notation.

Example:

```text
2001:db8::10
```

IP is a connectionless, best-effort protocol. It does not guarantee that packets arrive, arrive in order, or arrive only once.

Reliable delivery, when required, is provided by higher-level protocols such as TCP.

#### Transmission Control Protocol (TCP)

TCP is a connection-oriented transport protocol that provides reliable, ordered byte-stream communication.

Before exchanging application data, TCP normally establishes a connection through a three-way handshake.

The handshake consists of:

1. SYN — The client requests a connection.
2. SYN-ACK — The server acknowledges and responds.
3. ACK — The client acknowledges the response.

Simplified representation:

```text
Client                    Server
  |                         |
  | -------- SYN ---------> |
  |                         |
  | <----- SYN-ACK -------- |
  |                         |
  | -------- ACK ---------> |
  |                         |
  |     Connection Ready    |
```

TCP provides:

- Reliable data delivery.
- Ordered byte-stream delivery.
- Retransmission of lost data.
- Flow control.
- Congestion control.
- Connection establishment and termination.

Common applications include:

- SSH.
- HTTPS.
- SMTP.
- SFTP.
- Many database connections.

#### User Datagram Protocol (UDP)

UDP is a connectionless transport protocol that provides a lightweight way to send datagrams between applications.

Unlike TCP, UDP does not establish a connection through a handshake and does not guarantee delivery or ordering.

Characteristics:

- Low protocol overhead.
- No built-in retransmission.
- No built-in delivery guarantee.
- No connection establishment.
- Suitable for applications that can tolerate loss or implement their own reliability mechanisms.

Common applications include:

- DNS queries.
- DHCP.
- Voice and video communication.
- Online gaming.
- Real-time streaming.
- QUIC transport, which runs over UDP.

#### TCP vs. UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Built-in | Not guaranteed |
| Ordering | Ordered byte stream | No ordering guarantee |
| Retransmission | Supported | Not provided by UDP itself |
| Header Size | Minimum 20 bytes | 8 bytes |
| Communication | Byte stream | Datagrams |
| Common Usage | SSH, HTTPS, SMTP | DNS, DHCP, VoIP |

Neither protocol is universally better. The appropriate choice depends on application requirements.

#### Internet Control Message Protocol (ICMP)

ICMP is used by IP networks to communicate control information and report network-related errors.

It is not a transport protocol like TCP or UDP.

Common ICMP functions include:

- Reporting destination unreachable conditions.
- Reporting time exceeded conditions.
- Supporting network diagnostics.
- Providing echo request and echo reply messages.

The `ping` command commonly uses ICMP Echo Request and Echo Reply messages.

Example:

```bash
ping -c 4 8.8.8.8
```

ICMPv6 provides corresponding control and diagnostic functionality for IPv6 and also supports essential IPv6 operations such as Neighbor Discovery.

#### Hypertext Transfer Protocol (HTTP)

HTTP is an application-layer protocol used for communication between clients and web servers.

It follows a request-response communication model.

Common HTTP methods include:

- GET — Retrieve a resource.
- POST — Submit data.
- PUT — Create or replace a resource.
- PATCH — Partially modify a resource.
- DELETE — Remove a resource.
- HEAD — Retrieve response headers without the response body.
- OPTIONS — Discover communication options supported by a resource.

Example:

```bash
curl -I http://example.com
```

This command displays the HTTP response headers.

#### Hypertext Transfer Protocol Secure (HTTPS)

HTTPS is HTTP communication protected by TLS (Transport Layer Security).

TLS provides:

- Encryption.
- Server authentication through certificates.
- Data integrity.
- Protection against certain network attacks.

HTTPS commonly uses TCP port 443.

Modern HTTP/3 uses QUIC over UDP rather than TCP, while still using TLS 1.3 security mechanisms.

#### Domain Name System (DNS)

DNS translates human-readable domain names into information such as IP addresses.

For example:

```text
example.com -> 93.184.216.34
```

DNS commonly uses:

- UDP port 53 for ordinary queries.
- TCP port 53 when required, including many large responses and zone transfers.

DNS is covered in detail in the DNS section of this day.

#### Dynamic Host Configuration Protocol (DHCP)

DHCP automatically provides network configuration to clients.

A DHCP server can assign:

- IP addresses.
- Subnet masks or prefix lengths.
- Default gateways.
- DNS server addresses.
- Lease durations.
- Additional network configuration options.

DHCP for IPv4 commonly uses:

- UDP port 67 for servers.
- UDP port 68 for clients.

#### Secure Shell (SSH)

SSH provides encrypted remote access and secure communication between systems.

It is commonly used by Linux administrators to manage remote servers.

Common SSH functionality includes:

- Remote command execution.
- Interactive remote shells.
- Secure file transfer.
- Port forwarding.
- Public-key authentication.

SSH commonly uses TCP port 22.

#### File Transfer Protocols

Several protocols are used to transfer files across networks.

**FTP**

FTP is a file transfer protocol that traditionally uses separate control and data connections.

Traditional FTP does not encrypt credentials or transferred data.

**SFTP**

SFTP provides secure file transfer over SSH.

It is not simply FTP protected by TLS; it is a separate protocol.

**TFTP**

TFTP is a lightweight file transfer protocol commonly used in specialized environments such as network booting and device configuration.

It does not provide authentication or encryption by itself.

**SCP**

SCP is a secure file-copy mechanism based on SSH. Modern OpenSSH implementations use the SFTP protocol by default for the `scp` command unless legacy SCP mode is explicitly requested.

#### Common Network Protocols and Ports

A port number identifies an application endpoint within a transport protocol.

The following table lists commonly encountered network services.

| Protocol | Transport | Default Port | Purpose |
|---|---|---:|---|
| HTTP | TCP | 80 | Web communication |
| HTTPS | TCP | 443 | Secure web communication |
| SSH | TCP | 22 | Secure remote access |
| FTP | TCP | 20, 21 | File transfer |
| SFTP | TCP | 22 | Secure file transfer over SSH |
| DNS | UDP/TCP | 53 | Domain name resolution |
| DHCP | UDP | 67, 68 | Dynamic IP configuration |
| SMTP | TCP | 25 | Mail transfer |
| Submission | TCP | 587 | Email submission |
| IMAP | TCP | 143 | Email access |
| IMAPS | TCP | 993 | Secure email access |
| POP3 | TCP | 110 | Email retrieval |
| POP3S | TCP | 995 | Secure email retrieval |
| NTP | UDP | 123 | Time synchronization |
| SNMP | UDP | 161, 162 | Network management |
| LDAP | TCP/UDP | 389 | Directory services |
| LDAPS | TCP | 636 | LDAP over TLS |
| SMB | TCP | 445 | File and printer sharing |
| RDP | TCP/UDP | 3389 | Remote desktop |

Port numbers are defaults, not mandatory values. Services can be configured to use different ports.

#### How Network Protocols Work Together

Network communication usually involves multiple protocols working together.

Consider opening a website through HTTPS:

1. DNS resolves the domain name into an IP address.
2. IP determines how packets reach the destination.
3. TCP establishes a connection when HTTP/1.1 or HTTP/2 is used over TCP.
4. TLS establishes a secure communication channel.
5. HTTP exchanges requests and responses.
6. Ethernet or Wi-Fi carries frames across the local network.

For HTTP/3, QUIC operates over UDP and incorporates transport and TLS functionality.

This example demonstrates that network communication is not performed by a single protocol. Multiple protocols cooperate to deliver application data.

---

### Understanding Network Ports and Sockets

Network ports and sockets are essential concepts for understanding how applications communicate over IP networks.

An IP address identifies a network interface or host endpoint, while a transport-layer port identifies a particular application endpoint on that host.

Sockets provide the programming interface through which applications send and receive network data.

#### Understanding IP Addresses and Ports

An IP address identifies a network endpoint.

A port number identifies a transport-layer endpoint associated with an application.

For example:

```text
192.168.1.20:22
```

This represents an IPv4 address and port number.

The address identifies the destination host, while port `22` commonly identifies the SSH service.

For IPv6, square brackets are commonly used when displaying an address together with a port:

```text
[2001:db8::20]:443
```

Port numbers are 16-bit unsigned values, so their numerical range is:

```text
0 - 65535
```

#### Port Number Categories

The Internet Assigned Numbers Authority (IANA) divides port numbers into three major categories.

**1. System Ports (Well-Known Ports)**

Range:

```text
0 - 1023
```

These ports are assigned to widely used standard services.

Examples:

- Port 22 — SSH.
- Port 53 — DNS.
- Port 80 — HTTP.
- Port 443 — HTTPS.

On many Linux systems, binding to ports below 1024 requires root privileges or the appropriate capability, such as `CAP_NET_BIND_SERVICE`.

**2. User Ports (Registered Ports)**

Range:

```text
1024 - 49151
```

These ports are registered for particular applications and services.

Examples:

- Port 3306 — MySQL.
- Port 5432 — PostgreSQL.
- Port 8080 — Common alternative HTTP port.

These assignments do not prevent administrators from configuring other applications to use the same numbers in private environments.

**3. Dynamic and Private Ports (Ephemeral Ports)**

Range:

```text
49152 - 65535
```

This range is designated for dynamic and private use.

Operating systems commonly allocate ephemeral ports automatically for outgoing connections.

For example, when a Linux client connects to a web server, it may use:

```text
Client: 192.168.1.20:52341
Server: 93.184.216.34:443
```

Here, `52341` is an example of a temporary client-side port.

The actual ephemeral port range used by Linux is configurable and can differ from the IANA range.

Inspect the configured Linux ephemeral port range:

```bash
cat /proc/sys/net/ipv4/ip_local_port_range
```

#### Understanding Network Sockets

A socket is a communication endpoint used by an application to exchange data.

In Linux, sockets are exposed through the socket API and are represented by file descriptors inside processes.

Applications use socket operations to:

- Create communication endpoints.
- Bind endpoints to local addresses and ports.
- Listen for incoming connections.
- Accept incoming connections.
- Establish outgoing connections.
- Send and receive data.
- Close connections.

The `socket()` system call creates a socket.

Other important socket-related system calls include:

- `bind()`
- `listen()`
- `accept()`
- `connect()`
- `send()`
- `recv()`
- `sendto()`
- `recvfrom()`
- `shutdown()`
- `close()`

#### Types of Sockets

Linux supports several socket types.

**1. Stream Sockets (SOCK_STREAM)**

Stream sockets provide reliable, ordered, bidirectional byte-stream communication.

They are commonly used with TCP.

Characteristics:

- Connection-oriented communication.
- Reliable data delivery through TCP.
- Ordered byte-stream delivery.
- No preservation of application message boundaries.

Common applications:

- SSH.
- HTTPS over TCP.
- Database connections.

**2. Datagram Sockets (SOCK_DGRAM)**

Datagram sockets provide message-oriented communication.

They are commonly used with UDP.

Characteristics:

- Connectionless communication.
- Individual datagrams.
- No built-in delivery guarantee.
- No built-in ordering guarantee.

Common applications:

- DNS queries.
- DHCP.
- Real-time communication.

**3. Raw Sockets (SOCK_RAW)**

Raw sockets allow applications to interact with lower-level network protocols and construct or inspect certain protocol packets.

They are used by specialized network tools and diagnostic applications.

Examples:

- Some implementations of `ping`.
- Network packet analyzers.
- Network testing utilities.

Raw socket access generally requires elevated privileges or appropriate Linux capabilities.

**4. Unix Domain Sockets**

Unix domain sockets provide communication between processes on the same machine.

Unlike Internet sockets, they do not require IP addresses or network ports.

They can use filesystem paths or abstract socket names on Linux.

Examples:

```text
/run/docker.sock
/run/systemd/private
```

Unix domain sockets are commonly used for communication between local applications and system services.

#### Understanding Socket Addresses

A socket address contains the information required to identify a communication endpoint.

For an IPv4 TCP socket, the endpoint includes:

- IP address.
- Port number.
- Transport protocol.

For example:

```text
192.168.1.20:22
```

A complete TCP connection is commonly identified by a combination of:

- Source IP address.
- Source port.
- Destination IP address.
- Destination port.
- Transport protocol.

This combination is often called the five-tuple.

Example:

```text
Protocol:      TCP
Source IP:     192.168.1.20
Source Port:   52341
Destination:   93.184.216.34
Dest. Port:    443
```

Multiple connections can use the same server IP address and destination port as long as their connection identifiers remain distinct.

#### Understanding Listening and Established Sockets

Network services commonly create listening sockets to accept incoming connections.

For example, an SSH server listens on TCP port 22.

When a client connects, the server accepts the connection and creates a connected socket for communication with that client.

Common socket states include:

| State | Description |
|---|---|
| LISTEN | Waiting for incoming connections |
| ESTABLISHED | Connection is active |
| SYN-SENT | Connection request has been sent |
| SYN-RECV | Connection request has been received |
| FIN-WAIT-1 | Waiting for connection termination |
| FIN-WAIT-2 | Waiting for the remote side to close |
| TIME-WAIT | Waiting before fully releasing connection state |
| CLOSE-WAIT | Waiting for the local application to close |
| LAST-ACK | Waiting for the final acknowledgment |
| CLOSED | Connection is closed |

These states are especially important when diagnosing connection problems.

#### Inspecting Ports and Sockets in Linux

Linux provides several tools for inspecting network ports and sockets.

**Using ss**

The `ss` command displays socket information and is the preferred modern replacement for many common `netstat` operations.

Display all listening TCP and UDP sockets:

```bash
ss -tuln
```

Options:

- `-t` — Display TCP sockets.
- `-u` — Display UDP sockets.
- `-l` — Display listening sockets.
- `-n` — Display numerical addresses and ports.

Display all TCP connections:

```bash
ss -tan
```

Display established TCP connections:

```bash
ss -tan state established
```

Display processes associated with sockets:

```bash
sudo ss -tulpn
```

Filter connections by port:

```bash
sudo ss -tulpn 'sport = :22'
```

**Using lsof**

The `lsof` command displays open files, including network sockets.

Display network connections:

```bash
sudo lsof -i
```

Display listening network sockets:

```bash
sudo lsof -i -P -n | grep LISTEN
```

Inspect a particular port:

```bash
sudo lsof -i :22
```

**Using fuser**

The `fuser` command identifies processes using particular files or network sockets.

Example:

```bash
sudo fuser -v 22/tcp
```

This can help identify which process is using a TCP port.

#### Understanding Port Conflicts

A port conflict occurs when two applications attempt to bind to the same incompatible local address and port combination.

For example, if an SSH server already listens on TCP port 22, another application may fail when attempting to bind to the same address and port.

A typical error may look like:

```text
Address already in use
```

To investigate:

1. Identify the port used by the application.
2. Inspect listening sockets using `ss`.
3. Identify the process using `lsof` or `fuser`.
4. Inspect the service configuration.
5. Resolve the conflict by changing the configuration or stopping the conflicting service when appropriate.

Example:

```bash
sudo ss -tulpn

sudo lsof -i :8080
```

Do not terminate an unknown process simply because it is using a particular port. Identify the service and understand its role first.

#### Understanding Localhost and Loopback Sockets

The loopback interface allows a system to communicate with itself without sending traffic through an external network interface.

The common loopback addresses are:

```text
IPv4: 127.0.0.1
IPv6: ::1
```

The hostname `localhost` commonly resolves to one or both addresses.

Applications can listen specifically on loopback addresses to restrict access to the local machine.

For example:

```text
127.0.0.1:5432
```

A database listening on this address accepts connections through the local loopback interface rather than directly through external network interfaces.

By comparison:

```text
0.0.0.0:8080
```

For an IPv4 listening socket, this generally means the application listens on all available IPv4 interfaces.

For IPv6, `::` is commonly used as the unspecified address, but dual-stack behavior depends on system configuration.

Binding to all interfaces can expose a service to additional networks, so it should be configured carefully.

#### TCP and UDP Port Binding

TCP and UDP use separate transport namespaces.

For example, an application can use TCP port 53 while another application uses UDP port 53.

These are different transport endpoints.

A service can also bind to a specific IP address instead of listening on every available interface.

This is useful when an application should only be accessible through a particular network.

#### Summary of Networking Fundamentals

| Concept | Description |
|---|---|
| Computer Network | Connected devices exchanging data |
| LAN | Network within a limited geographical area |
| WAN | Network connecting distant locations |
| Network Topology | Physical or logical network arrangement |
| OSI Model | Seven-layer conceptual networking model |
| TCP/IP Model | Practical Internet protocol architecture |
| Encapsulation | Adding protocol information to data |
| IP | Logical addressing and packet delivery |
| TCP | Reliable, ordered byte-stream transport |
| UDP | Connectionless datagram transport |
| ICMP | Network control and diagnostic messages |
| Port | Identifies a transport-layer application endpoint |
| Socket | Communication endpoint used by applications |
| Unix Domain Socket | Local inter-process communication endpoint |
| Ephemeral Port | Temporary port commonly used by clients |

#### Best Practices

- Understand the OSI and TCP/IP models before troubleshooting complex network problems.
- Learn the purpose of common network protocols and their default ports.
- Distinguish between IP addresses, MAC addresses, port numbers, and sockets.
- Use `ip` and `ss` as primary tools for inspecting Linux networking.
- Avoid exposing services on all network interfaces unless necessary.
- Investigate port conflicts before stopping or terminating processes.
- Use encrypted protocols such as SSH and HTTPS whenever possible.
- Understand the difference between TCP reliability and UDP datagram delivery.
- Remember that a service's default port can be changed through its configuration.
- Practice network troubleshooting in a controlled virtual environment.

#### Additional Resources

- [The Open Systems Interconnection (OSI) Model — ISO](https://www.iso.org/)
- [Internet Protocol Specifications — RFC 791](https://www.rfc-editor.org/rfc/rfc791)
- [Transmission Control Protocol — RFC 9293](https://www.rfc-editor.org/rfc/rfc9293)
- [User Datagram Protocol — RFC 768](https://www.rfc-editor.org/rfc/rfc768)
- [Internet Control Message Protocol — RFC 792](https://www.rfc-editor.org/rfc/rfc792)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [Linux ip Manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux ss Manual](https://man7.org/linux/man-pages/man8/ss.8.html)
- [Linux socket Manual](https://man7.org/linux/man-pages/man7/socket.7.html)

---

## TCP/IP and IP Addressing

### Understanding the TCP/IP Model

### Understanding IPv4 and IPv6

### Understanding Subnetting and CIDR

### Understanding Public and Private IP Addresses

### Inspecting IP Addresses and Network Interfaces

---

## Network Interfaces and Ethernet

### Understanding Network Interfaces

### Managing Network Interfaces

### Understanding MAC Addresses

### Understanding Ethernet

### Understanding ARP and RARP

---

## Network Configuration

### Understanding Network Configuration

### Configuring IP Addresses

### Configuring Network Routes

### Understanding Default Gateways

### Managing Network Configuration with NetworkManager

---

## DHCP

### Understanding DHCP

### Understanding the DHCP Process

### Managing DHCP Clients

### Understanding DHCP Reservations

---

## IP Routing

### Understanding IP Routing

### Inspecting the Routing Table

### Managing Static Routes

### Understanding Packet Forwarding

---

## DNS

### Understanding the Domain Name System

### Understanding DNS Records

### Understanding DNS Resolution

### Configuring DNS on Linux

### Troubleshooting DNS Issues

---

## Netfilter and Firewall Management

### Understanding Netfilter

### Understanding iptables

### Understanding nftables

### Managing Firewall Rules

### Understanding UFW and firewalld

---

## SSH and Remote Access

### Understanding SSH

### Connecting to Remote Systems

### Managing SSH Keys

### Configuring the SSH Server

### Securing SSH Connections

---

## Network File Transfer

### Transferring Files with SCP

### Transferring Files with SFTP

### Synchronizing Files with rsync

### Understanding FTP and TFTP

---

## Network Troubleshooting and Monitoring

### Testing Connectivity with ping

### Tracing Routes with traceroute

### Inspecting Connections with ss

### Inspecting Network Traffic

### Monitoring Network Usage

---

## Practical Exercises

---

**Goal:** Develop practical skills in understanding network fundamentals, configuring network interfaces, managing IP addressing and routing, troubleshooting connectivity, and securing Linux network services.

<p align="right">
  <a href="../Day-11/README.md">← Day 11</a>
  &nbsp; | &nbsp;
  <a href="../Day-13/README.md">Day 13 →</a>
  &nbsp; | &nbsp;
  <a href="#day-12--networking">Back to top ↑</a>
</p>
