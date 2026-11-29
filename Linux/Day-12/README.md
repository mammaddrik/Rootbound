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
      - [Application Layer](#application-layer)
      - [Transport Layer](#transport-layer)
      - [Internet Layer](#internet-layer)
      - [Network Access Layer](#network-access-layer)
      - [How TCP/IP Communication Works](#how-tcpip-communication-works)
      - [TCP/IP Encapsulation](#tcpip-encapsulation)
      - [IP Addressing Fundamentals](#ip-addressing-fundamentals)
    - [Understanding IPv4 and IPv6](#understanding-ipv4-and-ipv6)
      - [Understanding IPv4](#understanding-ipv4)
      - [IPv4 Address Structure](#ipv4-address-structure)
      - [IPv4 Address Classes](#ipv4-address-classes)
      - [IPv4 Address Types](#ipv4-address-types)
      - [Understanding Special IPv4 Addresses](#understanding-special-ipv4-addresses)
      - [Understanding IPv6](#understanding-ipv6)
      - [IPv6 Address Shortening](#ipv6-address-shortening)
      - [IPv6 Address Types](#ipv6-address-types)
      - [IPv4 vs. IPv6](#ipv4-vs-ipv6)
      - [Dual-Stack Networking](#dual-stack-networking)
      - [Inspecting IPv4 and IPv6 Addresses in Linux](#inspecting-ipv4-and-ipv6-addresses-in-linux)
    - [Understanding Subnetting and CIDR](#understanding-subnetting-and-cidr)
      - [Understanding Subnet Masks](#understanding-subnet-masks)
      - [Understanding CIDR Notation](#understanding-cidr-notation)
      - [Calculating Network Addresses](#calculating-network-addresses)
      - [Subnetting Example: Dividing a /24 Network](#subnetting-example-dividing-a-24-network)
      - [Understanding Variable Length Subnet Masking (VLSM)](#understanding-variable-length-subnet-masking-vlsm)
      - [Understanding IPv6 Prefix Lengths](#understanding-ipv6-prefix-lengths)
      - [Subnetting Tools in Linux](#subnetting-tools-in-linux)
    - [Understanding Public and Private IP Addresses](#understanding-public-and-private-ip-addresses)
      - [Understanding Public IP Addresses](#understanding-public-ip-addresses)
      - [Understanding Private IPv4 Addresses](#understanding-private-ipv4-addresses)
      - [Network Address Translation (NAT)](#network-address-translation-nat)
      - [Private IPv6 Addressing](#private-ipv6-addressing)
      - [Understanding Loopback Addresses](#understanding-loopback-addresses)
      - [Understanding Link-Local Addresses](#understanding-link-local-addresses)
      - [Identifying Public and Private Addresses in Linux](#identifying-public-and-private-addresses-in-linux)
    - [Inspecting IP Addresses and Network Interfaces](#inspecting-ip-addresses-and-network-interfaces)
      - [Understanding Network Interfaces](#understanding-network-interfaces)
      - [Inspecting Network Interfaces with ip](#inspecting-network-interfaces-with-ip)
      - [Understanding Interface States](#understanding-interface-states)
      - [Managing Network Interfaces](#managing-network-interfaces)
      - [Assigning IP Addresses with ip](#assigning-ip-addresses-with-ip)
      - [Understanding MAC Addresses](#understanding-mac-addresses)
      - [Understanding MAC Address Types](#understanding-mac-address-types)
      - [Understanding ARP and Neighbor Discovery](#understanding-arp-and-neighbor-discovery)
      - [Understanding Network Interface Naming](#understanding-network-interface-naming)
      - [Inspecting Interface Statistics](#inspecting-interface-statistics)
      - [Understanding Network Configuration Tools](#understanding-network-configuration-tools)
      - [Understanding Persistent and Temporary Network Configuration](#understanding-persistent-and-temporary-network-configuration)
      - [Troubleshooting Network Interface Problems](#troubleshooting-network-interface-problems)
      - [Summary of TCP/IP and IP Addressing](#summary-of-tcpip-and-ip-addressing)
      - [Best Practices](#best-practices-1)
      - [Additional Resources](#additional-resources-1)
  - [Network Interfaces and Ethernet](#network-interfaces-and-ethernet)
    - [Understanding Network Interfaces](#understanding-network-interfaces-1)
    - [Managing Network Interfaces](#managing-network-interfaces-1)
    - [Understanding MAC Addresses](#understanding-mac-addresses-1)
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

TCP/IP and IP addressing are fundamental concepts in computer networking. They define how devices identify each other, exchange packets, and communicate across local and remote networks.

Every device participating in an IP network requires an appropriate network configuration, which commonly includes an IP address, subnet mask or prefix length, default gateway, and DNS server addresses.

Linux provides several tools for inspecting and managing network configuration, including `ip`, `ipcalc`, `nmcli`, and `networkctl`.

Understanding TCP/IP and IP addressing is essential for configuring Linux servers, managing network interfaces, troubleshooting connectivity problems, and understanding how data travels across networks.

### Understanding the TCP/IP Model

The TCP/IP model is the foundation of modern computer networking and the Internet. It describes how data is exchanged between devices through a collection of communication protocols.

TCP/IP stands for Transmission Control Protocol / Internet Protocol. Although these are two important protocols in the architecture, TCP/IP also includes many other protocols responsible for addressing, routing, transport, and application communication.

The commonly used TCP/IP model consists of four layers:

| Layer | Main Responsibility | Examples |
|---|---|---|
| Application | Application-level communication | HTTP, HTTPS, DNS, SSH |
| Transport | End-to-end communication | TCP, UDP |
| Internet | Logical addressing and routing | IPv4, IPv6, ICMP |
| Network Access | Local network communication | Ethernet, Wi-Fi |

#### Application Layer

The Application Layer provides network services and communication protocols used by applications.

It allows software to exchange information without directly managing the underlying network transmission process.

Common application-layer protocols include:

- HTTP — Transfers web resources.
- HTTPS — Provides encrypted HTTP communication.
- DNS — Resolves domain names into network information.
- SSH — Provides secure remote access.
- SMTP — Transfers email messages.
- DHCP — Automatically provides network configuration.
- FTP — Transfers files between systems.
- NTP — Synchronizes system clocks.

For example, when a user opens a website, the browser communicates with a web server using HTTP or HTTPS.

The application layer prepares the data that will be transmitted through the lower networking layers.

#### Transport Layer

The Transport Layer provides communication between applications running on different devices.

It identifies application endpoints using port numbers and provides different communication mechanisms depending on the selected protocol.

The two primary transport protocols are:

**Transmission Control Protocol (TCP)**

TCP is connection-oriented and provides reliable, ordered byte-stream communication.

Its main characteristics include:

- Connection establishment through a three-way handshake.
- Reliable data delivery.
- Ordered data transmission.
- Retransmission of lost data.
- Flow control.
- Congestion control.
- Connection termination.

TCP is commonly used by applications that require reliable communication, such as SSH, HTTPS over TCP, and database connections.

**User Datagram Protocol (UDP)**

UDP is a connectionless transport protocol that sends independent datagrams without guaranteeing delivery or ordering.

Its characteristics include:

- No connection establishment.
- Low protocol overhead.
- No built-in retransmission.
- No built-in delivery guarantee.
- No built-in ordering guarantee.

UDP is commonly used by DNS, DHCP, real-time communication, and streaming applications.

#### Internet Layer

The Internet Layer is responsible for logical addressing and packet delivery across interconnected networks.

Its main responsibilities include:

- IP addressing.
- Packet forwarding.
- Routing between networks.
- Packet fragmentation behavior where applicable.
- Identifying communication errors through supporting protocols.

Important protocols include:

- IPv4.
- IPv6.
- ICMP.
- ICMPv6.

The Internet Layer allows devices located on different networks to communicate without requiring a direct physical connection.

Routers operate primarily at this layer when forwarding IP packets.

#### Network Access Layer

The Network Access Layer handles communication between devices on the same local network and the transmission of data over the underlying network medium.

Its responsibilities include:

- Ethernet and Wi-Fi communication.
- MAC addressing.
- Frame transmission.
- Local network access.
- Physical transmission of data.

Common technologies include:

- Ethernet.
- Wireless LAN (Wi-Fi).
- VLANs.
- Network interface hardware.

#### How TCP/IP Communication Works

Consider a Linux client connecting to a remote web server.

The communication process can be simplified into the following steps:

1. The client resolves the server's domain name using DNS.
2. The application prepares an HTTP or HTTPS request.
3. The transport layer uses TCP or UDP, depending on the application protocol.
4. The Internet Layer adds IP addressing information.
5. The Network Access Layer prepares the data for local network transmission.
6. Routers forward packets toward the destination network.
7. The receiving system processes the incoming data through its networking layers.
8. The application receives and processes the request.

For HTTPS over TCP, the process also includes establishing a TCP connection and negotiating TLS security before exchanging protected HTTP data.

For HTTP/3, QUIC operates over UDP and provides transport and security functionality.

#### TCP/IP Encapsulation

Encapsulation is the process of adding protocol-specific information as data moves down the networking stack.

Each layer prepares its data for the next layer.

A simplified representation is:

```text
Application Data
       |
       v
+-------------------------+
| TCP Header              |
| Application Data        |
+-------------------------+
       |
       v
+-------------------------+
| IP Header               |
| TCP Segment             |
+-------------------------+
       |
       v
+-------------------------+
| Ethernet Header         |
| IP Packet               |
| Ethernet Trailer        |
+-------------------------+
       |
       v
Physical Network Medium
```

The resulting data units are commonly called:

| Layer | Data Unit |
|---|---|
| Application | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Internet | Packet |
| Network Access | Frame |

At the receiving system, the reverse process is called decapsulation.

#### IP Addressing Fundamentals

An IP address is a logical identifier assigned to a network interface.

It allows devices to identify communication endpoints and exchange packets across IP networks.

An IP address is associated with a network interface rather than permanently identifying a physical device.

A single Linux system can have multiple network interfaces, and each interface can have multiple IP addresses.

For example:

```text
Interface: eth0
IP Address: 192.168.1.20
Prefix: 24
Gateway: 192.168.1.1
```

This configuration indicates that the interface has an IPv4 address within the `192.168.1.0/24` network.

IP addresses are divided into two main versions:

- IPv4 — Uses 32-bit addresses.
- IPv6 — Uses 128-bit addresses.

Both versions are used to identify network interfaces and route packets across IP networks.

---

### Understanding IPv4 and IPv6

IP addressing is based on two major protocol versions: IPv4 and IPv6.

IPv4 was introduced as part of the original Internet Protocol architecture and remains widely used. IPv6 was developed to address the limitations of IPv4, particularly the limited address space.

#### Understanding IPv4

IPv4 uses 32-bit addresses.

An IPv4 address is commonly represented as four decimal numbers separated by periods.

Example:

```text
192.168.1.100
```

Each number represents an 8-bit section called an octet.

An octet can contain values from:

```text
0 - 255
```

An IPv4 address contains four octets:

```text
192 . 168 . 1 . 100
 |     |    |    |
 8-bit 8-bit 8-bit 8-bit
```

The total address size is:

```text
4 x 8 = 32 bits
```

The total number of possible IPv4 addresses is:

\[
2^{32} = 4,294,967,296
\]

However, not all addresses are available for ordinary public host assignment. Some are reserved for private networks, multicast, loopback, documentation, and other special purposes.

#### IPv4 Address Structure

An IPv4 address is logically divided into two parts:

- Network portion.
- Host portion.

The network portion identifies the IP network, while the host portion identifies an interface within that network.

The subnet mask or prefix length determines how many bits belong to the network portion.

Example:

```text
IP Address: 192.168.1.100
Subnet Mask: 255.255.255.0
CIDR Prefix: /24
```

In binary:

```text
IP Address:
11000000.10101000.00000001.01100100

Subnet Mask:
11111111.11111111.11111111.00000000
```

The first 24 bits represent the network portion.

The remaining 8 bits represent the host portion.

Therefore:

```text
Network Address: 192.168.1.0
Host Address:    192.168.1.100
Broadcast:       192.168.1.255
```

For a conventional IPv4 `/24` subnet, the first address identifies the network and the last address is the broadcast address.

#### IPv4 Address Classes

Historically, IPv4 addresses were divided into five address classes.

| Class | First Octet Range | Default Mask | Historical Purpose |
|---|---|---|---|
| A | 1–126 | 255.0.0.0 | Large networks |
| B | 128–191 | 255.255.0.0 | Medium networks |
| C | 192–223 | 255.255.255.0 | Small networks |
| D | 224–239 | N/A | Multicast |
| E | 240–255 | N/A | Experimental and reserved |

Important notes:

- `127.0.0.0/8` is reserved for loopback.
- `0.0.0.0/8` has special-purpose meanings.
- Classful addressing is obsolete for modern network allocation.
- Modern networks use CIDR instead of relying on traditional address classes.

Understanding address classes is useful for historical context, but subnetting should be performed using prefix lengths.

#### IPv4 Address Types

IPv4 addresses can be categorized according to their purpose.

**1. Unicast Addresses**

A unicast address identifies a single destination interface.

Most ordinary host communication uses unicast addressing.

Example:

```text
192.168.1.100
```

**2. Broadcast Addresses**

A broadcast address is used to send a packet to all hosts within an IPv4 broadcast domain.

For example, the directed broadcast address of:

```text
192.168.1.0/24
```

is:

```text
192.168.1.255
```

IPv4 also uses the limited broadcast address:

```text
255.255.255.255
```

**3. Multicast Addresses**

Multicast addresses identify groups of receivers.

The IPv4 multicast range is:

```text
224.0.0.0 - 239.255.255.255
```

Multicast allows one sender to transmit data to multiple interested receivers without sending a separate unicast packet to each receiver.

#### Understanding Special IPv4 Addresses

Several IPv4 ranges have special purposes.

| Address or Range | Purpose |
|---|---|
| 0.0.0.0 | Unspecified address in applicable contexts |
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | IPv4 link-local |
| 10.0.0.0/8 | Private addressing |
| 172.16.0.0/12 | Private addressing |
| 192.168.0.0/16 | Private addressing |
| 224.0.0.0/4 | Multicast |
| 255.255.255.255 | Limited broadcast |

The address `0.0.0.0` can also represent a default route when used in routing tables.

The IPv4 link-local range `169.254.0.0/16` is commonly used when a device cannot obtain an IPv4 configuration through DHCP and uses automatic link-local addressing.

#### Understanding IPv6

IPv6 uses 128-bit addresses.

It was designed to provide a significantly larger address space and improve several aspects of IP network architecture.

An IPv6 address is written using hexadecimal groups separated by colons.

Example:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

An IPv6 address contains eight groups, with each group representing 16 bits.

```text
8 x 16 = 128 bits
```

The total theoretical address space is:

\[
2^{128}
\]

This provides an extremely large number of possible addresses.

#### IPv6 Address Shortening

IPv6 supports two important shortening rules.

**Rule 1 — Remove Leading Zeros**

Leading zeros within a group can be omitted.

Example:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Becomes:

```text
2001:db8:0:0:0:ff00:42:8329
```

**Rule 2 — Replace Consecutive Zero Groups**

One consecutive sequence of zero groups can be replaced with `::`.

Example:

```text
2001:db8:0:0:0:ff00:42:8329
```

Becomes:

```text
2001:db8::ff00:42:8329
```

The `::` notation can only be used once in a single address because using it multiple times would make the number of omitted groups ambiguous.

#### IPv6 Address Types

IPv6 uses different address types for different communication purposes.

**1. Unicast**

A unicast address identifies a single interface.

Important unicast categories include:

- Global Unicast.
- Link-Local.
- Unique Local.
- Loopback.
- Unspecified.

**Global Unicast**

Global Unicast addresses are generally publicly routable IPv6 addresses.

The commonly allocated global unicast range is:

```text
2000::/3
```

Example:

```text
2001:4860:4860::8888
```

**Link-Local**

Link-local addresses are automatically configured for communication within a local network link.

The range is:

```text
fe80::/10
```

Link-local addresses are not forwarded by routers.

Linux interfaces commonly receive link-local IPv6 addresses automatically.

**Unique Local Addresses**

Unique Local Addresses are intended for private IPv6 communication.

Their range is:

```text
fc00::/7
```

In practical deployments, locally assigned Unique Local Addresses commonly use the `fd00::/8` portion.

**Loopback**

The IPv6 loopback address is:

```text
::1
```

It allows a system to communicate with itself.

**Unspecified Address**

The IPv6 unspecified address is:

```text
::
```

It represents the absence of a specified address and is used in particular protocol operations.

It must not be assigned as a normal unicast interface address.

**2. Multicast**

IPv6 multicast addresses identify groups of interfaces.

The multicast range is:

```text
ff00::/8
```

IPv6 uses multicast for several network functions, including Neighbor Discovery.

**3. Anycast**

An anycast address can be assigned to multiple interfaces.

Packets sent to an anycast destination are delivered to one of the associated interfaces, generally according to routing decisions.

Anycast is commonly used in distributed services such as DNS infrastructure.

Unlike IPv4, IPv6 does not use broadcast addressing.

#### IPv4 vs. IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32 bits | 128 bits |
| Address Format | Decimal | Hexadecimal |
| Address Separator | Periods | Colons |
| Address Space | Approximately 4.3 billion | \(2^{128}\) |
| Broadcast | Supported | Not supported |
| Multicast | Supported | Supported |
| Address Resolution | ARP | Neighbor Discovery |
| Header | Variable length | Fixed base header |
| Fragmentation | Routers and hosts | Source host only |
| Configuration | Manual or DHCP | SLAAC, DHCPv6, manual |
| NAT | Commonly used | Not inherently required |

IPv6 does not eliminate the need for firewalls or security controls. A globally routable IPv6 address should still be protected by appropriate network security policies.

#### Dual-Stack Networking

Dual-stack networking allows a device to operate with both IPv4 and IPv6 simultaneously.

For example:

```text
Interface: eth0

IPv4: 192.168.1.100/24
IPv6: 2001:db8:1::100/64
```

The operating system can communicate with IPv4 and IPv6 destinations according to available addresses, routes, DNS results, and application behavior.

Dual-stack networking is widely used during the transition from IPv4 to IPv6.

#### Inspecting IPv4 and IPv6 Addresses in Linux

Display all IP addresses:

```bash
ip addr show
```

Display only IPv4 addresses:

```bash
ip -4 addr show
```

Display only IPv6 addresses:

```bash
ip -6 addr show
```

Display addresses in a compact format:

```bash
ip -br addr
```

Test IPv4 connectivity:

```bash
ping -4 -c 4 8.8.8.8
```

Test IPv6 connectivity:

```bash
ping -6 -c 4 2001:4860:4860::8888
```

The IPv6 test requires a working IPv6 route and upstream connectivity.

---

### Understanding Subnetting and CIDR

Subnetting is the process of dividing a larger IP network into smaller logical networks called subnets.

It helps administrators organize networks, control broadcast domains, allocate IP addresses efficiently, and separate systems according to their roles or security requirements.

CIDR (Classless Inter-Domain Routing) is the addressing and routing method used to represent network prefixes without relying on traditional IPv4 address classes.

#### Understanding Subnet Masks

A subnet mask identifies which bits of an IPv4 address represent the network portion and which bits represent the host portion.

A subnet mask contains consecutive binary ones followed by consecutive binary zeros.

Example:

```text
IP Address:
192.168.1.100

Subnet Mask:
255.255.255.0
```

In binary:

```text
IP Address:
11000000.10101000.00000001.01100100

Subnet Mask:
11111111.11111111.11111111.00000000
```

The first 24 bits identify the network.

The remaining 8 bits identify the host portion.

#### Understanding CIDR Notation

CIDR notation represents a network using an IP address followed by a slash and a prefix length.

Example:

```text
192.168.1.100/24
```

The `/24` indicates that the first 24 bits are used for the network prefix.

The corresponding subnet mask is:

```text
255.255.255.0
```

Common CIDR prefixes include:

| CIDR | Subnet Mask | Total IPv4 Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /20 | 255.255.240.0 | 4,096 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /29 | 255.255.255.248 | 8 |
| /30 | 255.255.255.252 | 4 |
| /31 | 255.255.255.254 | 2 |
| /32 | 255.255.255.255 | 1 |

For conventional IPv4 subnets, the number of usable host addresses is generally:

\[
2^{(32-prefix)} - 2
\]

The subtraction accounts for the network and broadcast addresses.

There are important exceptions:

- `/31` can be used for point-to-point IPv4 links under RFC 3021, where both addresses are usable as endpoints.
- `/32` identifies a single IPv4 address and is commonly used for host routes.
- Special-purpose networks may have additional addressing rules.

#### Calculating Network Addresses

The network address is calculated by performing a bitwise AND operation between the IP address and subnet mask.

Example:

```text
IP Address:    192.168.1.100
Subnet Mask:   255.255.255.0
CIDR:          /24
```

The network address is:

```text
192.168.1.0
```

The broadcast address is:

```text
192.168.1.255
```

The conventional usable host range is:

```text
192.168.1.1 - 192.168.1.254
```

The total number of addresses is:

```text
2^(32 - 24) = 256
```

The conventional number of usable host addresses is:

```text
256 - 2 = 254
```

#### Subnetting Example: Dividing a /24 Network

Consider the following network:

```text
192.168.1.0/24
```

Suppose an organization needs four smaller subnets.

Borrowing two host bits creates four subnet combinations:

\[
2^2 = 4
\]

The new prefix becomes:

```text
/26
```

Each subnet contains:

\[
2^{32-26} = 64
\]

Total IPv4 addresses.

Each conventional subnet has 62 usable host addresses.

The resulting networks are:

| Subnet | Network Address | Usable Host Range | Broadcast |
|---|---|---|---|
| 1 | 192.168.1.0/26 | .1 – .62 | .63 |
| 2 | 192.168.1.64/26 | .65 – .126 | .127 |
| 3 | 192.168.1.128/26 | .129 – .190 | .191 |
| 4 | 192.168.1.192/26 | .193 – .254 | .255 |

This division creates four separate IPv4 broadcast domains when implemented as separate routed subnets or VLANs.

#### Understanding Variable Length Subnet Masking (VLSM)

VLSM allows different subnets within the same address allocation to use different prefix lengths.

This makes address allocation more efficient.

For example, an organization may require:

- A subnet for 100 devices.
- A subnet for 50 devices.
- A subnet for 20 devices.
- A point-to-point network between two routers.

Possible allocations from `192.168.10.0/24` are:

| Requirement | Network | Prefix | Conventional Usable Hosts |
|---|---|---|---:|
| 100 devices | 192.168.10.0 | /25 | 126 |
| 50 devices | 192.168.10.128 | /26 | 62 |
| 20 devices | 192.168.10.192 | /27 | 30 |
| 2 point-to-point endpoints | 192.168.10.224 | /31 | 2 |

The remaining addresses can be reserved for future use.

VLSM is useful in enterprise networks because different network segments rarely require the same number of addresses.

#### Understanding IPv6 Prefix Lengths

IPv6 also uses CIDR-style prefix notation.

Example:

```text
2001:db8:1234:1::100/64
```

The `/64` indicates that the first 64 bits identify the network prefix.

A common IPv6 LAN allocation is `/64`.

IPv6 subnetting differs from traditional IPv4 subnetting because IPv6 networks do not use broadcast addresses and generally do not reserve the first and last address of a subnet in the same way as conventional IPv4 networks.

A typical IPv6 `/64` contains:

\[
2^{64}
\]

Possible interface identifiers.

Other prefix sizes are used for routing, allocations, and specialized purposes.

#### Subnetting Tools in Linux

Linux provides tools for calculating and inspecting IP networks.

**Using ipcalc**

`ipcalc` can calculate network addresses, subnet masks, broadcast addresses, and host ranges.

Install it on Debian or Ubuntu:

```bash
sudo apt install ipcalc
```

On Fedora:

```bash
sudo dnf install ipcalc
```

Example:

```bash
ipcalc 192.168.1.100/24
```

Calculate a subnet using a specific prefix:

```bash
ipcalc 192.168.1.0/26
```

**Using sipcalc**

`sipcalc` is another command-line subnet calculation utility.

Example:

```bash
sipcalc 192.168.1.100/24
```

Package availability depends on the Linux distribution.

**Using ip**

The `ip` command can display configured network prefixes:

```bash
ip -4 addr show
```

Example output:

```text
inet 192.168.1.100/24 brd 192.168.1.255 scope global eth0
```

The `/24` indicates the configured network prefix.

---

### Understanding Public and Private IP Addresses

IP addresses can be categorized according to their scope and routing purpose.

One important distinction is between public and private IPv4 addresses.

Public IP addresses are generally globally reachable through Internet routing, while private IP addresses are intended for communication within private networks.

#### Understanding Public IP Addresses

A public IP address is an address that can be globally routed across the Internet, subject to routing policies and filtering.

Public addresses are commonly assigned by Internet service providers or allocated through organizations responsible for Internet address management.

They are used for services that need to communicate with systems outside a private network.

Examples include:

- Public web servers.
- Internet-facing mail servers.
- VPN gateways.
- Public DNS services.
- Cloud infrastructure.

A public IP address does not automatically make a service accessible. Firewalls, routing, NAT, and application configuration still determine whether connections are possible.

#### Understanding Private IPv4 Addresses

Private IPv4 addresses are reserved for use within private networks.

They are defined by RFC 1918.

The three private IPv4 ranges are:

| Private Range | CIDR | Address Range |
|---|---|---|
| Class A private block | 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
| Class B private block | 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
| Class C private block | 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

These addresses are not globally routed across the public Internet.

They are commonly used in:

- Home networks.
- Office networks.
- Enterprise infrastructure.
- Virtual machines.
- Container networks.
- Cloud private networks.

Example:

```text
192.168.1.10
```

This address may be assigned to a Linux workstation inside a home network.

#### Network Address Translation (NAT)

Private IPv4 networks commonly use Network Address Translation (NAT) to communicate with the public Internet.

NAT modifies IP address information as packets pass through a network device.

A common implementation is Source NAT (SNAT).

For example:

```text
Private Network:

192.168.1.10
      |
      v
+-------------+
| NAT Router  |
|             |
| Public IP   |
| 203.0.113.5 |
+-------------+
      |
      v
   Internet
```

When the private host sends traffic to the Internet, the router may replace the private source address with its public address.

When the response returns, the router uses connection tracking and translation state to deliver the response to the correct internal host.

Port Address Translation (PAT), also commonly called NAT overload, allows multiple internal devices to share a public IPv4 address by using different transport-layer ports.

NAT is widely used because public IPv4 addresses are limited, but NAT itself should not be considered a replacement for a firewall or security policy.

#### Private IPv6 Addressing

IPv6 does not use RFC 1918 private address ranges.

Instead, Unique Local Addresses (ULA) are used for private IPv6 communication.

The range is:

```text
fc00::/7
```

In practical local deployments, addresses are commonly generated from the `fd00::/8` portion.

Example:

```text
fd12:3456:789a:1::10/64
```

ULA addresses are not intended for global Internet routing.

IPv6 also supports link-local addressing:

```text
fe80::/10
```

Link-local addresses are used for communication on the local network link and are not forwarded by routers.

#### Understanding Loopback Addresses

Loopback addresses allow a system to communicate with itself.

Common loopback addresses include:

```text
IPv4: 127.0.0.1
IPv6: ::1
```

The hostname `localhost` commonly resolves to these addresses.

Loopback addresses are useful for:

- Testing local network services.
- Running development servers.
- Testing applications.
- Local inter-process communication over TCP or UDP.

Example:

```bash
ping -c 4 127.0.0.1

ping -6 -c 4 ::1
```

#### Understanding Link-Local Addresses

Link-local addresses are automatically configured for communication within a local network segment.

IPv4 link-local range:

```text
169.254.0.0/16
```

IPv6 link-local range:

```text
fe80::/10
```

These addresses are not forwarded by routers.

IPv4 link-local addressing may appear when a device cannot obtain a DHCP configuration and uses automatic private IP addressing.

IPv6 interfaces commonly configure link-local addresses automatically.

#### Identifying Public and Private Addresses in Linux

Display local IPv4 addresses:

```bash
ip -4 addr show
```

Display IPv6 addresses:

```bash
ip -6 addr show
```

Display the default route:

```bash
ip route show default
```

Display configured network interfaces:

```bash
ip -br addr
```

To identify the public IP address, a system may query an external IP discovery service.

For example:

```bash
curl -4 https://api.ipify.org
```

For IPv6:

```bash
curl -6 https://api64.ipify.org
```

These commands require external network connectivity and an available `curl` installation.

The address returned by an external service represents the public source address observed by that service. Behind NAT, it may differ from the private address assigned to the local interface.

---

### Inspecting IP Addresses and Network Interfaces

Linux provides several utilities for inspecting and managing network interfaces and their IP configurations.

The modern command-line utility for network configuration is `ip`, which is part of the `iproute2` package.

Older utilities such as `ifconfig` and `route` are generally considered legacy tools.

#### Understanding Network Interfaces

A network interface is a software representation of a network connection through which a Linux system sends and receives network traffic.

Interfaces may represent physical hardware, virtual devices, or logical network connections.

Common interface types include:

**1. Physical Ethernet Interfaces**

Ethernet interfaces provide wired network connectivity.

Examples:

```text
eth0
enp0s3
ens33
eno1
```

Modern Linux distributions commonly use predictable network interface names.

**2. Wireless Interfaces**

Wireless interfaces provide Wi-Fi connectivity.

Examples:

```text
wlan0
wlp2s0
```

They are commonly managed using NetworkManager and wireless utilities.

**3. Loopback Interface**

The loopback interface allows a system to communicate with itself.

Its standard name is:

```text
lo
```

Its common IPv4 address is:

```text
127.0.0.1/8
```

Its IPv6 loopback address is:

```text
::1/128
```

**4. Virtual Network Interfaces**

Linux supports many virtual network interface types.

Examples include:

- `veth` — Virtual Ethernet pairs.
- `bridge` — Layer 2 network bridges.
- `bond` — Network interface bonding.
- `vlan` — VLAN interfaces.
- `tun` — Layer 3 virtual network devices.
- `tap` — Layer 2 virtual network devices.
- `dummy` — Virtual interfaces without a physical connection.
- `vxlan` — Virtual extensible LAN interfaces.

These interfaces are widely used in virtualization, containers, VPNs, and software-defined networking.

#### Inspecting Network Interfaces with ip

The `ip` command is the primary tool for inspecting and configuring Linux networking.

Display all network interfaces:

```bash
ip link show
```

Display a compact interface list:

```bash
ip -br link
```

Display IP addresses:

```bash
ip addr show
```

Display a compact address list:

```bash
ip -br addr
```

Display only IPv4 addresses:

```bash
ip -4 addr show
```

Display only IPv6 addresses:

```bash
ip -6 addr show
```

Display a specific interface:

```bash
ip addr show dev eth0
```

Replace `eth0` with the actual interface name on your system.

#### Understanding Interface States

Linux network interfaces have administrative and operational states.

Important interface states include:

- UP — The interface is administratively enabled.
- DOWN — The interface is administratively disabled.
- LOWER_UP — The lower-level connection reports that the link is operational.
- UNKNOWN — The operational state cannot be determined reliably.

An interface can be administratively enabled while its physical link is unavailable.

For example, an Ethernet interface may be administratively UP but have no cable connection.

Inspect interface state:

```bash
ip link show
```

Display interface details:

```bash
ip -details link show
```

#### Managing Network Interfaces

The `ip link` command can be used to enable and disable network interfaces.

Enable an interface:

```bash
sudo ip link set eth0 up
```

Disable an interface:

```bash
sudo ip link set eth0 down
```

Display interface status:

```bash
ip link show dev eth0
```

These changes are generally temporary and may be overwritten by NetworkManager, systemd-networkd, or another network management service.

Be careful when disabling an interface over SSH. If it is the interface carrying your remote connection, you may lose access to the system.

#### Assigning IP Addresses with ip

The `ip addr` command can assign IPv4 and IPv6 addresses to interfaces.

Add an IPv4 address:

```bash
sudo ip addr add 192.168.1.100/24 dev eth0
```

Add an IPv6 address:

```bash
sudo ip -6 addr add 2001:db8:1::100/64 dev eth0
```

Display the configured addresses:

```bash
ip addr show dev eth0
```

Remove an IPv4 address:

```bash
sudo ip addr del 192.168.1.100/24 dev eth0
```

Remove an IPv6 address:

```bash
sudo ip -6 addr del 2001:db8:1::100/64 dev eth0
```

These commands modify the current runtime configuration. Persistent configuration must be managed through the network management system used by the distribution.

#### Understanding MAC Addresses

A MAC address is a link-layer address used to identify a network interface within a local network technology such as Ethernet.

A common Ethernet MAC address contains 48 bits and is represented using six hexadecimal octets.

Example:

```text
00:1A:2B:3C:4D:5E
```

MAC addresses are used by Ethernet switches to forward frames within a local network.

A MAC address is not the same as an IP address:

| Feature | MAC Address | IP Address |
|---|---|---|
| Network Layer | Data Link | Internet |
| Purpose | Local link identification | Logical network addressing |
| Format | Usually hexadecimal | IPv4 decimal or IPv6 hexadecimal |
| Assignment | Interface-level identifier | Static or dynamic configuration |
| Routing | Not normally routed across IP networks | Used for routing across networks |

Display MAC addresses:

```bash
ip link show
```

Display a specific interface's MAC address:

```bash
cat /sys/class/net/eth0/address
```

Display all interface MAC addresses:

```bash
ip -br link
```

#### Understanding MAC Address Types

MAC addresses can be categorized according to their properties.

**Unicast MAC Address**

Identifies a single network interface.

**Multicast MAC Address**

Identifies a group of network interfaces.

**Broadcast MAC Address**

The Ethernet broadcast address is:

```text
ff:ff:ff:ff:ff:ff
```

It is used to deliver Ethernet frames to all devices within the local broadcast domain.

The first octet of a MAC address contains bits that help identify whether an address is individual or group and whether it is universally or locally administered.

#### Understanding ARP and Neighbor Discovery

IPv4 uses the Address Resolution Protocol (ARP) to discover the MAC address associated with an IPv4 address on the local network.

For example, when a Linux system wants to communicate with:

```text
192.168.1.1
```

It must determine the corresponding local-link MAC address if the destination is on the local subnet.

The system may send an ARP request asking which device owns that IPv4 address.

The device with the matching address responds with its MAC address.

Linux stores this information in a neighbor table.

Inspect IPv4 ARP and neighbor entries:

```bash
ip neigh show
```

Display entries for a particular interface:

```bash
ip neigh show dev eth0
```

IPv6 uses Neighbor Discovery Protocol (NDP), which operates through ICMPv6 rather than ARP.

Inspect IPv6 neighbor entries:

```bash
ip -6 neigh show
```

The `ip neigh` command provides a unified interface for inspecting neighbor information.

#### Understanding Network Interface Naming

Modern Linux distributions commonly use predictable network interface names.

Examples:

```text
eno1
ens33
enp0s3
wlp2s0
```

These names may encode information about the interface's physical location or connection type.

Common naming prefixes include:

| Prefix | Meaning |
|---|---|
| en | Ethernet |
| wl | Wireless LAN |
| ww | Wireless WAN |
| lo | Loopback |

The exact naming behavior depends on the distribution, firmware, hardware, and system configuration.

#### Inspecting Interface Statistics

Linux maintains network interface statistics that help administrators investigate traffic and connectivity problems.

Display interface statistics:

```bash
ip -s link show
```

Inspect statistics for a specific interface:

```bash
ip -s link show dev eth0
```

Typical statistics include:

- Received packets.
- Transmitted packets.
- Received bytes.
- Transmitted bytes.
- Dropped packets.
- Transmission errors.
- Receive errors.

Detailed statistics may also be available through:

```bash
ethtool -S eth0
```

The availability of individual statistics depends on the network driver and hardware.

#### Understanding Network Configuration Tools

Linux systems may use different network management services.

**NetworkManager**

NetworkManager is commonly used on desktop Linux systems and many server distributions.

Its command-line interface is:

```bash
nmcli
```

Display network devices:

```bash
nmcli device status
```

Display active connections:

```bash
nmcli connection show --active
```

Display all saved connections:

```bash
nmcli connection show
```

Inspect a particular device:

```bash
nmcli device show eth0
```

**systemd-networkd**

`systemd-networkd` is a system service that manages network configuration on systems using systemd.

Check its status:

```bash
systemctl status systemd-networkd
```

Inspect managed interfaces:

```bash
networkctl list
```

Display details for an interface:

```bash
networkctl status eth0
```

Not every Linux distribution uses `systemd-networkd`.

**Netplan**

Netplan is a network configuration utility used by some Linux distributions, particularly Ubuntu.

Configuration files are commonly stored in:

```text
/etc/netplan/
```

Display the current configuration:

```bash
ls -l /etc/netplan/
```

Inspect configuration files:

```bash
cat /etc/netplan/*.yaml
```

Validate configuration:

```bash
sudo netplan generate
```

Apply configuration:

```bash
sudo netplan apply
```

Always validate configuration and ensure that you have a recovery method before applying network changes remotely.

#### Understanding Persistent and Temporary Network Configuration

There is an important difference between temporary and persistent network configuration.

Temporary configuration is applied directly to the running system.

For example:

```bash
sudo ip addr add 192.168.1.100/24 dev eth0
```

This address may disappear after reboot or when a network management service reconfigures the interface.

Persistent configuration is stored in the configuration system used by the distribution.

Examples include:

- NetworkManager connection profiles.
- systemd-networkd configuration files.
- Netplan YAML files.
- Distribution-specific network configuration files.

Administrators should use the active network management system instead of modifying multiple configuration systems simultaneously.

#### Troubleshooting Network Interface Problems

When a Linux system cannot communicate over a network, interface inspection is a useful first step.

A basic troubleshooting workflow:

1. Check whether the interface exists.
2. Verify that the interface is administratively enabled.
3. Check its operational state.
4. Inspect assigned IP addresses.
5. Verify the subnet prefix.
6. Inspect the routing table.
7. Check neighbor entries.
8. Test connectivity to the local gateway.
9. Test connectivity to a remote IP address.
10. Investigate DNS resolution if IP connectivity works but domain names fail.

Useful commands:

```bash
ip -br link

ip -br addr

ip route

ip neigh

ping -c 4 127.0.0.1

ping -c 4 192.168.1.1

ping -c 4 8.8.8.8
```

Replace `192.168.1.1` with the actual gateway address of your network.

A failed ping does not always mean that a destination is unreachable. Firewalls and network policies may block ICMP traffic.

#### Summary of TCP/IP and IP Addressing

| Concept | Description |
|---|---|
| TCP/IP | Architecture used for Internet communication |
| IPv4 | 32-bit logical addressing system |
| IPv6 | 128-bit logical addressing system |
| Subnet Mask | Defines IPv4 network and host portions |
| CIDR | Represents network prefixes using slash notation |
| Subnetting | Divides a network into smaller networks |
| VLSM | Uses different prefix lengths within an allocation |
| Public IP | Globally routable IP address |
| Private IP | Address reserved for private network use |
| NAT | Translates network addresses |
| MAC Address | Link-layer interface address |
| ARP | Resolves IPv4 addresses to local-link MAC addresses |
| NDP | IPv6 neighbor discovery mechanism |
| Network Interface | Endpoint for network communication |
| NetworkManager | Linux network configuration service |
| systemd-networkd | systemd network management service |

#### Best Practices

- Understand the difference between IPv4 and IPv6 addressing.
- Use CIDR notation when documenting network configurations.
- Plan subnets carefully before assigning IP addresses.
- Avoid overlapping IP address ranges between connected networks.
- Use private addressing for internal IPv4 networks.
- Do not assume that a public IP address automatically makes a service accessible.
- Understand NAT and its limitations.
- Monitor network interface errors and dropped packets.
- Use `ip` and `iproute2` tools instead of relying on deprecated networking commands.
- Use only one primary network management system for each interface.
- Validate network configuration before applying changes remotely.
- Maintain a recovery method when modifying server network settings.

#### Additional Resources

- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 8200 — Internet Protocol, Version 6](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 4632 — Classless Inter-domain Routing](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4291 — IPv6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291)
- [RFC 3021 — Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://www.rfc-editor.org/rfc/rfc3021)
- [Linux ip Manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux ip-address Manual](https://man7.org/linux/man-pages/man8/ip-address.8.html)
- [Linux ip-link Manual](https://man7.org/linux/man-pages/man8/ip-link.8.html)
- [NetworkManager Documentation](https://networkmanager.dev/docs/)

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
