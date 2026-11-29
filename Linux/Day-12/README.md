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
      - [Physical Network Interfaces](#physical-network-interfaces)
      - [Virtual Network Interfaces](#virtual-network-interfaces)
      - [Understanding Network Interface Naming](#understanding-network-interface-naming-1)
      - [Inspecting Available Network Interfaces](#inspecting-available-network-interfaces)
      - [Understanding Interface States](#understanding-interface-states-1)
      - [Understanding Interface MTU](#understanding-interface-mtu)
      - [Understanding Interface Statistics](#understanding-interface-statistics)
    - [Managing Network Interfaces](#managing-network-interfaces-1)
      - [Enabling and Disabling Network Interfaces](#enabling-and-disabling-network-interfaces)
      - [Assigning IPv4 Addresses](#assigning-ipv4-addresses)
      - [Assigning IPv6 Addresses](#assigning-ipv6-addresses)
      - [Configuring the Default Gateway](#configuring-the-default-gateway)
      - [Changing the MTU](#changing-the-mtu)
      - [Renaming Network Interfaces](#renaming-network-interfaces)
      - [Creating and Managing Virtual Interfaces](#creating-and-managing-virtual-interfaces)
      - [Managing Interfaces with NetworkManager](#managing-interfaces-with-networkmanager)
      - [Configuring Persistent Network Interfaces](#configuring-persistent-network-interfaces)
      - [Removing Network Configuration](#removing-network-configuration)
      - [Best Practices for Interface Management](#best-practices-for-interface-management)
    - [Understanding MAC Addresses](#understanding-mac-addresses-1)
      - [MAC Address Structure](#mac-address-structure)
      - [Understanding the OUI](#understanding-the-oui)
      - [Understanding MAC Address Bits](#understanding-mac-address-bits)
      - [Types of MAC Addresses](#types-of-mac-addresses)
      - [Understanding Universally and Locally Administered Addresses](#understanding-universally-and-locally-administered-addresses)
      - [Inspecting MAC Addresses in Linux](#inspecting-mac-addresses-in-linux)
      - [Understanding MAC Address Randomization](#understanding-mac-address-randomization)
      - [MAC Addresses and Network Communication](#mac-addresses-and-network-communication)
    - [Understanding Ethernet](#understanding-ethernet)
      - [Understanding Ethernet Standards](#understanding-ethernet-standards)
      - [Understanding Ethernet Frames](#understanding-ethernet-frames)
      - [Understanding Ethernet Frame Fields](#understanding-ethernet-frame-fields)
      - [Understanding Ethernet Communication](#understanding-ethernet-communication)
      - [Understanding Ethernet Switches](#understanding-ethernet-switches)
      - [Understanding Collision Domains and Broadcast Domains](#understanding-collision-domains-and-broadcast-domains)
      - [Understanding VLANs](#understanding-vlans)
      - [Understanding Full-Duplex and Half-Duplex](#understanding-full-duplex-and-half-duplex)
      - [Inspecting Ethernet Interfaces with ethtool](#inspecting-ethernet-interfaces-with-ethtool)
      - [Understanding Ethernet and MTU](#understanding-ethernet-and-mtu)
      - [Best Practices for Ethernet Administration](#best-practices-for-ethernet-administration)
    - [Understanding ARP and RARP](#understanding-arp-and-rarp)
      - [Understanding Address Resolution Protocol (ARP)](#understanding-address-resolution-protocol-arp)
      - [How ARP Works](#how-arp-works)
      - [Understanding ARP Request and Reply](#understanding-arp-request-and-reply)
      - [Understanding ARP Packet Structure](#understanding-arp-packet-structure)
      - [Understanding the ARP Cache](#understanding-the-arp-cache)
      - [Inspecting ARP Information in Linux](#inspecting-arp-information-in-linux)
      - [Generating ARP Traffic](#generating-arp-traffic)
      - [Adding a Static ARP Neighbor Entry](#adding-a-static-arp-neighbor-entry)
      - [Understanding ARP Security Risks](#understanding-arp-security-risks)
      - [Detecting Suspicious ARP Activity](#detecting-suspicious-arp-activity)
      - [Preventing ARP-Based Attacks](#preventing-arp-based-attacks)
      - [Understanding Reverse Address Resolution Protocol (RARP)](#understanding-reverse-address-resolution-protocol-rarp)
      - [How RARP Works](#how-rarp-works)
      - [Understanding ARP vs. RARP](#understanding-arp-vs-rarp)
      - [Why RARP Became Obsolete](#why-rarp-became-obsolete)
      - [Understanding DHCP as a Modern Alternative](#understanding-dhcp-as-a-modern-alternative)
      - [Capturing ARP Traffic with tcpdump](#capturing-arp-traffic-with-tcpdump)
      - [Summary of ARP and RARP](#summary-of-arp-and-rarp)
      - [Best Practices](#best-practices-2)
      - [Additional Resources](#additional-resources-2)
  - [Network Configuration](#network-configuration)
    - [Understanding Network Configuration](#understanding-network-configuration)
      - [Understanding the Main Network Configuration Components](#understanding-the-main-network-configuration-components)
      - [Understanding Static and Dynamic Network Configuration](#understanding-static-and-dynamic-network-configuration)
      - [Understanding DHCP and Static IP Assignment](#understanding-dhcp-and-static-ip-assignment)
      - [Understanding Runtime and Persistent Configuration](#understanding-runtime-and-persistent-configuration)
      - [Understanding Network Configuration Tools](#understanding-network-configuration-tools-1)
      - [Inspecting Current Network Configuration](#inspecting-current-network-configuration)
      - [Understanding Network Configuration Problems](#understanding-network-configuration-problems)
    - [Configuring IP Addresses](#configuring-ip-addresses)
      - [Understanding IPv4 Address Configuration](#understanding-ipv4-address-configuration)
      - [Assigning an IPv4 Address](#assigning-an-ipv4-address)
      - [Removing an IPv4 Address](#removing-an-ipv4-address)
      - [Replacing an IPv4 Address](#replacing-an-ipv4-address)
      - [Configuring IPv6 Addresses](#configuring-ipv6-addresses)
      - [Understanding IPv6 Link-Local Addresses](#understanding-ipv6-link-local-addresses)
      - [Understanding DHCP-Based IPv4 Configuration](#understanding-dhcp-based-ipv4-configuration)
      - [Configuring a Static IPv4 Address with NetworkManager](#configuring-a-static-ipv4-address-with-networkmanager)
      - [Configuring Multiple IP Addresses](#configuring-multiple-ip-addresses)
      - [Understanding Automatic IPv6 Configuration](#understanding-automatic-ipv6-configuration)
      - [Understanding Address Lifetimes](#understanding-address-lifetimes)
      - [Understanding Runtime vs. Persistent IP Configuration](#understanding-runtime-vs-persistent-ip-configuration)
      - [Best Practices for IP Address Configuration](#best-practices-for-ip-address-configuration)
    - [Configuring Network Routes](#configuring-network-routes)
      - [Understanding IP Routing](#understanding-ip-routing)
      - [Understanding the Routing Table](#understanding-the-routing-table)
      - [Understanding Routing Table Fields](#understanding-routing-table-fields)
      - [Understanding Route Selection](#understanding-route-selection)
      - [Inspecting the IPv4 Routing Table](#inspecting-the-ipv4-routing-table)
      - [Adding a Static Route](#adding-a-static-route)
      - [Adding a Directly Connected Route](#adding-a-directly-connected-route)
      - [Replacing an Existing Route](#replacing-an-existing-route)
      - [Deleting a Route](#deleting-a-route)
      - [Understanding Route Metrics](#understanding-route-metrics)
      - [Understanding IPv6 Routing](#understanding-ipv6-routing)
      - [Understanding Policy Routing](#understanding-policy-routing)
      - [Understanding Persistent Routes](#understanding-persistent-routes)
      - [Troubleshooting Routing Problems](#troubleshooting-routing-problems)
      - [Best Practices for Route Management](#best-practices-for-route-management)
    - [Understanding Default Gateways](#understanding-default-gateways)
      - [Understanding How a Default Gateway Works](#understanding-how-a-default-gateway-works)
      - [Understanding the Default Route](#understanding-the-default-route)
      - [Adding a Default Gateway](#adding-a-default-gateway)
      - [Replacing the Default Gateway](#replacing-the-default-gateway)
      - [Removing the Default Gateway](#removing-the-default-gateway)
      - [Understanding Multiple Default Gateways](#understanding-multiple-default-gateways)
      - [Understanding the Relationship Between a Gateway and ARP](#understanding-the-relationship-between-a-gateway-and-arp)
      - [Configuring a Persistent Default Gateway with NetworkManager](#configuring-a-persistent-default-gateway-with-networkmanager)
      - [Understanding Default Gateway Troubleshooting](#understanding-default-gateway-troubleshooting)
      - [Best Practices for Default Gateway Management](#best-practices-for-default-gateway-management)
    - [Managing Network Configuration with NetworkManager](#managing-network-configuration-with-networkmanager)
      - [Understanding NetworkManager Architecture](#understanding-networkmanager-architecture)
      - [Understanding NetworkManager Devices and Connections](#understanding-networkmanager-devices-and-connections)
      - [Inspecting NetworkManager Status](#inspecting-networkmanager-status)
      - [Managing Network Connections](#managing-network-connections)
      - [Creating an Ethernet Connection](#creating-an-ethernet-connection)
      - [Configuring DHCP with NetworkManager](#configuring-dhcp-with-networkmanager)
      - [Configuring a Static IPv4 Connection](#configuring-a-static-ipv4-connection)
      - [Configuring IPv6 with NetworkManager](#configuring-ipv6-with-networkmanager)
      - [Managing DNS Settings](#managing-dns-settings)
      - [Managing Static Routes with NetworkManager](#managing-static-routes-with-networkmanager)
      - [Managing Wi-Fi Connections](#managing-wi-fi-connections)
      - [Understanding Autoconnect](#understanding-autoconnect)
      - [Understanding NetworkManager Connection Profiles](#understanding-networkmanager-connection-profiles)
      - [Understanding nmtui](#understanding-nmtui)
      - [Reloading NetworkManager Configuration](#reloading-networkmanager-configuration)
      - [Troubleshooting NetworkManager](#troubleshooting-networkmanager)
      - [Understanding Unmanaged Devices](#understanding-unmanaged-devices)
      - [Best Practices for NetworkManager](#best-practices-for-networkmanager)
      - [Network Configuration Command Reference](#network-configuration-command-reference)
      - [Additional Resources](#additional-resources-3)
  - [DHCP](#dhcp)
    - [Understanding DHCP](#understanding-dhcp)
      - [Why DHCP Is Important](#why-dhcp-is-important)
      - [Understanding DHCP Components](#understanding-dhcp-components)
      - [Understanding DHCP Ports](#understanding-dhcp-ports)
      - [Understanding DHCP Address Allocation Methods](#understanding-dhcp-address-allocation-methods)
      - [Understanding DHCP Options](#understanding-dhcp-options)
      - [Understanding DHCP and Network Configuration](#understanding-dhcp-and-network-configuration)
      - [Understanding DHCPv4 and DHCPv6](#understanding-dhcpv4-and-dhcpv6)
      - [Understanding DHCP and NetworkManager](#understanding-dhcp-and-networkmanager)
    - [Understanding the DHCP Process](#understanding-the-dhcp-process)
      - [Understanding the DORA Process](#understanding-the-dora-process)
      - [Visualizing the DORA Process](#visualizing-the-dora-process)
      - [Understanding DHCP Message Types](#understanding-dhcp-message-types)
      - [Understanding DHCP Lease Duration](#understanding-dhcp-lease-duration)
      - [Understanding Lease Renewal (T1)](#understanding-lease-renewal-t1)
      - [Understanding Lease Rebinding (T2)](#understanding-lease-rebinding-t2)
      - [Understanding DHCP Lease States](#understanding-dhcp-lease-states)
      - [Understanding DHCPNAK](#understanding-dhcpnak)
      - [Understanding DHCPDECLINE](#understanding-dhcpdecline)
      - [Understanding DHCPRELEASE](#understanding-dhcprelease)
      - [Understanding DHCPINFORM](#understanding-dhcpinform)
      - [Understanding DHCP Relay Agents](#understanding-dhcp-relay-agents)
      - [Understanding DHCP and Network Security](#understanding-dhcp-and-network-security)
      - [Capturing the DHCP Process with tcpdump](#capturing-the-dhcp-process-with-tcpdump)
      - [Best Practices for DHCP Process Management](#best-practices-for-dhcp-process-management)
    - [Managing DHCP Clients](#managing-dhcp-clients)
      - [Understanding DHCP Client Implementations](#understanding-dhcp-client-implementations)
      - [Checking the Current DHCP Configuration](#checking-the-current-dhcp-configuration)
      - [Enabling DHCP with NetworkManager](#enabling-dhcp-with-networkmanager)
      - [Requesting a DHCP Lease with dhclient](#requesting-a-dhcp-lease-with-dhclient)
      - [Releasing a DHCP Lease with dhclient](#releasing-a-dhcp-lease-with-dhclient)
      - [Renewing a DHCP Lease with dhclient](#renewing-a-dhcp-lease-with-dhclient)
      - [Understanding DHCP Lease Files](#understanding-dhcp-lease-files)
      - [Understanding NetworkManager DHCP Information](#understanding-networkmanager-dhcp-information)
      - [Renewing DHCP Configuration with NetworkManager](#renewing-dhcp-configuration-with-networkmanager)
      - [Managing DHCP with systemd-networkd](#managing-dhcp-with-systemd-networkd)
      - [Understanding DHCP with Netplan](#understanding-dhcp-with-netplan)
      - [Understanding DHCP Client Logs](#understanding-dhcp-client-logs)
      - [Troubleshooting DHCP Client Problems](#troubleshooting-dhcp-client-problems)
      - [Best Practices for DHCP Client Management](#best-practices-for-dhcp-client-management)
    - [Understanding DHCP Reservations](#understanding-dhcp-reservations)
      - [Understanding Why DHCP Reservations Are Used](#understanding-why-dhcp-reservations-are-used)
      - [Understanding How DHCP Reservations Work](#understanding-how-dhcp-reservations-work)
      - [Understanding MAC-Based Reservations](#understanding-mac-based-reservations)
      - [Understanding DHCP Client Identifiers](#understanding-dhcp-client-identifiers)
      - [Understanding DHCP Reservation vs. Static IP Configuration](#understanding-dhcp-reservation-vs-static-ip-configuration)
      - [Understanding Reservation Address Planning](#understanding-reservation-address-planning)
      - [Configuring DHCP Reservations on a DHCP Server](#configuring-dhcp-reservations-on-a-dhcp-server)
      - [Renewing a DHCP Reservation on the Client](#renewing-a-dhcp-reservation-on-the-client)
      - [Understanding DHCP Reservations and Address Pools](#understanding-dhcp-reservations-and-address-pools)
      - [Understanding DHCP Reservation Security](#understanding-dhcp-reservation-security)
      - [Verifying DHCP Reservations](#verifying-dhcp-reservations)
      - [Troubleshooting DHCP Reservation Problems](#troubleshooting-dhcp-reservation-problems)
      - [Best Practices for DHCP Reservations](#best-practices-for-dhcp-reservations)
      - [Additional Resources](#additional-resources-4)
  - [IP Routing](#ip-routing)
    - [Understanding IP Routing](#understanding-ip-routing-1)
      - [Understanding Why Routing Is Necessary](#understanding-why-routing-is-necessary)
      - [Understanding Routers and Routing Devices](#understanding-routers-and-routing-devices)
      - [Understanding the Main Routing Components](#understanding-the-main-routing-components)
      - [Understanding Directly Connected Networks](#understanding-directly-connected-networks)
      - [Understanding Default Routes](#understanding-default-routes)
      - [Understanding the Longest Prefix Match](#understanding-the-longest-prefix-match)
      - [Understanding Route Metrics](#understanding-route-metrics-1)
      - [Understanding Route Types](#understanding-route-types)
      - [Understanding Routing Protocols](#understanding-routing-protocols)
      - [Understanding IPv4 and IPv6 Routing](#understanding-ipv4-and-ipv6-routing)
      - [Understanding Routing Decisions with ip route get](#understanding-routing-decisions-with-ip-route-get)
      - [Understanding Routing and ARP](#understanding-routing-and-arp)
      - [Understanding the Role of the Kernel](#understanding-the-role-of-the-kernel)
    - [Inspecting the Routing Table](#inspecting-the-routing-table)
      - [Displaying the IPv4 Routing Table](#displaying-the-ipv4-routing-table)
      - [Understanding Route Protocol Values](#understanding-route-protocol-values)
      - [Displaying the IPv6 Routing Table](#displaying-the-ipv6-routing-table)
      - [Displaying All Routing Information](#displaying-all-routing-information)
      - [Understanding Linux Routing Tables](#understanding-linux-routing-tables)
      - [Displaying Routing Rules](#displaying-routing-rules)
      - [Checking the Route to a Destination](#checking-the-route-to-a-destination)
      - [Inspecting Routing Information with route](#inspecting-routing-information-with-route)
      - [Inspecting Routing Information with netstat](#inspecting-routing-information-with-netstat)
      - [Inspecting Routes for a Specific Interface](#inspecting-routes-for-a-specific-interface)
      - [Understanding Route Cache and Modern Linux](#understanding-route-cache-and-modern-linux)
      - [Understanding Routing Table Changes](#understanding-routing-table-changes)
      - [Monitoring Routing Changes](#monitoring-routing-changes)
      - [Troubleshooting Routing Table Problems](#troubleshooting-routing-table-problems)
      - [Best Practices for Routing Table Inspection](#best-practices-for-routing-table-inspection)
    - [Managing Static Routes](#managing-static-routes)
      - [Understanding Static Routes](#understanding-static-routes)
      - [Understanding the Syntax of ip route add](#understanding-the-syntax-of-ip-route-add)
      - [Adding a Static Route](#adding-a-static-route-1)
      - [Adding a Directly Connected Route](#adding-a-directly-connected-route-1)
      - [Adding a Host Route](#adding-a-host-route)
      - [Adding a Default Route](#adding-a-default-route)
      - [Adding Multiple Routes](#adding-multiple-routes)
      - [Understanding Route Replacement](#understanding-route-replacement)
      - [Modifying an Existing Static Route](#modifying-an-existing-static-route)
      - [Deleting a Static Route](#deleting-a-static-route)
      - [Understanding Static Route Metrics](#understanding-static-route-metrics)
      - [Understanding On-Link Routes](#understanding-on-link-routes)
      - [Understanding Static Routes with IPv6](#understanding-static-routes-with-ipv6)
      - [Understanding Policy Routing](#understanding-policy-routing-1)
      - [Making Static Routes Persistent](#making-static-routes-persistent)
      - [Understanding Static Routing Troubleshooting](#understanding-static-routing-troubleshooting)
      - [Best Practices for Static Route Management](#best-practices-for-static-route-management)
    - [Understanding Packet Forwarding](#understanding-packet-forwarding)
      - [Understanding the Difference Between Routing and Forwarding](#understanding-the-difference-between-routing-and-forwarding)
      - [Understanding Host Traffic and Forwarded Traffic](#understanding-host-traffic-and-forwarded-traffic)
      - [Understanding IP Forwarding](#understanding-ip-forwarding)
      - [Enabling IPv4 Forwarding Temporarily](#enabling-ipv4-forwarding-temporarily)
      - [Disabling IPv4 Forwarding](#disabling-ipv4-forwarding)
      - [Making IPv4 Forwarding Persistent](#making-ipv4-forwarding-persistent)
      - [Understanding IPv6 Forwarding](#understanding-ipv6-forwarding)
      - [Understanding the Packet Forwarding Process](#understanding-the-packet-forwarding-process)
      - [Understanding TTL and Hop Limit](#understanding-ttl-and-hop-limit)
      - [Understanding IP Forwarding and Netfilter](#understanding-ip-forwarding-and-netfilter)
      - [Understanding Forwarding and Firewall Rules](#understanding-forwarding-and-firewall-rules)
      - [Understanding Packet Forwarding and NAT](#understanding-packet-forwarding-and-nat)
      - [Understanding Source NAT and Masquerading](#understanding-source-nat-and-masquerading)
      - [Understanding Connection Tracking](#understanding-connection-tracking)
      - [Configuring a Basic Linux Router](#configuring-a-basic-linux-router)
      - [Understanding Return Routes](#understanding-return-routes)
      - [Understanding Forwarding and Reverse Path Filtering](#understanding-forwarding-and-reverse-path-filtering)
      - [Understanding Packet Forwarding Troubleshooting](#understanding-packet-forwarding-troubleshooting)
      - [Best Practices for Packet Forwarding](#best-practices-for-packet-forwarding)
      - [Additional Resources](#additional-resources-5)
  - [DNS](#dns)
    - [Understanding the Domain Name System](#understanding-the-domain-name-system)
      - [Understanding Why DNS Is Necessary](#understanding-why-dns-is-necessary)
      - [Understanding the DNS Hierarchy](#understanding-the-dns-hierarchy)
      - [Understanding the Root DNS Servers](#understanding-the-root-dns-servers)
      - [Understanding Top-Level Domains](#understanding-top-level-domains)
      - [Understanding Authoritative DNS Servers](#understanding-authoritative-dns-servers)
      - [Understanding Recursive and Authoritative DNS Servers](#understanding-recursive-and-authoritative-dns-servers)
      - [Understanding DNS Zones](#understanding-dns-zones)
      - [Understanding DNS Queries](#understanding-dns-queries)
      - [Understanding DNS Transport Protocols](#understanding-dns-transport-protocols)
      - [Understanding DNS Caching](#understanding-dns-caching)
      - [Understanding Time to Live (TTL)](#understanding-time-to-live-ttl)
      - [Understanding DNS Security](#understanding-dns-security)
    - [Understanding DNS Records](#understanding-dns-records)
      - [Understanding the Structure of a DNS Record](#understanding-the-structure-of-a-dns-record)
      - [Understanding A Records](#understanding-a-records)
      - [Understanding AAAA Records](#understanding-aaaa-records)
      - [Understanding CNAME Records](#understanding-cname-records)
      - [Understanding MX Records](#understanding-mx-records)
      - [Understanding NS Records](#understanding-ns-records)
      - [Understanding SOA Records](#understanding-soa-records)
      - [Understanding TXT Records](#understanding-txt-records)
      - [Understanding SPF Records](#understanding-spf-records)
      - [Understanding DKIM Records](#understanding-dkim-records)
      - [Understanding DMARC Records](#understanding-dmarc-records)
      - [Understanding PTR Records](#understanding-ptr-records)
      - [Understanding SRV Records](#understanding-srv-records)
      - [Understanding CAA Records](#understanding-caa-records)
      - [Understanding DNS Record Types](#understanding-dns-record-types)
      - [Querying Different DNS Record Types](#querying-different-dns-record-types)
    - [Understanding DNS Resolution](#understanding-dns-resolution)
      - [Understanding the DNS Resolution Process](#understanding-the-dns-resolution-process)
      - [Step 1: Application Requests Name Resolution](#step-1-application-requests-name-resolution)
      - [Step 2: Checking Local Name Resolution Sources](#step-2-checking-local-name-resolution-sources)
      - [Step 3: Querying the Local DNS Resolver](#step-3-querying-the-local-dns-resolver)
      - [Step 4: Querying the Recursive Resolver](#step-4-querying-the-recursive-resolver)
      - [Step 5: Querying a Root DNS Server](#step-5-querying-a-root-dns-server)
      - [Step 6: Querying a TLD DNS Server](#step-6-querying-a-tld-dns-server)
      - [Step 7: Querying the Authoritative DNS Server](#step-7-querying-the-authoritative-dns-server)
      - [Step 8: Returning the DNS Response](#step-8-returning-the-dns-response)
      - [Understanding Recursive and Iterative Queries](#understanding-recursive-and-iterative-queries)
      - [Understanding DNS Query Types](#understanding-dns-query-types)
      - [Understanding DNS Caching During Resolution](#understanding-dns-caching-during-resolution)
      - [Understanding Positive and Negative Caching](#understanding-positive-and-negative-caching)
      - [Understanding NXDOMAIN and SERVFAIL](#understanding-nxdomain-and-servfail)
      - [Understanding Forward and Reverse DNS Resolution](#understanding-forward-and-reverse-dns-resolution)
      - [Understanding Split-Horizon DNS](#understanding-split-horizon-dns)
      - [Understanding DNS Propagation](#understanding-dns-propagation)
      - [Understanding DNS Resolution with dig](#understanding-dns-resolution-with-dig)
      - [Understanding DNS Resolution with nslookup](#understanding-dns-resolution-with-nslookup)
      - [Understanding DNS Resolution with host](#understanding-dns-resolution-with-host)
      - [Understanding DNS Resolution with getent](#understanding-dns-resolution-with-getent)
    - [Configuring DNS on Linux](#configuring-dns-on-linux)
      - [Understanding /etc/resolv.conf](#understanding-etcresolvconf)
      - [Configuring DNS Manually Through resolv.conf](#configuring-dns-manually-through-resolvconf)
      - [Understanding systemd-resolved](#understanding-systemd-resolved)
      - [Inspecting DNS Configuration with resolvectl](#inspecting-dns-configuration-with-resolvectl)
      - [Querying DNS with resolvectl](#querying-dns-with-resolvectl)
      - [Configuring DNS Servers with resolvectl](#configuring-dns-servers-with-resolvectl)
      - [Flushing the systemd-resolved Cache](#flushing-the-systemd-resolved-cache)
      - [Configuring DNS with NetworkManager](#configuring-dns-with-networkmanager)
      - [Configuring IPv6 DNS with NetworkManager](#configuring-ipv6-dns-with-networkmanager)
      - [Understanding DNS and DHCP](#understanding-dns-and-dhcp)
      - [Configuring DNS with systemd-networkd](#configuring-dns-with-systemd-networkd)
      - [Configuring DNS with Netplan](#configuring-dns-with-netplan)
      - [Understanding DNS Configuration Priority](#understanding-dns-configuration-priority)
      - [Understanding the Local DNS Stub Resolver](#understanding-the-local-dns-stub-resolver)
      - [Configuring DNS Manually on a Server](#configuring-dns-manually-on-a-server)
      - [Understanding DNS Search Domains](#understanding-dns-search-domains)
      - [Understanding DNS and VPN Connections](#understanding-dns-and-vpn-connections)
    - [Troubleshooting DNS Issues](#troubleshooting-dns-issues)
      - [Understanding Common DNS Problems](#understanding-common-dns-problems)
      - [Step 1: Check Network Connectivity](#step-1-check-network-connectivity)
      - [Step 2: Check DNS Configuration](#step-2-check-dns-configuration)
      - [Step 3: Test DNS Resolution](#step-3-test-dns-resolution)
      - [Step 4: Test a Specific DNS Server](#step-4-test-a-specific-dns-server)
      - [Step 5: Check DNS Server Reachability](#step-5-check-dns-server-reachability)
      - [Step 6: Inspect DNS Query Details with dig](#step-6-inspect-dns-query-details-with-dig)
      - [Step 7: Understand Common DNS Response Codes](#step-7-understand-common-dns-response-codes)
      - [Step 8: Troubleshoot DNS Timeouts](#step-8-troubleshoot-dns-timeouts)
      - [Step 9: Troubleshoot Incorrect DNS Records](#step-9-troubleshoot-incorrect-dns-records)
      - [Step 10: Check DNS Delegation](#step-10-check-dns-delegation)
      - [Step 11: Check DNSSEC Problems](#step-11-check-dnssec-problems)
      - [Step 12: Troubleshoot systemd-resolved](#step-12-troubleshoot-systemd-resolved)
      - [Step 13: Troubleshoot NetworkManager DNS](#step-13-troubleshoot-networkmanager-dns)
      - [Step 14: Flush DNS Caches](#step-14-flush-dns-caches)
      - [Step 15: Inspect DNS Traffic with tcpdump](#step-15-inspect-dns-traffic-with-tcpdump)
      - [Step 16: Troubleshoot DNS Search Domain Problems](#step-16-troubleshoot-dns-search-domain-problems)
      - [Step 17: Troubleshoot Reverse DNS](#step-17-troubleshoot-reverse-dns)
      - [Step 18: Use a Structured DNS Troubleshooting Workflow](#step-18-use-a-structured-dns-troubleshooting-workflow)
      - [DNS Troubleshooting Command Reference](#dns-troubleshooting-command-reference)
      - [Best Practices for DNS Administration](#best-practices-for-dns-administration)
      - [Additional Resources](#additional-resources-6)
  - [Netfilter and Firewall Management](#netfilter-and-firewall-management)
    - [Understanding Netfilter](#understanding-netfilter)
      - [Main Netfilter Capabilities](#main-netfilter-capabilities)
      - [Understanding Netfilter Hooks](#understanding-netfilter-hooks)
      - [Understanding Packet Flow](#understanding-packet-flow)
      - [Understanding Netfilter Tables](#understanding-netfilter-tables)
      - [Understanding Connection Tracking](#understanding-connection-tracking-1)
      - [Understanding Stateful and Stateless Firewalls](#understanding-stateful-and-stateless-firewalls)
    - [Understanding iptables](#understanding-iptables)
      - [Understanding iptables Structure](#understanding-iptables-structure)
      - [Understanding Built-in Chains](#understanding-built-in-chains)
      - [Understanding iptables Commands](#understanding-iptables-commands)
      - [Listing Existing Rules](#listing-existing-rules)
      - [Understanding Default Policies](#understanding-default-policies)
      - [Creating Basic iptables Rules](#creating-basic-iptables-rules)
      - [Understanding Connection-State Rules](#understanding-connection-state-rules)
      - [Deleting and Modifying Rules](#deleting-and-modifying-rules)
      - [Understanding NAT with iptables](#understanding-nat-with-iptables)
      - [Saving and Restoring iptables Rules](#saving-and-restoring-iptables-rules)
    - [Understanding nftables](#understanding-nftables)
      - [Understanding nftables Architecture](#understanding-nftables-architecture)
      - [Understanding nftables Families](#understanding-nftables-families)
      - [Understanding nftables Chains](#understanding-nftables-chains)
      - [Inspecting nftables Rules](#inspecting-nftables-rules)
      - [Creating an nftables Table and Chain](#creating-an-nftables-table-and-chain)
      - [Adding nftables Rules](#adding-nftables-rules)
      - [Understanding nftables Rule Ordering](#understanding-nftables-rule-ordering)
      - [Managing nftables Rules](#managing-nftables-rules)
      - [Creating a Basic nftables Firewall](#creating-a-basic-nftables-firewall)
      - [Understanding nftables Sets](#understanding-nftables-sets)
      - [Understanding nftables NAT](#understanding-nftables-nat)
      - [Saving and Restoring nftables Rules](#saving-and-restoring-nftables-rules)
    - [Managing Firewall Rules](#managing-firewall-rules)
      - [Understanding Firewall Rule Components](#understanding-firewall-rule-components)
      - [Understanding ACCEPT, DROP, and REJECT](#understanding-accept-drop-and-reject)
      - [Understanding Inbound, Outbound, and Forwarded Traffic](#understanding-inbound-outbound-and-forwarded-traffic)
      - [Allowing Access to Specific Services](#allowing-access-to-specific-services)
      - [Restricting Access by Source Network](#restricting-access-by-source-network)
      - [Managing Port Ranges and Protocols](#managing-port-ranges-and-protocols)
      - [Understanding IPv6 Firewall Rules](#understanding-ipv6-firewall-rules)
      - [Understanding Logging and Monitoring](#understanding-logging-and-monitoring)
      - [Understanding Firewall Persistence](#understanding-firewall-persistence)
    - [Understanding UFW and firewalld](#understanding-ufw-and-firewalld)
      - [Understanding UFW](#understanding-ufw)
      - [Installing UFW](#installing-ufw)
      - [Checking UFW Status](#checking-ufw-status)
      - [Enabling and Disabling UFW](#enabling-and-disabling-ufw)
      - [Configuring Default Policies](#configuring-default-policies)
      - [Allowing and Denying Services](#allowing-and-denying-services)
      - [Restricting Access by IP Address](#restricting-access-by-ip-address)
      - [Managing UFW Rules](#managing-ufw-rules)
      - [Configuring UFW Application Profiles](#configuring-ufw-application-profiles)
      - [Understanding firewalld](#understanding-firewalld)
      - [Understanding firewalld Zones](#understanding-firewalld-zones)
      - [Checking firewalld Status](#checking-firewalld-status)
      - [Inspecting Zone Configuration](#inspecting-zone-configuration)
      - [Understanding Runtime and Permanent Rules](#understanding-runtime-and-permanent-rules)
      - [Allowing and Removing Services](#allowing-and-removing-services)
      - [Managing Ports with firewalld](#managing-ports-with-firewalld)
      - [Assigning Interfaces to Zones](#assigning-interfaces-to-zones)
      - [Managing Sources and Rich Rules](#managing-sources-and-rich-rules)
      - [Understanding NAT with firewalld](#understanding-nat-with-firewalld)
      - [Comparing UFW and firewalld](#comparing-ufw-and-firewalld)
      - [Firewall Management Best Practices](#firewall-management-best-practices)
      - [Summary](#summary)
      - [Additional Resources](#additional-resources-7)
  - [SSH and Remote Access](#ssh-and-remote-access)
    - [Understanding SSH](#understanding-ssh)
      - [Understanding SSH Architecture](#understanding-ssh-architecture)
      - [Understanding SSH Versions](#understanding-ssh-versions)
      - [Understanding OpenSSH Components](#understanding-openssh-components)
      - [Understanding the SSH Connection Process](#understanding-the-ssh-connection-process)
      - [Understanding SSH Encryption](#understanding-ssh-encryption)
      - [Understanding the SSH Default Port](#understanding-the-ssh-default-port)
      - [Installing OpenSSH](#installing-openssh)
      - [Understanding SSH Host Keys](#understanding-ssh-host-keys)
    - [Connecting to Remote Systems](#connecting-to-remote-systems)
      - [Understanding the SSH Command Syntax](#understanding-the-ssh-command-syntax)
      - [Connecting to a Remote Server](#connecting-to-a-remote-server)
      - [Connecting to a Different SSH Port](#connecting-to-a-different-ssh-port)
      - [Connecting with a Specific Private Key](#connecting-with-a-specific-private-key)
      - [Executing Commands on Remote Systems](#executing-commands-on-remote-systems)
      - [Understanding SSH Configuration Options](#understanding-ssh-configuration-options)
      - [Using SSH Verbose Mode](#using-ssh-verbose-mode)
      - [Using SSH Configuration Files](#using-ssh-configuration-files)
      - [Using Multiple SSH Host Configurations](#using-multiple-ssh-host-configurations)
      - [Connecting Through a Jump Host](#connecting-through-a-jump-host)
      - [Understanding SSH Port Forwarding](#understanding-ssh-port-forwarding)
      - [Keeping SSH Sessions Alive](#keeping-ssh-sessions-alive)
    - [Managing SSH Keys](#managing-ssh-keys)
      - [Understanding Public-Key Authentication](#understanding-public-key-authentication)
      - [Understanding SSH Key Algorithms](#understanding-ssh-key-algorithms)
      - [Generating an SSH Key Pair](#generating-an-ssh-key-pair)
      - [Generating an RSA Key Pair](#generating-an-rsa-key-pair)
      - [Understanding SSH Key Files](#understanding-ssh-key-files)
      - [Understanding SSH File Permissions](#understanding-ssh-file-permissions)
      - [Installing a Public Key on a Remote Server](#installing-a-public-key-on-a-remote-server)
      - [Testing Public-Key Authentication](#testing-public-key-authentication)
      - [Understanding ssh-agent](#understanding-ssh-agent)
      - [Understanding SSH Host Key Verification](#understanding-ssh-host-key-verification)
    - [Configuring the SSH Server](#configuring-the-ssh-server)
      - [Understanding the SSH Server Service](#understanding-the-ssh-server-service)
      - [Understanding the SSH Server Configuration File](#understanding-the-ssh-server-configuration-file)
      - [Changing the SSH Listening Port](#changing-the-ssh-listening-port)
      - [Configuring the SSH Listening Address](#configuring-the-ssh-listening-address)
      - [Configuring Public-Key Authentication](#configuring-public-key-authentication)
      - [Configuring Password Authentication](#configuring-password-authentication)
      - [Configuring Root Login](#configuring-root-login)
      - [Limiting Authentication Attempts](#limiting-authentication-attempts)
      - [Configuring Maximum Sessions](#configuring-maximum-sessions)
      - [Configuring Idle Session Timeouts](#configuring-idle-session-timeouts)
      - [Restricting SSH Access to Specific Users](#restricting-ssh-access-to-specific-users)
      - [Validating SSH Server Configuration](#validating-ssh-server-configuration)
      - [Applying SSH Server Configuration Changes](#applying-ssh-server-configuration-changes)
      - [Understanding SSH Server Logs](#understanding-ssh-server-logs)
    - [Securing SSH Connections](#securing-ssh-connections)
      - [Using Strong Authentication Methods](#using-strong-authentication-methods)
      - [Disabling Password Authentication](#disabling-password-authentication)
      - [Disabling Direct Root Login](#disabling-direct-root-login)
      - [Restricting SSH Access](#restricting-ssh-access)
      - [Protecting Private Keys](#protecting-private-keys)
      - [Managing Authorized Keys](#managing-authorized-keys)
      - [Understanding Brute-Force Attacks](#understanding-brute-force-attacks)
      - [Using Fail2ban](#using-fail2ban)
      - [Monitoring SSH Authentication Activity](#monitoring-ssh-authentication-activity)
      - [Disabling Unnecessary SSH Features](#disabling-unnecessary-ssh-features)
      - [Keeping OpenSSH Updated](#keeping-openssh-updated)
      - [Understanding SSH Security Best Practices](#understanding-ssh-security-best-practices)
      - [Summary](#summary-1)
      - [Additional Resources](#additional-resources-8)
  - [Network File Transfer](#network-file-transfer)
    - [Transferring Files with SCP](#transferring-files-with-scp)
      - [Understanding SCP Architecture](#understanding-scp-architecture)
      - [Understanding SCP Command Syntax](#understanding-scp-command-syntax)
      - [Copying a Local File to a Remote Server](#copying-a-local-file-to-a-remote-server)
      - [Copying a Remote File to the Local System](#copying-a-remote-file-to-the-local-system)
      - [Copying Directories with SCP](#copying-directories-with-scp)
      - [Specifying a Different SSH Port](#specifying-a-different-ssh-port)
      - [Using a Specific SSH Private Key](#using-a-specific-ssh-private-key)
      - [Preserving File Attributes](#preserving-file-attributes)
      - [Limiting Transfer Bandwidth](#limiting-transfer-bandwidth)
      - [Displaying Transfer Progress](#displaying-transfer-progress)
      - [Copying Files Between Two Remote Systems](#copying-files-between-two-remote-systems)
      - [Understanding Important SCP Options](#understanding-important-scp-options)
      - [Understanding SCP Limitations](#understanding-scp-limitations)
    - [Transferring Files with SFTP](#transferring-files-with-sftp)
      - [Understanding SFTP Architecture](#understanding-sftp-architecture)
      - [Understanding SFTP Command Syntax](#understanding-sftp-command-syntax)
      - [Navigating Remote Directories](#navigating-remote-directories)
      - [Uploading Files with SFTP](#uploading-files-with-sftp)
      - [Downloading Files with SFTP](#downloading-files-with-sftp)
      - [Transferring Multiple Files](#transferring-multiple-files)
      - [Managing Remote Directories](#managing-remote-directories)
      - [Managing Remote Files](#managing-remote-files)
      - [Understanding SFTP Local and Remote Commands](#understanding-sftp-local-and-remote-commands)
      - [Using SFTP in Batch Mode](#using-sftp-in-batch-mode)
      - [Understanding SFTP Security](#understanding-sftp-security)
      - [Restricting Users to SFTP Access](#restricting-users-to-sftp-access)
      - [Understanding SFTP Limitations](#understanding-sftp-limitations)
    - [Synchronizing Files with rsync](#synchronizing-files-with-rsync)
      - [Understanding How Rsync Works](#understanding-how-rsync-works)
      - [Understanding Rsync Command Syntax](#understanding-rsync-command-syntax)
      - [Synchronizing Local Directories](#synchronizing-local-directories)
      - [Understanding Trailing Slashes](#understanding-trailing-slashes)
      - [Synchronizing Files to a Remote Server](#synchronizing-files-to-a-remote-server)
      - [Synchronizing Files from a Remote Server](#synchronizing-files-from-a-remote-server)
      - [Using Rsync with a Different SSH Port](#using-rsync-with-a-different-ssh-port)
      - [Understanding Rsync Archive Mode](#understanding-rsync-archive-mode)
      - [Understanding Rsync Dry Run](#understanding-rsync-dry-run)
      - [Deleting Files from the Destination](#deleting-files-from-the-destination)
      - [Excluding Files and Directories](#excluding-files-and-directories)
      - [Using Include and Exclude Rules](#using-include-and-exclude-rules)
      - [Compressing Data During Transfer](#compressing-data-during-transfer)
      - [Displaying Transfer Progress](#displaying-transfer-progress-1)
      - [Resuming Interrupted Transfers](#resuming-interrupted-transfers)
      - [Limiting Rsync Bandwidth](#limiting-rsync-bandwidth)
      - [Using Rsync in Backup Operations](#using-rsync-in-backup-operations)
      - [Understanding Rsync Daemon Mode](#understanding-rsync-daemon-mode)
      - [Understanding Important Rsync Options](#understanding-important-rsync-options)
      - [Understanding Rsync Limitations](#understanding-rsync-limitations)
    - [Understanding FTP and TFTP](#understanding-ftp-and-tftp)
      - [Understanding FTP](#understanding-ftp)
      - [Understanding FTP Architecture](#understanding-ftp-architecture)
      - [Understanding Active FTP](#understanding-active-ftp)
      - [Understanding Passive FTP](#understanding-passive-ftp)
      - [Understanding FTP Commands](#understanding-ftp-commands)
      - [Connecting to an FTP Server](#connecting-to-an-ftp-server)
      - [Working with FTP Commands](#working-with-ftp-commands)
      - [Understanding FTP Transfer Modes](#understanding-ftp-transfer-modes)
      - [Understanding FTP Security Risks](#understanding-ftp-security-risks)
      - [Understanding FTPS](#understanding-ftps)
      - [Understanding TFTP](#understanding-tftp)
      - [Understanding TFTP Architecture](#understanding-tftp-architecture)
      - [Understanding TFTP Operations](#understanding-tftp-operations)
      - [Understanding TFTP Limitations](#understanding-tftp-limitations)
      - [Installing a TFTP Client](#installing-a-tftp-client)
      - [Understanding FTP and TFTP Ports](#understanding-ftp-and-tftp-ports)
      - [Comparing File Transfer Protocols](#comparing-file-transfer-protocols)
      - [Choosing the Right File Transfer Tool](#choosing-the-right-file-transfer-tool)
      - [Best Practices for Network File Transfers](#best-practices-for-network-file-transfers)
      - [Summary](#summary-2)
      - [Additional Resources](#additional-resources-9)
  - [Network Troubleshooting and Monitoring](#network-troubleshooting-and-monitoring)
    - [Testing Connectivity with ping](#testing-connectivity-with-ping)
      - [Understanding ICMP](#understanding-icmp)
      - [Understanding How ping Works](#understanding-how-ping-works)
      - [Testing Connectivity to an IP Address](#testing-connectivity-to-an-ip-address)
      - [Testing Connectivity to a Hostname](#testing-connectivity-to-a-hostname)
      - [Limiting the Number of Packets](#limiting-the-number-of-packets)
      - [Controlling the Packet Interval](#controlling-the-packet-interval)
      - [Setting Packet Size](#setting-packet-size)
      - [Understanding TTL](#understanding-ttl)
      - [Testing IPv4 and IPv6 Connectivity](#testing-ipv4-and-ipv6-connectivity)
      - [Understanding Packet Loss](#understanding-packet-loss)
      - [Understanding Network Latency](#understanding-network-latency)
      - [Testing MTU and Fragmentation](#testing-mtu-and-fragmentation)
      - [Using ping in Scripts](#using-ping-in-scripts)
      - [Understanding ping Limitations](#understanding-ping-limitations)
    - [Tracing Routes with traceroute](#tracing-routes-with-traceroute)
      - [Understanding How traceroute Works](#understanding-how-traceroute-works)
      - [Running traceroute](#running-traceroute)
      - [Understanding Traceroute Probes](#understanding-traceroute-probes)
      - [Understanding Different Traceroute Methods](#understanding-different-traceroute-methods)
      - [Understanding Traceroute Options](#understanding-traceroute-options)
      - [Understanding Asterisks in Traceroute Output](#understanding-asterisks-in-traceroute-output)
      - [Understanding Hop Latency](#understanding-hop-latency)
      - [Understanding traceroute and Routing Problems](#understanding-traceroute-and-routing-problems)
      - [Using tracepath](#using-tracepath)
      - [Understanding mtr](#understanding-mtr)
    - [Inspecting Connections with ss](#inspecting-connections-with-ss)
      - [Understanding Network Sockets](#understanding-network-sockets-1)
      - [Understanding TCP Socket States](#understanding-tcp-socket-states)
      - [Understanding ss Command Syntax](#understanding-ss-command-syntax)
      - [Displaying All Listening TCP and UDP Ports](#displaying-all-listening-tcp-and-udp-ports)
      - [Displaying All TCP Connections](#displaying-all-tcp-connections)
      - [Displaying All UDP Sockets](#displaying-all-udp-sockets)
      - [Displaying Established Connections](#displaying-established-connections)
      - [Displaying Process Information](#displaying-process-information)
      - [Displaying Socket Statistics](#displaying-socket-statistics)
      - [Filtering by Port Number](#filtering-by-port-number)
      - [Filtering by IP Address](#filtering-by-ip-address)
      - [Displaying IPv4 and IPv6 Connections](#displaying-ipv4-and-ipv6-connections)
      - [Understanding Receive and Send Queues](#understanding-receive-and-send-queues)
      - [Understanding Important ss Options](#understanding-important-ss-options)
      - [Comparing ss and netstat](#comparing-ss-and-netstat)
    - [Inspecting Network Traffic](#inspecting-network-traffic)
      - [Understanding Packet Capture](#understanding-packet-capture)
      - [Understanding tcpdump](#understanding-tcpdump)
      - [Installing tcpdump](#installing-tcpdump)
      - [Listing Available Network Interfaces](#listing-available-network-interfaces)
      - [Capturing Packets on an Interface](#capturing-packets-on-an-interface)
      - [Limiting the Number of Captured Packets](#limiting-the-number-of-captured-packets)
      - [Displaying Numeric Addresses](#displaying-numeric-addresses)
      - [Capturing Specific Protocols](#capturing-specific-protocols)
      - [Filtering by IP Address](#filtering-by-ip-address-1)
      - [Filtering by Port](#filtering-by-port)
      - [Combining Packet Filters](#combining-packet-filters)
      - [Inspecting TCP Connections](#inspecting-tcp-connections)
      - [Capturing DNS Traffic](#capturing-dns-traffic)
      - [Displaying Packet Contents](#displaying-packet-contents)
      - [Saving Packet Captures](#saving-packet-captures)
      - [Capturing Traffic with a Time Limit](#capturing-traffic-with-a-time-limit)
      - [Understanding tshark](#understanding-tshark)
      - [Understanding Wireshark](#understanding-wireshark)
      - [Understanding Packet Capture Permissions](#understanding-packet-capture-permissions)
      - [Understanding Network Traffic Inspection Limitations](#understanding-network-traffic-inspection-limitations)
    - [Monitoring Network Usage](#monitoring-network-usage)
      - [Understanding Network Bandwidth](#understanding-network-bandwidth)
      - [Understanding Incoming and Outgoing Traffic](#understanding-incoming-and-outgoing-traffic)
      - [Monitoring Interface Statistics with ip](#monitoring-interface-statistics-with-ip)
      - [Monitoring Network Usage with nload](#monitoring-network-usage-with-nload)
      - [Monitoring Connections with iftop](#monitoring-connections-with-iftop)
      - [Monitoring Per-Process Network Usage with nethogs](#monitoring-per-process-network-usage-with-nethogs)
      - [Monitoring Network Traffic with vnstat](#monitoring-network-traffic-with-vnstat)
      - [Monitoring Network Usage with sar](#monitoring-network-usage-with-sar)
      - [Monitoring Network Usage with bmon](#monitoring-network-usage-with-bmon)
      - [Monitoring Network Usage with iptraf-ng](#monitoring-network-usage-with-iptraf-ng)
      - [Monitoring Interface Performance with ethtool](#monitoring-interface-performance-with-ethtool)
      - [Monitoring Network Traffic Over Time](#monitoring-network-traffic-over-time)
      - [Understanding Network Monitoring Metrics](#understanding-network-monitoring-metrics)
      - [Understanding Network Troubleshooting Workflow](#understanding-network-troubleshooting-workflow)
      - [Common Network Problems and Diagnostic Commands](#common-network-problems-and-diagnostic-commands)
      - [Best Practices for Network Troubleshooting and Monitoring](#best-practices-for-network-troubleshooting-and-monitoring)
      - [Summary](#summary-3)
      - [Additional Resources](#additional-resources-10)
  - [Practical Exercises](#practical-exercises)
    - [Exercise 1 — Understanding Network Fundamentals](#exercise-1--understanding-network-fundamentals)
    - [Exercise 2 — Understanding TCP/IP and IP Addressing](#exercise-2--understanding-tcpip-and-ip-addressing)
    - [Exercise 3 — Working with Network Interfaces and Ethernet](#exercise-3--working-with-network-interfaces-and-ethernet)
    - [Exercise 4 — Configuring Network Interfaces and IP Addresses](#exercise-4--configuring-network-interfaces-and-ip-addresses)
    - [Exercise 5 — Understanding DHCP](#exercise-5--understanding-dhcp)
    - [Exercise 6 — Understanding IP Routing](#exercise-6--understanding-ip-routing)
    - [Exercise 7 — Understanding DNS](#exercise-7--understanding-dns)
    - [Exercise 8 — Netfilter and Firewall Management](#exercise-8--netfilter-and-firewall-management)
    - [Exercise 9 — SSH and Remote Access](#exercise-9--ssh-and-remote-access)
    - [Exercise 10 — Network File Transfer](#exercise-10--network-file-transfer)
    - [Exercise 11 — Testing Connectivity with ping](#exercise-11--testing-connectivity-with-ping)
    - [Exercise 12 — Tracing Routes with traceroute](#exercise-12--tracing-routes-with-traceroute)
    - [Exercise 13 — Inspecting Connections with ss](#exercise-13--inspecting-connections-with-ss)
    - [Exercise 14 — Inspecting Network Traffic with tcpdump](#exercise-14--inspecting-network-traffic-with-tcpdump)
    - [Exercise 15 — Monitoring Network Usage](#exercise-15--monitoring-network-usage)
    - [Exercise 16 — Network Troubleshooting with Command Pipelines](#exercise-16--network-troubleshooting-with-command-pipelines)
    - [Exercise 17 — Network Troubleshooting Scenarios](#exercise-17--network-troubleshooting-scenarios)
    - [Exercise 18 — Final Challenge: Complete Linux Network Administration](#exercise-18--final-challenge-complete-linux-network-administration)
    - [Exercise 19 — Networking Knowledge Check](#exercise-19--networking-knowledge-check)
    - [Exercise 20 — Completion Checklist](#exercise-20--completion-checklist)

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

Network interfaces and Ethernet are essential components of Linux networking. They provide the mechanisms through which a Linux system connects to local networks, exchanges frames, and communicates with other devices.

A network interface represents a connection point between the Linux networking stack and a network technology. It may correspond to physical hardware, such as an Ethernet adapter or wireless card, or to a virtual device created by the operating system.

Ethernet is one of the most widely used technologies for local area networks (LANs). It defines how devices communicate over a local network using frames and MAC addresses.

Understanding network interfaces, MAC addressing, Ethernet frames, and address resolution protocols is essential for configuring Linux networking, managing connectivity, and troubleshooting communication problems.

### Understanding Network Interfaces

A network interface is a logical connection point that allows a Linux system to send and receive network traffic.

Network interfaces connect the Linux networking stack to physical or virtual network devices. Each interface can have its own configuration, including IP addresses, MAC addresses, routing information, and operational state.

A Linux system may have multiple network interfaces, allowing it to connect to different networks simultaneously.

For example, a server may have:

- One Ethernet interface connected to an internal network.
- Another Ethernet interface connected to an external network.
- A wireless interface used for management.
- A loopback interface for local communication.
- Virtual interfaces used by containers or virtual machines.

#### Physical Network Interfaces

Physical network interfaces are associated with actual networking hardware.

Common examples include:

**1. Ethernet Interfaces**

Ethernet interfaces provide wired network connectivity through Ethernet adapters.

Examples:

```text
eth0
eth1
enp0s3
ens33
eno1
```

These interfaces connect systems to switches, routers, and other Ethernet devices.

**2. Wireless Interfaces**

Wireless interfaces provide network connectivity through Wi-Fi adapters.

Examples:

```text
wlan0
wlan1
wlp2s0
```

Wireless interfaces use IEEE 802.11 technologies rather than Ethernet over a wired physical medium.

However, Linux exposes wireless devices through the same general network interface architecture.

#### Virtual Network Interfaces

Virtual network interfaces are software-based interfaces created by the Linux kernel or networking software.

They are commonly used in virtualization, containerization, network isolation, and advanced routing configurations.

Important virtual interface types include:

**1. Loopback Interface**

The loopback interface allows a system to communicate with itself without sending traffic through a physical network adapter.

Its standard name is:

```text
lo
```

Common addresses include:

```text
IPv4: 127.0.0.1
IPv6: ::1
```

The loopback interface is useful for testing local applications and network services.

Example:

```bash
ping -c 4 127.0.0.1
```

**2. Virtual Ethernet Interfaces (veth)**

A veth pair consists of two connected virtual Ethernet interfaces.

Packets transmitted through one endpoint are received by the other endpoint.

Example:

```text
+------------------+       +------------------+
| Container        |       | Host             |
|                  |       |                  |
| eth0             | <---> | veth1234         |
+------------------+       +------------------+
```

Veth pairs are commonly used to connect Linux containers to host bridges.

Inspect veth interfaces:

```bash
ip -d link show type veth
```

**3. Bridge Interfaces**

A Linux bridge connects multiple network interfaces at Layer 2.

It behaves similarly to a physical Ethernet switch by forwarding Ethernet frames between connected ports.

Example:

```text
          +----------------+
          | Linux Bridge   |
          | br0            |
          +----------------+
             /        \
            /          \
       +-------+    +-------+
       | veth0 |    | veth1 |
       +-------+    +-------+
          |             |
     Container 1   Container 2
```

Create a bridge:

```bash
sudo ip link add br0 type bridge
```

Attach an interface:

```bash
sudo ip link set eth0 master br0
```

Enable the bridge:

```bash
sudo ip link set br0 up
```

Inspect bridge information:

```bash
bridge link show
```

**4. VLAN Interfaces**

A VLAN interface allows a physical network connection to carry traffic belonging to a specific Virtual LAN.

VLANs logically separate network traffic into different broadcast domains.

Example:

```text
eth0.10
eth0.20
```

Create a VLAN interface:

```bash
sudo ip link add link eth0 name eth0.10 type vlan id 10
```

Enable it:

```bash
sudo ip link set eth0.10 up
```

Inspect VLAN configuration:

```bash
ip -d link show type vlan
```

VLAN configuration also requires compatible switch configuration when communicating through a physical network.

**5. Bonding Interfaces**

Network bonding combines multiple physical network interfaces into one logical interface.

It can provide:

- Network redundancy.
- Improved availability.
- Load balancing.
- Increased aggregate bandwidth in supported configurations.

Example:

```text
+----------------------+
| Bond Interface       |
| bond0                |
+----------------------+
       /       \
      /         \
  +------+   +------+
  | eth0 |   | eth1 |
  +------+   +------+
```

Linux bonding supports several modes, including:

| Mode | Name | Description |
|---|---|---|
| 0 | balance-rr | Round-robin transmission |
| 1 | active-backup | One active interface with backup |
| 2 | balance-xor | XOR-based load balancing |
| 4 | 802.3ad | IEEE 802.3ad link aggregation |
| 5 | balance-tlb | Adaptive transmit load balancing |
| 6 | balance-alb | Adaptive load balancing |

Mode 4 requires compatible switch-side link aggregation configuration.

**6. TUN and TAP Interfaces**

TUN and TAP are virtual network interfaces commonly used by VPN software and tunneling applications.

- TUN operates with Layer 3 IP packets.
- TAP operates with Layer 2 Ethernet frames.

They allow applications to interact with virtual network traffic through a network interface.

Inspect available TUN/TAP devices:

```bash
ls -l /dev/net/tun
```

These devices are commonly used by VPN solutions and network virtualization software.

#### Understanding Network Interface Naming

Linux distributions commonly use predictable network interface names instead of relying exclusively on traditional names such as `eth0`.

Examples:

```text
eno1
ens33
enp0s3
wlp2s0
```

Common prefixes include:

| Prefix | Meaning |
|---|---|
| en | Ethernet |
| wl | Wireless LAN |
| ww | Wireless WAN |
| lo | Loopback |

The naming scheme may include information about the physical location or connection type of the device.

Predictable naming helps prevent interface names from changing unexpectedly when hardware or boot order changes.

The actual naming behavior depends on system configuration, firmware, hardware, and distribution policies.

#### Inspecting Available Network Interfaces

Linux provides several commands for identifying network interfaces.

Display all interfaces:

```bash
ip link show
```

Display interfaces in a compact format:

```bash
ip -br link
```

Display configured IP addresses:

```bash
ip addr show
```

Display network devices:

```bash
ls /sys/class/net/
```

Inspect a specific interface:

```bash
ip link show dev eth0
```

Display detailed interface information:

```bash
ip -details link show
```

The `/sys/class/net/` directory provides information about network interfaces exposed by the kernel.

For example:

```bash
ls -l /sys/class/net/eth0/
```

#### Understanding Interface States

Network interfaces have administrative and operational states.

**Administrative State**

The administrative state indicates whether an interface has been enabled or disabled through configuration.

Common values include:

- UP — Administratively enabled.
- DOWN — Administratively disabled.

**Operational State**

The operational state describes whether the interface is operational according to the kernel and its underlying device.

Common values include:

- UP — Operational.
- DOWN — Not operational.
- UNKNOWN — Operational state cannot be determined reliably.
- LOWER_UP — The lower-level connection reports that the link is operational.

An interface can be administratively UP while its physical Ethernet connection is disconnected.

For example:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
```

This indicates that the interface is enabled and its lower-level link is operational.

Inspect interface states:

```bash
ip link show
```

Display a compact status:

```bash
ip -br link
```

#### Understanding Interface MTU

MTU stands for Maximum Transmission Unit.

It defines the maximum size of a network-layer packet that can be carried by an interface without requiring fragmentation at that layer.

For standard Ethernet, the commonly used IP MTU is:

```text
1500 bytes
```

Some networks support larger MTUs, commonly called Jumbo Frames.

For example:

```text
9000 bytes
```

Jumbo Frames require compatible configuration across the network path.

Inspect an interface MTU:

```bash
ip link show dev eth0
```

Change the MTU temporarily:

```bash
sudo ip link set dev eth0 mtu 9000
```

Restore the standard Ethernet MTU:

```bash
sudo ip link set dev eth0 mtu 1500
```

Incorrect MTU settings can cause connectivity problems, packet loss, or performance issues.

#### Understanding Interface Statistics

Linux maintains network statistics for each interface.

These statistics help administrators identify network traffic patterns and possible communication problems.

Inspect interface statistics:

```bash
ip -s link show
```

Inspect a specific interface:

```bash
ip -s link show dev eth0
```

Important statistics include:

| Statistic | Description |
|---|---|
| RX bytes | Total received data |
| RX packets | Number of received packets |
| RX errors | Receive errors |
| RX dropped | Received packets dropped |
| TX bytes | Total transmitted data |
| TX packets | Number of transmitted packets |
| TX errors | Transmission errors |
| TX dropped | Transmitted packets dropped |

Additional hardware and driver statistics may be available through:

```bash
sudo ethtool -S eth0
```

The available statistics depend on the network driver and hardware.

---

### Managing Network Interfaces

Linux provides several tools for managing network interfaces.

The modern command-line utility for network interface administration is `ip`, which is part of the `iproute2` package.

Administrators can use it to enable and disable interfaces, assign IP addresses, configure MTU values, inspect interface properties, and manage virtual network devices.

#### Enabling and Disabling Network Interfaces

An interface can be enabled or disabled using the `ip link` command.

Enable an interface:

```bash
sudo ip link set eth0 up
```

Disable an interface:

```bash
sudo ip link set eth0 down
```

Check its current state:

```bash
ip link show dev eth0
```

These commands modify the runtime state of the interface.

They do not necessarily create persistent configuration.

**Important:** Disabling an interface used for an active SSH connection can immediately disconnect your remote session.

Always verify which interface carries your management connection before changing its state.

#### Assigning IPv4 Addresses

An IPv4 address can be assigned to an interface using `ip addr add`.

Example:

```bash
sudo ip addr add 192.168.1.100/24 dev eth0
```

Display the assigned address:

```bash
ip -4 addr show dev eth0
```

Remove the address:

```bash
sudo ip addr del 192.168.1.100/24 dev eth0
```

An interface can have multiple IPv4 addresses.

For example:

```bash
sudo ip addr add 192.168.1.101/24 dev eth0
```

Display all configured addresses:

```bash
ip addr show dev eth0
```

#### Assigning IPv6 Addresses

IPv6 addresses can also be assigned manually.

Example:

```bash
sudo ip -6 addr add 2001:db8:1::100/64 dev eth0
```

Display IPv6 addresses:

```bash
ip -6 addr show dev eth0
```

Remove an IPv6 address:

```bash
sudo ip -6 addr del 2001:db8:1::100/64 dev eth0
```

IPv6 addresses may also be configured automatically through mechanisms such as SLAAC or DHCPv6.

#### Configuring the Default Gateway

A default gateway is the router used when a system needs to send traffic to destinations that do not match more specific routing entries.

Display the routing table:

```bash
ip route show
```

Add a default IPv4 route:

```bash
sudo ip route add default via 192.168.1.1 dev eth0
```

Replace the default route:

```bash
sudo ip route replace default via 192.168.1.254 dev eth0
```

Remove a default route:

```bash
sudo ip route del default
```

For IPv6:

```bash
sudo ip -6 route add default via fe80::1 dev eth0
```

A link-local IPv6 gateway may require the interface to be specified.

Inspect the default route:

```bash
ip route show default
```

**Note:** Adding a default route through `ip route` changes the runtime routing table. Persistent routing configuration must be managed through the system's active network manager.

#### Changing the MTU

The MTU can be changed using `ip link`.

Display the current MTU:

```bash
ip link show dev eth0
```

Set a new MTU:

```bash
sudo ip link set dev eth0 mtu 1400
```

Restore the standard Ethernet MTU:

```bash
sudo ip link set dev eth0 mtu 1500
```

An MTU mismatch can cause communication failures, particularly when traffic passes through VPNs, tunnels, or networks with different MTU requirements.

#### Renaming Network Interfaces

Linux allows administrators to rename network interfaces.

Example:

```bash
sudo ip link set dev eth0 down

sudo ip link set dev eth0 name lan0

sudo ip link set dev lan0 up
```

Inspect the new interface name:

```bash
ip link show
```

Renaming an interface can affect network management profiles, firewall rules, routing configurations, and other services.

The example changes the runtime interface name. Persistent naming should be configured through the appropriate system configuration mechanism.

#### Creating and Managing Virtual Interfaces

Linux can create virtual network interfaces directly through the `ip` command.

**Creating a Dummy Interface**

A dummy interface is a virtual interface that does not represent a physical network connection.

Create one:

```bash
sudo ip link add dummy0 type dummy
```

Enable it:

```bash
sudo ip link set dummy0 up
```

Assign an address:

```bash
sudo ip addr add 192.0.2.10/24 dev dummy0
```

Inspect it:

```bash
ip addr show dev dummy0
```

Remove it:

```bash
sudo ip link delete dummy0
```

**Creating a Virtual Ethernet Pair**

Create a veth pair:

```bash
sudo ip link add veth0 type veth peer name veth1
```

Enable both endpoints:

```bash
sudo ip link set veth0 up

sudo ip link set veth1 up
```

Assign addresses:

```bash
sudo ip addr add 192.0.2.1/24 dev veth0

sudo ip addr add 192.0.2.2/24 dev veth1
```

Test connectivity:

```bash
ping -c 4 192.0.2.2
```

Remove the pair:

```bash
sudo ip link delete veth0
```

Deleting one endpoint also removes the associated peer.

These examples use documentation-only IP address space and are intended for isolated testing.

#### Managing Interfaces with NetworkManager

NetworkManager is widely used to manage network connections on Linux systems.

Its command-line tool is `nmcli`.

Display device status:

```bash
nmcli device status
```

Display all saved connections:

```bash
nmcli connection show
```

Display active connections:

```bash
nmcli connection show --active
```

Inspect a specific device:

```bash
nmcli device show eth0
```

Disconnect an interface:

```bash
sudo nmcli device disconnect eth0
```

Reconnect an interface:

```bash
sudo nmcli device connect eth0
```

The behavior of these commands depends on whether NetworkManager manages the selected device.

#### Configuring Persistent Network Interfaces

Commands such as `ip link set` and `ip addr add` generally modify the current runtime configuration.

Persistent settings should be stored using the network management system active on the Linux distribution.

Common configuration systems include:

- NetworkManager.
- systemd-networkd.
- Netplan.
- Distribution-specific network configuration services.

For example, NetworkManager can create a persistent Ethernet connection:

```bash
sudo nmcli connection add \
  type ethernet \
  ifname eth0 \
  con-name rootbound-ethernet \
  ipv4.method manual \
  ipv4.addresses 192.168.1.100/24 \
  ipv4.gateway 192.168.1.1
```

Activate the connection:

```bash
sudo nmcli connection up rootbound-ethernet
```

Inspect the connection:

```bash
nmcli connection show rootbound-ethernet
```

This example assumes that NetworkManager is installed and manages `eth0`. The IP configuration must also match the actual network.

#### Removing Network Configuration

Remove a temporary IPv4 address:

```bash
sudo ip addr del 192.168.1.100/24 dev eth0
```

Remove a temporary IPv6 address:

```bash
sudo ip -6 addr del 2001:db8:1::100/64 dev eth0
```

Delete a virtual interface:

```bash
sudo ip link delete dummy0
```

Remove a saved NetworkManager connection:

```bash
sudo nmcli connection delete rootbound-ethernet
```

Always verify the interface and connection names before removing configuration.

#### Best Practices for Interface Management

- Inspect an interface before modifying it.
- Use `ip` and `iproute2` for modern Linux networking administration.
- Verify IP addresses and prefix lengths.
- Understand the difference between administrative and operational states.
- Check MTU compatibility across the network path.
- Use the active network manager for persistent configuration.
- Avoid changing remote management interfaces without a recovery plan.
- Test virtual interfaces in an isolated environment.
- Monitor interface statistics for errors and dropped packets.

---

### Understanding MAC Addresses

A MAC address (Media Access Control address) is a link-layer identifier associated with a network interface.

MAC addresses are primarily used to identify network interfaces within local network technologies such as Ethernet.

Unlike IP addresses, which provide logical addressing and routing across networks, MAC addresses are used for local frame delivery.

A MAC address is commonly 48 bits long for Ethernet interfaces.

#### MAC Address Structure

A standard 48-bit MAC address consists of six groups of hexadecimal digits.

Example:

```text
00:1A:2B:3C:4D:5E
```

Each hexadecimal group represents 8 bits.

Therefore:

```text
6 x 8 = 48 bits
```

The address can also be represented in other formats:

```text
00:1A:2B:3C:4D:5E

00-1A-2B-3C-4D-5E

001A.2B3C.4D5E
```

All three formats can represent the same 48-bit address.

#### Understanding the OUI

The first 24 bits of a traditional universally administered MAC address are commonly associated with an Organizationally Unique Identifier (OUI).

The OUI is allocated by IEEE to identify an organization responsible for a block of MAC addresses.

The remaining bits identify an individual interface within that allocation.

Example:

```text
00:1A:2B:3C:4D:5E
|--------| |-----|
    OUI    Device-specific portion
```

Modern MAC address allocation also includes other IEEE assignment formats, so not every address should be interpreted using only a simple OUI lookup.

#### Understanding MAC Address Bits

Two important bits in the first octet help identify MAC address properties.

**1. Individual/Group Bit (I/G)**

This bit determines whether the address represents an individual interface or a group.

- 0 — Individual (Unicast).
- 1 — Group (Multicast).

**2. Universal/Local Bit (U/L)**

This bit indicates whether the address is universally or locally administered.

- 0 — Universally administered.
- 1 — Locally administered.

For example, a MAC address beginning with:

```text
02:...
```

has the locally administered bit set and the individual/group bit cleared.

This is a common format for locally administered unicast addresses.

#### Types of MAC Addresses

MAC addresses can be categorized into three main types.

**1. Unicast MAC Address**

A unicast MAC address identifies a single network interface.

Example:

```text
00:1A:2B:3C:4D:5E
```

Frames sent to a unicast destination are intended for one network interface.

**2. Multicast MAC Address**

A multicast MAC address identifies a group of network interfaces.

Ethernet multicast addresses have the individual/group bit set.

They allow one sender to transmit frames to multiple interested receivers.

**3. Broadcast MAC Address**

The Ethernet broadcast address is:

```text
FF:FF:FF:FF:FF:FF
```

It represents all devices within the local Ethernet broadcast domain.

A broadcast frame is delivered to all devices in that Layer 2 broadcast domain, subject to network configuration.

#### Understanding Universally and Locally Administered Addresses

A universally administered address is assigned according to an IEEE allocation scheme.

A locally administered address is configured locally by software or an administrator.

Locally administered addresses are commonly used in:

- Virtual machines.
- Containers.
- Virtual network interfaces.
- MAC address randomization.
- Custom network configurations.

A Linux administrator can change an interface's MAC address temporarily using `ip link`.

Example:

```bash
sudo ip link set dev eth0 down

sudo ip link set dev eth0 address 02:11:22:33:44:55

sudo ip link set dev eth0 up
```

Verify the new address:

```bash
ip link show dev eth0
```

The new address may be overwritten by NetworkManager or another network management service.

Changing a MAC address can disrupt network connectivity and may violate network access policies.

#### Inspecting MAC Addresses in Linux

Display all network interfaces and their MAC addresses:

```bash
ip link show
```

Display a compact interface list:

```bash
ip -br link
```

Inspect a specific interface:

```bash
ip link show dev eth0
```

Read the MAC address directly from sysfs:

```bash
cat /sys/class/net/eth0/address
```

Display detailed interface information:

```bash
ip -details link show dev eth0
```

The `ethtool` utility can also display supported hardware information:

```bash
sudo ethtool -P eth0
```

The permanent hardware address may not be available for every virtual or physical interface.

#### Understanding MAC Address Randomization

Some systems use MAC address randomization to improve privacy.

For example, wireless clients may use different locally administered MAC addresses when connecting to different Wi-Fi networks.

This makes it more difficult for network observers to track a device using a single persistent MAC address.

NetworkManager supports MAC address configuration policies for managed connections.

Inspect a connection's settings:

```bash
nmcli connection show
```

Inspect relevant MAC settings:

```bash
nmcli connection show "Connection Name" | grep -i mac
```

The exact configuration depends on the NetworkManager version and the selected connection type.

#### MAC Addresses and Network Communication

MAC addresses are important for communication within a local network.

Consider two devices:

```text
Device A:
IP: 192.168.1.10
MAC: 00:11:22:33:44:55

Device B:
IP: 192.168.1.20
MAC: 00:AA:BB:CC:DD:EE
```

When Device A communicates with Device B on the same subnet, it needs the destination MAC address to construct an Ethernet frame.

For IPv4, ARP is commonly used to discover this address.

For IPv6, Neighbor Discovery performs the corresponding address resolution function.

If the destination is on another network, the sender normally uses the MAC address of its next-hop router rather than the destination host's MAC address.

This distinction is essential for understanding how IP routing and Ethernet forwarding work together.

---

### Understanding Ethernet

Ethernet is a family of wired networking technologies standardized by IEEE 802.3.

It is widely used in local area networks to connect computers, servers, switches, routers, and other network devices.

Ethernet defines frame formats, MAC addressing, and communication mechanisms for transmitting data across a local network.

Modern Ethernet networks commonly use switches to forward frames between connected devices.

#### Understanding Ethernet Standards

Ethernet has evolved through multiple standards with different transmission speeds and physical media.

Common Ethernet speeds include:

| Standard | Speed | Common Name |
|---|---:|---|
| IEEE 802.3i | 10 Mbps | 10BASE-T |
| IEEE 802.3u | 100 Mbps | Fast Ethernet |
| IEEE 802.3ab | 1 Gbps | 1000BASE-T |
| IEEE 802.3an | 10 Gbps | 10GBASE-T |
| IEEE 802.3bz | 2.5 / 5 Gbps | Multi-Gigabit Ethernet |
| IEEE 802.3ae | 10 Gbps | 10 Gigabit Ethernet over fiber |

Ethernet can operate over copper cables or fiber-optic connections.

The supported speed depends on the network adapter, cable, switch, and physical network configuration.

#### Understanding Ethernet Frames

Ethernet transmits data using frames.

An Ethernet frame contains addressing information, a type or length field, payload data, and an error-detection field.

A simplified Ethernet II frame structure is:

```text
+-----------------------+
| Destination MAC       | 6 bytes
+-----------------------+
| Source MAC            | 6 bytes
+-----------------------+
| EtherType             | 2 bytes
+-----------------------+
| Payload               | 46 - 1500 bytes
+-----------------------+
| Frame Check Sequence  | 4 bytes
+-----------------------+
```

The standard Ethernet II header is 14 bytes long.

The Frame Check Sequence (FCS) is used for error detection.

The usual minimum Ethernet frame size is 64 bytes, and the maximum standard Ethernet frame size is commonly 1518 bytes, excluding the preamble and Start Frame Delimiter.

With a single 802.1Q VLAN tag, the maximum frame size is commonly 1522 bytes.

These sizes assume standard Ethernet framing without additional extensions such as jumbo frames.

#### Understanding Ethernet Frame Fields

**1. Destination MAC Address**

Identifies the intended receiving interface or group of interfaces.

**2. Source MAC Address**

Identifies the transmitting interface.

**3. EtherType**

Identifies the protocol carried in the Ethernet payload.

Common EtherType values include:

| EtherType | Protocol |
|---|---|
| 0x0800 | IPv4 |
| 0x0806 | ARP |
| 0x86DD | IPv6 |
| 0x8100 | IEEE 802.1Q VLAN-tagged frame |

**4. Payload**

Contains the data being transported.

For example, an Ethernet frame may carry an IPv4 packet, IPv6 packet, or ARP message.

**5. Frame Check Sequence**

Contains a cyclic redundancy check value used to detect frame corruption.

Frames with invalid FCS values are normally discarded by receiving Ethernet hardware.

#### Understanding Ethernet Communication

Ethernet devices communicate through frames within a local network segment.

Consider three systems connected to a switch:

```text
             +----------+
             |  Switch  |
             +----------+
              /   |   \
             /    |    \
            /     |     \
       +------+ +------+ +------+
       | PC 1 | | PC 2 | | PC 3 |
       +------+ +------+ +------+
```

When PC 1 sends a frame to PC 2:

1. PC 1 determines the destination MAC address.
2. PC 1 creates an Ethernet frame.
3. The frame is transmitted through its network interface.
4. The switch receives the frame.
5. The switch checks its MAC address forwarding table.
6. The switch forwards the frame through the appropriate port.
7. PC 2 receives and processes the frame.

If the destination MAC address is unknown to the switch, it may flood the frame through other ports within the same VLAN, excluding the incoming port.

Broadcast frames are also forwarded within their broadcast domain.

#### Understanding Ethernet Switches

An Ethernet switch connects devices within a local network.

It operates primarily at Layer 2 of the OSI model.

Switches maintain a MAC address table, sometimes called a forwarding database (FDB).

This table associates MAC addresses with switch ports.

The switch learns MAC addresses by examining the source MAC address of incoming frames.

Example:

| MAC Address | Switch Port |
|---|---|
| 00:11:22:33:44:55 | Port 1 |
| 00:AA:BB:CC:DD:EE | Port 2 |
| 00:12:34:56:78:90 | Port 3 |

When a frame arrives, the switch uses the destination MAC address to determine where it should be forwarded.

Linux bridges also maintain forwarding databases.

Inspect the Linux bridge forwarding database:

```bash
bridge fdb show
```

Inspect bridge interfaces:

```bash
bridge link show
```

#### Understanding Collision Domains and Broadcast Domains

A collision domain is a network segment in which devices could experience frame transmission collisions.

Traditional shared Ethernet networks using hubs had a shared collision domain.

Modern switched full-duplex Ethernet links generally eliminate collisions on each link.

A broadcast domain is the network segment within which Layer 2 broadcast frames are forwarded.

VLANs are commonly used to separate a switched network into multiple broadcast domains.

Routers separate broadcast domains because they do not normally forward Ethernet broadcasts between IP networks.

#### Understanding VLANs

A VLAN (Virtual Local Area Network) logically separates a physical Ethernet network into multiple Layer 2 networks.

VLANs allow administrators to separate traffic without requiring physically separate switches for every network segment.

Example:

```text
              +----------------+
              | Managed Switch |
              +----------------+
                 /          \
                /            \
          VLAN 10            VLAN 20
          Users              Servers
```

IEEE 802.1Q defines a VLAN tagging mechanism that inserts a VLAN tag into an Ethernet frame.

The VLAN tag includes:

- Tag Protocol Identifier (TPID).
- Priority Code Point (PCP).
- Drop Eligible Indicator (DEI).
- VLAN Identifier (VID).

The VLAN Identifier is 12 bits long, allowing VLAN IDs from 0 to 4095, although some values are reserved and ordinary VLAN IDs are commonly 1 through 4094.

Linux can create VLAN interfaces using:

```bash
sudo ip link add link eth0 name eth0.10 type vlan id 10
```

Inspect VLAN interfaces:

```bash
ip -d link show type vlan
```

VLAN tagging requires compatible switch port configuration.

#### Understanding Full-Duplex and Half-Duplex

Ethernet interfaces can operate in different duplex modes.

**Half-Duplex**

Devices can transmit or receive at a given time, but not both simultaneously.

This mode is associated with older shared Ethernet technologies.

**Full-Duplex**

Devices can transmit and receive simultaneously.

Modern switched Ethernet networks commonly operate in full-duplex mode.

Inspect interface speed and duplex:

```bash
sudo ethtool eth0
```

Look for output similar to:

```text
Speed: 1000Mb/s
Duplex: Full
Auto-negotiation: on
Link detected: yes
```

Actual output depends on the hardware and driver.

#### Inspecting Ethernet Interfaces with ethtool

`ethtool` is a utility for querying and managing Ethernet device settings.

Install it on Debian or Ubuntu:

```bash
sudo apt install ethtool
```

On Fedora:

```bash
sudo dnf install ethtool
```

Display interface information:

```bash
sudo ethtool eth0
```

Display supported link modes:

```bash
sudo ethtool eth0 | grep -A 20 "Supported link modes"
```

Display driver information:

```bash
sudo ethtool -i eth0
```

Display statistics:

```bash
sudo ethtool -S eth0
```

Display the permanent MAC address:

```bash
sudo ethtool -P eth0
```

Some operations and statistics may not be supported by virtual interfaces or particular drivers.

#### Understanding Ethernet and MTU

Ethernet commonly uses an IP MTU of 1500 bytes.

The MTU determines the maximum IP packet size that can be transmitted through an interface without IP-layer fragmentation.

Jumbo Frames allow larger payloads in environments where all relevant network devices support compatible MTU values.

For example:

```bash
sudo ip link set dev eth0 mtu 9000
```

Jumbo Frames must be configured consistently across the relevant network path.

An inconsistent MTU can cause packet loss or connectivity issues, especially when Path MTU Discovery is not functioning correctly.

#### Best Practices for Ethernet Administration

- Verify Ethernet link status before troubleshooting higher network layers.
- Check interface speed and duplex settings.
- Use compatible MTU values across the network path.
- Understand how switches learn MAC addresses.
- Use VLANs to separate network traffic when appropriate.
- Monitor interface errors and dropped frames.
- Use `ethtool` to inspect supported hardware features.
- Verify switch configuration before troubleshooting VLAN connectivity.

---

### Understanding ARP and RARP

ARP and RARP are protocols historically associated with mapping between network-layer and link-layer addressing.

ARP is still an important part of IPv4 networking.

RARP is an obsolete protocol that was historically used to discover an IPv4 address from a device's MAC address.

Understanding these protocols helps explain how devices discover local network destinations and how Ethernet communication works with IP addressing.

#### Understanding Address Resolution Protocol (ARP)

Address Resolution Protocol (ARP) is used in IPv4 networks to discover the MAC address associated with an IPv4 address on the local network.

IP addresses provide logical addressing, while Ethernet requires a destination MAC address to deliver a frame on the local link.

ARP connects these two addressing systems.

For example, suppose a Linux system wants to communicate with:

```text
Destination IP: 192.168.1.20
```

The system knows the destination IP address but does not know the corresponding MAC address.

It uses ARP to discover that information.

#### How ARP Works

The ARP process generally follows these steps:

1. The sender checks its local routing table.
2. It determines whether the destination is on the local subnet.
3. If the destination is local, it checks its ARP neighbor cache.
4. If no valid mapping exists, it sends an ARP request.
5. The request is sent as an Ethernet broadcast.
6. The device with the requested IPv4 address sends an ARP reply.
7. The sender stores the IP-to-MAC mapping in its neighbor table.
8. The sender transmits the Ethernet frame using the discovered destination MAC address.

Example network:

```text
+-------------------+       +-------------------+
| Device A          |       | Device B          |
|                   |       |                   |
| IP: 192.168.1.10  |       | IP: 192.168.1.20  |
| MAC: AA:AA:AA     |       | MAC: BB:BB:BB     |
+-------------------+       +-------------------+
          |                            |
          +-------------+--------------+
                        |
                 Ethernet Network
```

Device A sends an ARP request:

```text
Who has 192.168.1.20?
Tell 192.168.1.10
```

Device B responds:

```text
192.168.1.20 is at BB:BB:BB
```

Device A can now send Ethernet frames directly to Device B.

#### Understanding ARP Request and Reply

An ARP request is generally sent using the Ethernet broadcast destination:

```text
FF:FF:FF:FF:FF:FF
```

The request asks which device owns a particular IPv4 address.

The device with the matching address normally responds with an ARP reply containing its MAC address.

An ARP reply is typically sent as a unicast Ethernet frame to the requester.

ARP operates within the local broadcast domain and is not normally forwarded by routers.

#### Understanding ARP Packet Structure

An Ethernet/IPv4 ARP packet contains several fields.

| Field | Description |
|---|---|
| Hardware Type | Identifies the link-layer technology |
| Protocol Type | Identifies the network-layer protocol |
| Hardware Address Length | Length of the hardware address |
| Protocol Address Length | Length of the protocol address |
| Operation | Request or reply |
| Sender Hardware Address | Sender's MAC address |
| Sender Protocol Address | Sender's IPv4 address |
| Target Hardware Address | Target's MAC address |
| Target Protocol Address | Target's IPv4 address |

For Ethernet and IPv4:

```text
Hardware Type: 1
Protocol Type: 0x0800
Hardware Length: 6
Protocol Length: 4
```

Common ARP operation values are:

```text
1 = ARP Request
2 = ARP Reply
```

#### Understanding the ARP Cache

Linux maintains neighbor information to avoid sending an ARP request every time it communicates with the same local device.

This information is stored in the kernel neighbor table.

Display the neighbor table:

```bash
ip neigh show
```

Example output:

```text
192.168.1.1 dev eth0 lladdr 00:11:22:33:44:55 REACHABLE
192.168.1.20 dev eth0 lladdr 00:AA:BB:CC:DD:EE STALE
```

Important neighbor states include:

| State | Description |
|---|---|
| REACHABLE | Neighbor is considered reachable |
| STALE | Entry exists but reachability has not recently been confirmed |
| DELAY | Reachability confirmation is delayed |
| PROBE | Neighbor reachability is being actively checked |
| INCOMPLETE | Address resolution is in progress |
| FAILED | Resolution or reachability failed |
| PERMANENT | Entry is configured as permanent |

The kernel updates these states as network communication occurs.

#### Inspecting ARP Information in Linux

The modern way to inspect ARP and neighbor information is through the `ip neigh` command.

Display all neighbor entries:

```bash
ip neigh show
```

Display entries for a specific interface:

```bash
ip neigh show dev eth0
```

Display IPv4 neighbor entries:

```bash
ip -4 neigh show
```

Display IPv6 neighbor entries:

```bash
ip -6 neigh show
```

Display detailed neighbor information:

```bash
ip -s neigh show
```

The legacy `arp` utility may also be available.

Display the ARP table:

```bash
arp -n
```

However, `arp` is considered an older tool. Modern Linux administration should generally use `ip neigh`.

#### Generating ARP Traffic

The easiest way to generate ARP traffic is to communicate with a device on the local subnet.

For example:

```bash
ping -c 1 192.168.1.1
```

Inspect the neighbor table afterward:

```bash
ip neigh show
```

If the gateway address is not already cached, Linux may perform ARP resolution before transmitting the IP packet.

The exact behavior depends on the existing neighbor cache and network configuration.

#### Adding a Static ARP Neighbor Entry

Linux allows administrators to configure static neighbor entries.

Example:

```bash
sudo ip neigh add 192.168.1.20 \
  lladdr 00:AA:BB:CC:DD:EE \
  dev eth0 nud permanent
```

Inspect the entry:

```bash
ip neigh show dev eth0
```

Delete the entry:

```bash
sudo ip neigh del 192.168.1.20 dev eth0
```

Static neighbor entries can be useful in specialized environments, but incorrect mappings can prevent network communication.

#### Understanding ARP Security Risks

ARP does not provide built-in authentication.

This creates opportunities for attacks such as ARP spoofing and ARP poisoning.

**ARP Spoofing**

An attacker sends forged ARP messages to associate their MAC address with another device's IP address.

For example, an attacker may attempt to associate their MAC address with the default gateway's IP address.

**ARP Poisoning**

ARP poisoning involves corrupting the ARP caches of network devices using false address mappings.

Possible consequences include:

- Man-in-the-middle attacks.
- Traffic interception.
- Traffic modification.
- Network disruption.
- Denial of service.

#### Detecting Suspicious ARP Activity

Administrators can inspect neighbor entries:

```bash
ip neigh show
```

Monitor ARP traffic:

```bash
sudo tcpdump -i eth0 arp
```

Display detailed ARP packets:

```bash
sudo tcpdump -n -e -vvv -i eth0 arp
```

Repeated changes in gateway MAC address mappings may indicate a configuration issue or suspicious activity.

However, MAC address changes can also occur legitimately because of failover, virtualization, interface replacement, or network reconfiguration.

#### Preventing ARP-Based Attacks

Possible defensive measures include:

- Dynamic ARP Inspection (DAI) on supported managed switches.
- DHCP snooping.
- Static neighbor entries in carefully controlled environments.
- Network segmentation.
- Monitoring ARP traffic.
- Using encrypted protocols such as SSH and HTTPS.
- Applying appropriate switch security policies.

Encrypted application protocols help protect data confidentiality and integrity even when an attacker can observe local network traffic.

#### Understanding Reverse Address Resolution Protocol (RARP)

Reverse Address Resolution Protocol (RARP) was designed to allow a device to discover its IPv4 address using its MAC address.

It was historically useful for diskless workstations that did not have local storage containing network configuration.

A device knew its hardware address but did not know its IP address.

It sent a RARP request to a RARP server, which provided the corresponding IP address.

#### How RARP Works

The historical RARP process can be summarized as follows:

1. A device starts without a configured IPv4 address.
2. It knows its own MAC address.
3. It broadcasts a RARP request on the local network.
4. A RARP server receives the request.
5. The server checks its MAC-to-IP mapping database.
6. The server sends a RARP reply containing the assigned IPv4 address.
7. The device configures the returned address.

Example:

```text
Client MAC:
00:11:22:33:44:55

RARP Server Mapping:
00:11:22:33:44:55 -> 192.168.1.50
```

The server returns:

```text
Assigned IPv4 Address:
192.168.1.50
```

#### Understanding ARP vs. RARP

ARP and RARP perform opposite address-mapping functions.

| Feature | ARP | RARP |
|---|---|---|
| Full Name | Address Resolution Protocol | Reverse Address Resolution Protocol |
| Mapping | IPv4 to MAC | MAC to IPv4 |
| Purpose | Discover a local-link MAC address | Discover an IPv4 address |
| Historical Usage | IPv4 Ethernet communication | Diskless workstation configuration |
| Current Status | Still used in IPv4 networks | Obsolete |
| Modern Alternative | IPv6 uses NDP | DHCP and BOOTP |

#### Why RARP Became Obsolete

RARP had several limitations:

- It only provided an IPv4 address.
- It required a RARP server on the local network.
- It did not provide subnet masks.
- It did not provide default gateway information.
- It did not provide DNS configuration.
- It was not designed for more advanced network configuration.

BOOTP and later DHCP provided more flexible mechanisms for automatic network configuration.

Today, RARP is considered obsolete and is not commonly used in modern Linux networking environments.

#### Understanding DHCP as a Modern Alternative

Dynamic Host Configuration Protocol (DHCP) is commonly used to automatically provide network configuration to devices.

A DHCP server can provide:

- IPv4 address.
- Subnet mask.
- Default gateway.
- DNS server addresses.
- Lease duration.
- Additional network configuration options.

The common DHCPv4 process is known as DORA:

| Step | Message | Description |
|---|---|---|
| 1 | Discover | Client searches for DHCP servers |
| 2 | Offer | Server offers an IP configuration |
| 3 | Request | Client requests the offered configuration |
| 4 | Acknowledge | Server confirms the lease |

Unlike RARP, DHCP provides much more than a simple IP address mapping.

#### Capturing ARP Traffic with tcpdump

`tcpdump` is a command-line packet analyzer that can capture and inspect network traffic.

Install it on Debian or Ubuntu:

```bash
sudo apt install tcpdump
```

On Fedora:

```bash
sudo dnf install tcpdump
```

Capture ARP traffic:

```bash
sudo tcpdump -i eth0 arp
```

Display Ethernet headers:

```bash
sudo tcpdump -e -i eth0 arp
```

Display detailed packet information:

```bash
sudo tcpdump -nn -vvv -i eth0 arp
```

Save captured packets to a file:

```bash
sudo tcpdump -i eth0 arp -w arp-traffic.pcap
```

Read a previously captured file:

```bash
tcpdump -r arp-traffic.pcap
```

Packet capture generally requires elevated privileges or appropriate capture capabilities.

#### Summary of ARP and RARP

| Concept | Description |
|---|---|
| ARP | Resolves IPv4 addresses to MAC addresses on a local link |
| ARP Request | Broadcast request for a MAC address |
| ARP Reply | Response containing the requested MAC address |
| ARP Cache | Stores neighbor address mappings |
| Neighbor Table | Linux kernel table for neighbor information |
| ARP Spoofing | Forged ARP messages used to manipulate mappings |
| RARP | Historical protocol for discovering IPv4 addresses from MAC addresses |
| DHCP | Modern protocol for automatic network configuration |
| tcpdump | Command-line packet capture and analysis tool |

#### Best Practices

- Understand the difference between IP and MAC addressing.
- Use `ip neigh` to inspect neighbor information.
- Monitor ARP traffic when investigating local network problems.
- Avoid unnecessary static ARP entries.
- Understand the risks of ARP spoofing and poisoning.
- Use network segmentation and switch security features where available.
- Use DHCP instead of RARP for modern automatic IPv4 configuration.
- Remember that ARP is used for IPv4, while IPv6 uses Neighbor Discovery.
- Use `tcpdump` to investigate Ethernet and ARP communication.

#### Additional Resources

- [IEEE 802.3 — Ethernet Standard](https://standards.ieee.org/standard/802_3-2022.html)
- [RFC 826 — An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 903 — A Reverse Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc903)
- [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [Linux ip Manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux ip-link Manual](https://man7.org/linux/man-pages/man8/ip-link.8.html)
- [Linux bridge Manual](https://man7.org/linux/man-pages/man8/bridge.8.html)
- [Linux ethtool Manual](https://man7.org/linux/man-pages/man8/ethtool.8.html)
- [Linux tcpdump Manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html)
- [Linux Kernel Networking Documentation](https://docs.kernel.org/networking/)

---


## Network Configuration

Network configuration is an essential part of Linux system administration. It defines how a Linux system connects to local and remote networks, communicates with other devices, and accesses external resources.

A properly configured network requires several components, including network interfaces, IP addresses, subnet masks, routing tables, default gateways, and DNS settings.

Linux provides multiple tools for managing network configuration. The `ip` command is commonly used for low-level network configuration, while NetworkManager provides a higher-level system for managing network connections.

Understanding these components allows administrators to configure network interfaces, establish connectivity, manage routes, and troubleshoot network-related problems.

### Understanding Network Configuration

Network configuration refers to the process of assigning network settings to a system so that it can communicate with other devices.

A typical Linux network configuration includes:

- Network interfaces.
- IP addresses.
- Subnet masks or CIDR prefixes.
- Default gateways.
- Routing tables.
- DNS servers.
- Network connection profiles.

Each component has a specific role in network communication.

#### Understanding the Main Network Configuration Components

**1. Network Interface**

A network interface provides the connection between a Linux system and a network.

Examples include:

```text
eth0
ens33
enp0s3
wlan0
lo
```

Inspect available interfaces:

```bash
ip link show
```

**2. IP Address**

An IP address identifies a device within an IP network.

For example:

```text
192.168.1.100
```

Display configured IPv4 addresses:

```bash
ip -4 addr show
```

Display IPv6 addresses:

```bash
ip -6 addr show
```

**3. Subnet Mask and CIDR Prefix**

A subnet mask determines which portion of an IPv4 address identifies the network and which portion identifies the host.

For example:

```text
IP Address:  192.168.1.100
Subnet Mask: 255.255.255.0
CIDR:        /24
```

The `/24` prefix indicates that the first 24 bits represent the network portion.

**4. Default Gateway**

A default gateway is the router used to forward traffic when no more specific routing entry matches the destination.

Example:

```text
Default Gateway: 192.168.1.1
```

**5. DNS Servers**

DNS servers translate domain names into IP addresses.

For example:

```text
Domain: example.com
IP:     93.184.216.34
```

DNS configuration is usually managed separately from IP addressing and routing.

#### Understanding Static and Dynamic Network Configuration

Linux systems can obtain network configuration in different ways.

**Static Configuration**

Static configuration means that network settings are manually assigned and remain unchanged until an administrator modifies them or another configuration mechanism overrides them.

Example:

```text
Interface:     eth0
IP Address:    192.168.1.100
Subnet:        255.255.255.0
Gateway:       192.168.1.1
DNS Server:    1.1.1.1
```

Static configuration is commonly used for:

- Servers.
- Network appliances.
- Infrastructure devices.
- Systems that require predictable IP addresses.

**Dynamic Configuration**

Dynamic configuration allows a system to obtain network settings automatically, commonly through DHCP.

A DHCP server can provide:

- IP addresses.
- Subnet masks.
- Default gateways.
- DNS servers.
- Lease duration.
- Additional network options.

Dynamic configuration is commonly used for:

- Desktop computers.
- Laptops.
- Wireless clients.
- General-purpose workstations.

#### Understanding DHCP and Static IP Assignment

DHCP automatically assigns network configuration to clients.

When a Linux system requests a DHCP lease, it commonly follows the DORA process:

| Step | Message | Description |
|---|---|---|
| 1 | Discover | Client searches for DHCP servers |
| 2 | Offer | Server offers network configuration |
| 3 | Request | Client requests the offered configuration |
| 4 | Acknowledge | Server confirms the lease |

A DHCP-assigned address may change when a lease expires or when the client reconnects.

A DHCP reservation can provide a predictable address while still allowing the server to manage the assignment.

#### Understanding Runtime and Persistent Configuration

Linux network settings can be applied temporarily or stored persistently.

**Runtime Configuration**

Runtime configuration changes the current network state.

For example:

```bash
sudo ip addr add 192.168.1.100/24 dev eth0
```

This assigns an IP address to the interface immediately.

However, the configuration is not automatically preserved after reboot.

**Persistent Configuration**

Persistent configuration is stored using a network management system or configuration files.

Common methods include:

- NetworkManager connection profiles.
- systemd-networkd configuration files.
- Netplan configuration files.
- Distribution-specific network configuration systems.

The correct method depends on the Linux distribution and which service manages the interface.

#### Understanding Network Configuration Tools

Linux provides several tools for inspecting and configuring network settings.

| Tool | Purpose |
|---|---|
| `ip` | Manage interfaces, IP addresses, and routes |
| `nmcli` | Manage NetworkManager connections |
| `nmtui` | Text-based NetworkManager interface |
| `networkctl` | Inspect systemd-networkd |
| `netplan` | Configure network settings on supported distributions |
| `resolvectl` | Inspect and manage systemd-resolved DNS settings |
| `ethtool` | Inspect and configure Ethernet device properties |
| `ss` | Inspect sockets and network connections |

Not every distribution uses all these tools.

For example, a system managed by NetworkManager may not use systemd-networkd to configure its interfaces.

#### Inspecting Current Network Configuration

Display all network interfaces and their addresses:

```bash
ip addr show
```

Display a compact overview:

```bash
ip -br addr
```

Display IPv4 addresses:

```bash
ip -4 addr show
```

Display IPv6 addresses:

```bash
ip -6 addr show
```

Display the routing table:

```bash
ip route show
```

Display the IPv6 routing table:

```bash
ip -6 route show
```

Inspect DNS information when systemd-resolved is available:

```bash
resolvectl status
```

Display NetworkManager device status:

```bash
nmcli device status
```

These commands provide a useful overview of the current network configuration.

#### Understanding Network Configuration Problems

Incorrect network settings can prevent a Linux system from communicating properly.

Common problems include:

- Incorrect IP addresses.
- Invalid subnet masks.
- Duplicate IP addresses.
- Missing default gateways.
- Incorrect routing entries.
- DNS resolution failures.
- Disabled network interfaces.
- Incorrect VLAN configuration.
- MTU mismatches.
- DHCP lease failures.

A structured troubleshooting process should examine each network layer separately.

For example:

1. Verify that the network interface is enabled.
2. Check whether the interface has a valid IP address.
3. Verify the subnet and routing configuration.
4. Test communication with the default gateway.
5. Test connectivity to an external IP address.
6. Test DNS resolution.
7. Inspect firewall rules if necessary.

Example:

```bash
ip -br addr
ip route
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
getent hosts example.com
```

A successful connection to an IP address but failed domain-name resolution may indicate a DNS problem rather than an IP connectivity problem.

---

### Configuring IP Addresses

An IP address is a logical identifier assigned to a network interface.

Linux supports both IPv4 and IPv6 addressing.

Administrators can configure addresses manually, obtain them through DHCP, or use automatic IPv6 configuration mechanisms.

The `ip` command provides direct control over IP addresses and interface configuration.

#### Understanding IPv4 Address Configuration

An IPv4 address consists of 32 bits and is commonly represented using four decimal octets.

Example:

```text
192.168.1.100
```

An IPv4 address is usually configured together with a CIDR prefix.

For example:

```text
192.168.1.100/24
```

This represents an address in the `192.168.1.0/24` network.

The prefix determines the size of the network portion.

Common examples:

| CIDR | Subnet Mask | Total Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /30 | 255.255.255.252 | 4 |

For conventional IPv4 subnets, the network and broadcast addresses are not assigned to ordinary hosts.

However, special cases such as `/31` point-to-point networks and `/32` host routes have different behavior.

#### Assigning an IPv4 Address

Use `ip addr add` to assign an IPv4 address to an interface.

Example:

```bash
sudo ip addr add 192.168.1.100/24 dev eth0
```

This command:

- Assigns `192.168.1.100` to `eth0`.
- Configures a `/24` network prefix.
- Applies the configuration immediately.

Verify the address:

```bash
ip -4 addr show dev eth0
```

Display all addresses:

```bash
ip addr show
```

An interface can have multiple IPv4 addresses.

For example:

```bash
sudo ip addr add 192.168.1.101/24 dev eth0
```

Inspect the interface:

```bash
ip addr show dev eth0
```

#### Removing an IPv4 Address

Remove an assigned address using `ip addr del`.

Example:

```bash
sudo ip addr del 192.168.1.100/24 dev eth0
```

Verify the result:

```bash
ip -4 addr show dev eth0
```

Removing an address may interrupt existing network connections that depend on it.

#### Replacing an IPv4 Address

The `ip addr replace` command can add an address or replace an existing matching address.

Example:

```bash
sudo ip addr replace 192.168.1.150/24 dev eth0
```

This is useful when updating an address without first checking whether the exact address already exists.

Inspect the result:

```bash
ip -4 addr show dev eth0
```

#### Configuring IPv6 Addresses

IPv6 addresses are 128 bits long and are represented using hexadecimal notation.

Example:

```text
2001:db8:1::100/64
```

Assign an IPv6 address:

```bash
sudo ip -6 addr add 2001:db8:1::100/64 dev eth0
```

Verify the configuration:

```bash
ip -6 addr show dev eth0
```

Remove the address:

```bash
sudo ip -6 addr del 2001:db8:1::100/64 dev eth0
```

The `2001:db8::/32` prefix is reserved for documentation and examples. It should not be used as a real public IPv6 allocation.

#### Understanding IPv6 Link-Local Addresses

IPv6 interfaces normally use link-local addresses for communication within the local network segment.

Link-local addresses belong to:

```text
fe80::/10
```

They are commonly generated automatically when IPv6 is enabled.

Inspect link-local addresses:

```bash
ip -6 addr show
```

Example:

```text
inet6 fe80::a00:27ff:fe4e:66a1/64 scope link
```

Link-local addresses are not routed across ordinary network boundaries.

They are important for IPv6 Neighbor Discovery and communication with local routers.

#### Understanding DHCP-Based IPv4 Configuration

DHCP allows a client to obtain an IPv4 address and other network settings automatically.

On systems managed by NetworkManager, DHCP can be enabled through `nmcli`.

First, identify the connection:

```bash
nmcli connection show
```

Configure a connection to use DHCP:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method auto
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the assigned address:

```bash
ip -4 addr show
```

Inspect connection properties:

```bash
nmcli connection show "Wired connection 1"
```

The actual connection name depends on the system.

#### Configuring a Static IPv4 Address with NetworkManager

NetworkManager can store static network settings in a persistent connection profile.

Example:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.100/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Activate the updated configuration:

```bash
sudo nmcli connection up "Wired connection 1"
```

Verify the IP address:

```bash
ip -4 addr show
```

Verify DNS settings:

```bash
nmcli device show
```

This configuration assumes that the selected connection is managed by NetworkManager and that the example addresses match the actual network.

#### Configuring Multiple IP Addresses

A Linux interface can have multiple IPv4 or IPv6 addresses.

For example:

```bash
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip addr add 192.168.1.101/24 dev eth0
```

Inspect all assigned addresses:

```bash
ip addr show dev eth0
```

Multiple addresses can be useful for:

- Hosting multiple services.
- Supporting multiple network identities.
- Server migrations.
- Testing network applications.
- Running services on different IP addresses.

Persistent multiple-address configuration depends on the network management system.

#### Understanding Automatic IPv6 Configuration

IPv6 supports several address configuration mechanisms.

**1. SLAAC**

Stateless Address Autoconfiguration allows a device to generate its own IPv6 address using network information advertised by a router.

**2. DHCPv6**

DHCPv6 provides IPv6 configuration through a DHCP server.

**3. Static IPv6 Configuration**

An administrator manually assigns IPv6 addresses and related settings.

A Linux system may use SLAAC, DHCPv6, or a combination depending on router advertisements and system configuration.

Inspect IPv6 configuration:

```bash
ip -6 addr show
```

Inspect IPv6 routes:

```bash
ip -6 route show
```

#### Understanding Address Lifetimes

Linux IPv6 addresses may have preferred and valid lifetimes.

- Preferred lifetime: The period during which an address can normally be used as a preferred source address.
- Valid lifetime: The period during which an address remains valid.

Inspect address lifetime information:

```bash
ip -6 addr show
```

Example output may include:

```text
valid_lft 3600sec preferred_lft 1800sec
```

When the preferred lifetime expires, an address may become deprecated. When the valid lifetime expires, it is no longer valid.

#### Understanding Runtime vs. Persistent IP Configuration

Commands such as:

```bash
sudo ip addr add 192.168.1.100/24 dev eth0
```

modify the current kernel network configuration.

These changes generally do not survive a reboot.

For persistent configuration, use the system's active network management service.

Examples include:

- NetworkManager connection profiles.
- Netplan YAML files.
- systemd-networkd `.network` files.

Avoid configuring the same interface independently through multiple network managers because they may overwrite or conflict with one another.

#### Best Practices for IP Address Configuration

- Verify the correct interface before assigning an address.
- Use the correct subnet prefix.
- Avoid duplicate IP addresses.
- Understand the difference between static and dynamic configuration.
- Use persistent configuration for production systems.
- Check IPv4 and IPv6 settings separately.
- Verify the default gateway and DNS configuration.
- Avoid changing remote management addresses without a recovery plan.

---

### Configuring Network Routes

Routing determines how network packets travel from a source system to their destinations.

A Linux system uses a routing table to decide where packets should be sent.

When an application sends data to a remote destination, the kernel checks the routing table and selects the appropriate route.

The selected route determines:

- The outgoing interface.
- The next-hop gateway, if required.
- The source address, when specified or selected by the kernel.
- The route's metric and other routing attributes.

Linux provides the `ip route` command for inspecting and managing IPv4 routes and `ip -6 route` for IPv6 routing.

#### Understanding IP Routing

Routing is the process of forwarding IP packets between networks.

Consider the following network:

```text
+-------------------+
| Linux Host        |
|                   |
| 192.168.1.100/24  |
+-------------------+
          |
          |
+-------------------+
| Router            |
|                   |
| 192.168.1.1        |
+-------------------+
          |
          |
     External Network
```

The Linux host can communicate directly with devices in its local subnet.

For destinations outside the local subnet, it normally sends packets to its default gateway.

The router then determines the next destination for those packets.

#### Understanding the Routing Table

A routing table contains entries describing where packets should be forwarded.

Display the IPv4 routing table:

```bash
ip route show
```

Example output:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```

The first entry is the default route.

The second entry represents the directly connected network.

The system can reach addresses in `192.168.1.0/24` through `eth0` without using an external gateway.

#### Understanding Routing Table Fields

Important routing fields include:

| Field | Description |
|---|---|
| Destination | Network or host to reach |
| Gateway | Next-hop router |
| Dev | Outgoing interface |
| Src | Preferred source address |
| Metric | Route preference value |
| Proto | Origin of the route |
| Scope | Route scope |
| Table | Routing table identifier |

Example:

```text
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```

This indicates that the destination network is directly connected through `eth0`.

#### Understanding Route Selection

Linux uses routing rules and route lookup logic to select an appropriate route.

For ordinary routes in the same routing table, the most specific matching prefix is generally preferred.

This is known as Longest Prefix Match.

For example:

```text
10.0.0.0/8       via 192.168.1.1
10.10.0.0/16     via 192.168.1.2
10.10.10.0/24    via 192.168.1.3
```

A packet destined for:

```text
10.10.10.50
```

matches all three routes.

The `/24` route is selected because it is the most specific match.

If routes have the same prefix length, other factors such as route priority and metrics may influence selection.

Policy routing can also use routing rules to select different routing tables.

#### Inspecting the IPv4 Routing Table

Display all IPv4 routes:

```bash
ip -4 route show
```

Display only the default route:

```bash
ip route show default
```

Display routes for a specific interface:

```bash
ip route show dev eth0
```

Display routes from a particular table:

```bash
ip route show table main
```

Inspect the route used for a destination:

```bash
ip route get 8.8.8.8
```

The `ip route get` command performs a route lookup and displays the selected path.

Example output may include:

```text
8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.100
```

This indicates that the packet will use `eth0`, with `192.168.1.1` as the next hop and `192.168.1.100` as the selected source address.

#### Adding a Static Route

A static route is manually configured by an administrator.

Example:

```bash
sudo ip route add 10.10.0.0/16 via 192.168.1.1
```

This tells the system to send traffic for `10.10.0.0/16` through `192.168.1.1`.

Specify an outgoing interface:

```bash
sudo ip route add 10.10.0.0/16 \
  via 192.168.1.1 dev eth0
```

Inspect the route:

```bash
ip route show
```

The gateway must be reachable through the selected interface unless special routing configuration is used.

#### Adding a Directly Connected Route

A route can also be added without specifying a gateway.

Example:

```bash
sudo ip route add 192.168.2.0/24 dev eth1
```

This tells the kernel that the destination network is directly reachable through `eth1`.

This type of route is appropriate only when the network is actually reachable through that interface.

#### Replacing an Existing Route

The `ip route replace` command adds a route or replaces an existing matching route.

Example:

```bash
sudo ip route replace 10.10.0.0/16 \
  via 192.168.1.254 dev eth0
```

Inspect the updated route:

```bash
ip route show 10.10.0.0/16
```

This is useful when changing the next-hop gateway of an existing route.

#### Deleting a Route

Remove a specific route:

```bash
sudo ip route del 10.10.0.0/16
```

Remove a route through a specific gateway:

```bash
sudo ip route del 10.10.0.0/16 \
  via 192.168.1.1
```

Verify the result:

```bash
ip route show
```

Be careful when deleting routes because removing an important route may interrupt network connectivity.

#### Understanding Route Metrics

A route metric represents a route preference value.

When multiple otherwise comparable routes are available in the same routing table, a lower metric is generally preferred.

Example:

```text
default via 192.168.1.1 dev eth0 metric 100
default via 192.168.2.1 dev eth1 metric 200
```

The route with metric `100` is preferred when both routes are otherwise equally suitable.

Add a route with a metric:

```bash
sudo ip route add default \
  via 192.168.1.1 dev eth0 metric 100
```

Inspect route metrics:

```bash
ip route show
```

Metrics can be used to influence route selection, but they do not replace more specific prefix matching or policy routing rules.

#### Understanding IPv6 Routing

IPv6 uses a separate routing table.

Display IPv6 routes:

```bash
ip -6 route show
```

Display the IPv6 default route:

```bash
ip -6 route show default
```

Add an IPv6 route:

```bash
sudo ip -6 route add 2001:db8:2::/64 \
  via 2001:db8:1::1 dev eth0
```

Delete an IPv6 route:

```bash
sudo ip -6 route del 2001:db8:2::/64
```

Inspect the selected IPv6 route:

```bash
ip -6 route get 2001:db8:2::10
```

IPv6 link-local gateways may require an explicit outgoing interface.

#### Understanding Policy Routing

Policy routing allows Linux to select routing tables based on rules rather than relying exclusively on the destination address.

Routing policies can consider attributes such as:

- Source IP address.
- Destination IP address.
- Incoming interface.
- Firewall mark.
- Routing table priority.

Display routing rules:

```bash
ip rule show
```

Display all routing tables:

```bash
ip route show table all
```

Linux provides multiple routing tables, including:

| Table | Description |
|---|---|
| local | Local and broadcast routes |
| main | Main routing table |
| default | Default routing table |

Custom routing tables can be assigned numeric IDs or names through `/etc/iproute2/rt_tables`.

For example, add a custom table:

```bash
echo "100 custom" | sudo tee -a /etc/iproute2/rt_tables
```

Add a route to that table:

```bash
sudo ip route add 10.20.0.0/16 \
  via 192.168.1.1 table custom
```

Create a rule directing traffic from a specific source address to that table:

```bash
sudo ip rule add from 192.168.1.100/32 \
  table custom priority 1000
```

Inspect the rules:

```bash
ip rule show
```

This is useful in multi-homed systems, VPN configurations, and advanced network environments.

The example is a basic illustration. Real policy-routing configurations may also require additional routes for connected networks and careful handling of return traffic.

#### Understanding Persistent Routes

Routes created using `ip route add` generally exist only in the current runtime configuration.

They are not automatically preserved after reboot.

Persistent routes should be configured through the active network management system.

For example, NetworkManager supports persistent routes through connection profiles.

A persistent IPv4 route can be added with:

```bash
sudo nmcli connection modify "Wired connection 1" \
  +ipv4.routes "10.10.0.0/16 192.168.1.1"
```

Activate the updated connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the connection:

```bash
nmcli connection show "Wired connection 1"
```

The exact syntax and behavior can vary with NetworkManager versions and connection types.

#### Troubleshooting Routing Problems

When a system cannot reach a destination, inspect its routing configuration.

**1. Inspect the Routing Table**

```bash
ip route show
```

**2. Check the Default Gateway**

```bash
ip route show default
```

**3. Inspect the Selected Route**

```bash
ip route get 8.8.8.8
```

**4. Test the Gateway**

```bash
ping -c 4 192.168.1.1
```

**5. Inspect Neighbor Resolution**

```bash
ip neigh show
```

**6. Trace the Network Path**

```bash
tracepath 8.8.8.8
```

Alternatively:

```bash
traceroute 8.8.8.8
```

These tools help identify whether a problem is related to local connectivity, routing, gateway availability, or a remote network.

A failed ping does not always prove that a route is missing because ICMP traffic may be filtered.

#### Best Practices for Route Management

- Inspect existing routes before making changes.
- Understand the difference between connected and static routes.
- Use the most appropriate prefix length.
- Avoid unnecessary default routes.
- Configure route metrics carefully.
- Understand policy routing before modifying routing rules.
- Make important routes persistent through the active network manager.
- Verify routes with `ip route get`.
- Avoid deleting routes used by active SSH sessions.

---

### Understanding Default Gateways

A default gateway is a router that forwards packets when the destination does not match a more specific route in the routing table.

It is commonly used to reach devices outside the local network.

Without a suitable default route, a Linux system may communicate with devices on directly connected networks but fail to reach remote networks.

#### Understanding How a Default Gateway Works

Consider the following network:

```text
+--------------------------+
| Linux Host               |
|                          |
| IP: 192.168.1.100/24     |
+--------------------------+
             |
             |
+--------------------------+
| Default Gateway          |
|                          |
| IP: 192.168.1.1          |
+--------------------------+
             |
             |
       External Network
```

The Linux host belongs to:

```text
192.168.1.0/24
```

Its default gateway is:

```text
192.168.1.1
```

When the host communicates with another device in the same subnet, it sends traffic directly to that device.

When it communicates with a remote address such as:

```text
8.8.8.8
```

the system sends the packet to its default gateway.

The router then forwards the packet toward its destination.

#### Understanding the Default Route

A default route is represented by the destination prefix:

```text
0.0.0.0/0
```

This prefix matches all IPv4 destinations.

For IPv6, the default route is:

```text
::/0
```

Inspect the IPv4 default route:

```bash
ip route show default
```

Example:

```text
default via 192.168.1.1 dev eth0
```

This means that traffic without a more specific matching route is sent through `192.168.1.1` using `eth0`.

Inspect the IPv6 default route:

```bash
ip -6 route show default
```

Example:

```text
default via fe80::1 dev eth0
```

IPv6 default gateways are frequently link-local addresses.

#### Adding a Default Gateway

Add an IPv4 default route:

```bash
sudo ip route add default via 192.168.1.1
```

Specify the outgoing interface:

```bash
sudo ip route add default \
  via 192.168.1.1 dev eth0
```

Inspect the result:

```bash
ip route show default
```

The gateway must be reachable through the specified interface.

#### Replacing the Default Gateway

Use `ip route replace` to update the default route.

Example:

```bash
sudo ip route replace default \
  via 192.168.1.254 dev eth0
```

Verify the configuration:

```bash
ip route show default
```

Replacing a default gateway may immediately change how the system reaches external networks.

#### Removing the Default Gateway

Remove the default route:

```bash
sudo ip route del default
```

Verify that it has been removed:

```bash
ip route show default
```

After removing the default route, the system may lose access to networks that are not directly connected.

Do not perform this operation on a remote system unless an alternative route or recovery method is available.

#### Understanding Multiple Default Gateways

A Linux system can have multiple default routes.

Example:

```text
default via 192.168.1.1 dev eth0 metric 100
default via 192.168.2.1 dev eth1 metric 200
```

The system generally prefers the route with the lower metric when both routes are otherwise comparable.

This can be useful when a system has multiple network connections.

However, multiple default routes do not automatically provide sophisticated load balancing or reliable failover.

Advanced multi-homed configurations may require policy routing, monitoring, or dedicated routing protocols.

#### Understanding the Relationship Between a Gateway and ARP

Before sending an IPv4 Ethernet frame to a gateway, a Linux system needs the gateway's MAC address.

It uses ARP to resolve the gateway's IPv4 address.

For example:

```text
Host IP:       192.168.1.100
Gateway IP:    192.168.1.1
Gateway MAC:   00:11:22:33:44:55
```

The host sends an ARP request to discover the gateway's MAC address.

After resolution, it can transmit Ethernet frames to the gateway.

Inspect the neighbor table:

```bash
ip neigh show
```

The destination IP address in the IP packet remains the remote destination. The Ethernet destination MAC address is the gateway's MAC address.

This distinction is fundamental to understanding how Layer 2 and Layer 3 networking work together.

#### Configuring a Persistent Default Gateway with NetworkManager

A persistent default gateway can be configured through a NetworkManager connection profile.

Example:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.gateway 192.168.1.1
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the default route:

```bash
ip route show default
```

For IPv6:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv6.gateway 2001:db8:1::1
```

The IPv6 gateway must be valid and reachable in the actual network.

#### Understanding Default Gateway Troubleshooting

A missing or incorrect default gateway can prevent access to remote networks.

Common symptoms include:

- Local devices are reachable, but external IP addresses are not.
- The system can communicate with its subnet but cannot access the Internet.
- Packets are sent through an incorrect interface.
- Return traffic follows an unexpected route.

A basic troubleshooting sequence:

**1. Inspect the Default Route**

```bash
ip route show default
```

**2. Inspect the Routing Decision**

```bash
ip route get 8.8.8.8
```

**3. Test the Gateway**

```bash
ping -c 4 192.168.1.1
```

**4. Inspect Neighbor Resolution**

```bash
ip neigh show
```

**5. Test an External IP Address**

```bash
ping -c 4 1.1.1.1
```

If the gateway is unreachable, investigate the local interface, subnet, VLAN, physical connection, and gateway configuration.

If the gateway is reachable but external addresses are not, investigate router forwarding, firewall rules, upstream connectivity, and return routing.

#### Best Practices for Default Gateway Management

- Use a gateway belonging to the appropriate directly connected network.
- Verify the outgoing interface.
- Understand the effect of route metrics.
- Avoid unnecessary default routes.
- Verify IPv4 and IPv6 default routes independently.
- Check ARP or IPv6 Neighbor Discovery when gateway resolution fails.
- Configure persistent gateway settings through the active network manager.
- Avoid modifying the default route during an active remote session without a recovery plan.

---

### Managing Network Configuration with NetworkManager

NetworkManager is a system service that manages network connections on many Linux distributions.

It provides a centralized way to configure and control Ethernet, Wi-Fi, VPN, bridge, bond, and other network connections.

NetworkManager supports both graphical and command-line administration.

Its main command-line tools are:

- `nmcli` — Command-line interface for NetworkManager.
- `nmtui` — Text-based user interface for NetworkManager.

NetworkManager stores connection profiles so that network settings can be reused and activated automatically.

#### Understanding NetworkManager Architecture

NetworkManager operates as a background service.

It manages network devices and connection profiles while communicating with other system components.

Its main responsibilities include:

- Detecting network devices.
- Managing wired and wireless connections.
- Configuring IP addresses.
- Managing DHCP clients.
- Configuring DNS settings.
- Managing routes.
- Activating and deactivating connections.
- Supporting VPN and virtual network connections.

The NetworkManager service is commonly named:

```text
NetworkManager.service
```

Check its status:

```bash
systemctl status NetworkManager
```

Start the service:

```bash
sudo systemctl start NetworkManager
```

Enable it at boot:

```bash
sudo systemctl enable NetworkManager
```

Restart it:

```bash
sudo systemctl restart NetworkManager
```

Restarting NetworkManager can interrupt active network connections.

#### Understanding NetworkManager Devices and Connections

NetworkManager distinguishes between devices and connections.

**Devices**

A device represents a network interface, such as:

```text
eth0
wlan0
ens33
```

**Connections**

A connection is a configuration profile containing settings used to activate a network connection.

A connection profile may contain:

- Interface name.
- Connection type.
- IP addresses.
- Gateway.
- DNS servers.
- Routes.
- Wi-Fi credentials.
- IPv4 and IPv6 methods.
- Autoconnect settings.

A single device can have multiple connection profiles, although only compatible connections can be active on that device at a time.

#### Inspecting NetworkManager Status

Display NetworkManager's overall status:

```bash
nmcli general status
```

Display all network devices:

```bash
nmcli device status
```

Example output:

```text
DEVICE  TYPE      STATE         CONNECTION
eth0    ethernet  connected     Wired connection 1
wlan0   wifi      disconnected  --
lo      loopback  unmanaged     --
```

The exact output depends on the system.

Display all saved connection profiles:

```bash
nmcli connection show
```

Display only active connections:

```bash
nmcli connection show --active
```

Display detailed device information:

```bash
nmcli device show
```

Inspect one device:

```bash
nmcli device show eth0
```

#### Managing Network Connections

NetworkManager provides commands for activating, deactivating, and deleting connection profiles.

Activate a connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Deactivate a connection:

```bash
sudo nmcli connection down "Wired connection 1"
```

Display available connections:

```bash
nmcli connection show
```

Delete a connection profile:

```bash
sudo nmcli connection delete "Wired connection 1"
```

Deleting a profile removes its saved configuration, not necessarily the physical network device.

#### Creating an Ethernet Connection

Create a new Ethernet connection:

```bash
sudo nmcli connection add \
  type ethernet \
  ifname eth0 \
  con-name rootbound-ethernet
```

Inspect the new connection:

```bash
nmcli connection show rootbound-ethernet
```

Activate it:

```bash
sudo nmcli connection up rootbound-ethernet
```

The interface must exist, and NetworkManager must be managing it.

#### Configuring DHCP with NetworkManager

Configure a connection to obtain its IPv4 settings automatically:

```bash
sudo nmcli connection modify rootbound-ethernet \
  ipv4.method auto
```

Activate the updated connection:

```bash
sudo nmcli connection up rootbound-ethernet
```

Inspect the assigned address:

```bash
ip -4 addr show dev eth0
```

Inspect the resulting connection settings:

```bash
nmcli connection show rootbound-ethernet
```

The DHCP server normally provides the address, gateway, and DNS information according to its configuration.

#### Configuring a Static IPv4 Connection

A static IPv4 configuration can be stored in a NetworkManager profile.

Example:

```bash
sudo nmcli connection modify rootbound-ethernet \
  ipv4.method manual \
  ipv4.addresses 192.168.1.100/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Activate the connection:

```bash
sudo nmcli connection up rootbound-ethernet
```

Verify the IP address:

```bash
ip -4 addr show dev eth0
```

Verify the routing table:

```bash
ip route show
```

Inspect DNS information:

```bash
nmcli device show eth0
```

This configuration is persistent and will normally be reused when the connection is activated.

#### Configuring IPv6 with NetworkManager

NetworkManager supports several IPv6 configuration methods.

Common methods include:

| Method | Description |
|---|---|
| auto | Automatic IPv6 configuration |
| manual | Manually assigned IPv6 settings |
| disabled | IPv6 disabled for the connection |
| ignore | NetworkManager does not configure IPv6 for the connection |

Configure automatic IPv6:

```bash
sudo nmcli connection modify rootbound-ethernet \
  ipv6.method auto
```

Configure a static IPv6 address:

```bash
sudo nmcli connection modify rootbound-ethernet \
  ipv6.method manual \
  ipv6.addresses 2001:db8:1::100/64 \
  ipv6.gateway 2001:db8:1::1 \
  ipv6.dns "2606:4700:4700::1111"
```

Activate the connection:

```bash
sudo nmcli connection up rootbound-ethernet
```

Inspect IPv6 settings:

```bash
ip -6 addr show dev eth0
ip -6 route show
```

The example uses documentation-only IPv6 addressing and must be replaced with valid addresses for a real network.

#### Managing DNS Settings

NetworkManager can store DNS servers in connection profiles.

Configure DNS servers:

```bash
sudo nmcli connection modify rootbound-ethernet \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Prevent automatic DNS information from DHCP from being used:

```bash
sudo nmcli connection modify rootbound-ethernet \
  ipv4.ignore-auto-dns yes
```

Reactivate the connection:

```bash
sudo nmcli connection up rootbound-ethernet
```

Inspect DNS information:

```bash
nmcli device show eth0
```

If systemd-resolved is used:

```bash
resolvectl status
```

The effective DNS configuration depends on how NetworkManager integrates with the system resolver.

#### Managing Static Routes with NetworkManager

NetworkManager can store static routes in connection profiles.

Add a persistent IPv4 route:

```bash
sudo nmcli connection modify rootbound-ethernet \
  +ipv4.routes "10.10.0.0/16 192.168.1.1"
```

Activate the connection:

```bash
sudo nmcli connection up rootbound-ethernet
```

Verify the route:

```bash
ip route show
```

Inspect the connection's route configuration:

```bash
nmcli connection show rootbound-ethernet
```

Remove a configured route by modifying the connection's route list.

For example:

```bash
sudo nmcli connection modify rootbound-ethernet \
  -ipv4.routes "10.10.0.0/16 192.168.1.1"
```

Reactivate the connection if necessary.

The route must be valid for the connection and reachable through its configured network.

#### Managing Wi-Fi Connections

NetworkManager can also manage wireless interfaces.

Display available Wi-Fi networks:

```bash
nmcli device wifi list
```

Connect to a wireless network:

```bash
sudo nmcli device wifi connect "NetworkName" \
  password "YourPassword"
```

Display active wireless connections:

```bash
nmcli connection show --active
```

Disconnect a wireless interface:

```bash
sudo nmcli device disconnect wlan0
```

Reconnect a saved connection:

```bash
sudo nmcli connection up "NetworkName"
```

Avoid placing real passwords directly into shell history or shared scripts. For sensitive environments, use a more secure credential-handling method.

#### Understanding Autoconnect

NetworkManager can automatically activate a connection when the device becomes available.

Inspect the autoconnect setting:

```bash
nmcli connection show rootbound-ethernet
```

Enable automatic connection:

```bash
sudo nmcli connection modify rootbound-ethernet \
  connection.autoconnect yes
```

Disable automatic connection:

```bash
sudo nmcli connection modify rootbound-ethernet \
  connection.autoconnect no
```

Autoconnect priority can also be configured:

```bash
sudo nmcli connection modify rootbound-ethernet \
  connection.autoconnect-priority 100
```

Higher priority values are preferred when NetworkManager chooses between eligible autoconnect profiles for a device.

#### Understanding NetworkManager Connection Profiles

NetworkManager stores connection profiles in configuration files.

A common system-wide location is:

```text
/etc/NetworkManager/system-connections/
```

List available profiles:

```bash
sudo ls -l /etc/NetworkManager/system-connections/
```

Profiles commonly use the `.nmconnection` extension.

Example:

```text
rootbound-ethernet.nmconnection
```

A simplified profile may look like:

```ini
[connection]
id=rootbound-ethernet
type=ethernet
interface-name=eth0
autoconnect=true

[ethernet]

[ipv4]
method=manual
address1=192.168.1.100/24,192.168.1.1
dns=1.1.1.1;8.8.8.8;

[ipv6]
method=auto
```

Actual key-file syntax and supported properties depend on NetworkManager versions.

Connection profiles may contain sensitive information, including wireless credentials. Their permissions should be restricted.

#### Understanding nmtui

`nmtui` is a text-based interface for managing NetworkManager connections.

Launch it:

```bash
sudo nmtui
```

It provides menu-based options for:

- Editing a connection.
- Activating a connection.
- Deactivating a connection.
- Setting network configuration.

`nmtui` is useful when a graphical desktop is unavailable but an interactive interface is preferred over command-line configuration.

#### Reloading NetworkManager Configuration

NetworkManager can reload saved connection profiles.

Reload connection profiles:

```bash
sudo nmcli connection reload
```

Reload NetworkManager configuration:

```bash
sudo nmcli general reload
```

The exact effect depends on the reload operation and the configuration being changed.

Activate a specific connection to apply its updated settings:

```bash
sudo nmcli connection up rootbound-ethernet
```

A reload does not necessarily activate every modified connection.

#### Troubleshooting NetworkManager

Check NetworkManager status:

```bash
systemctl status NetworkManager
```

Check device status:

```bash
nmcli device status
```

Display active connections:

```bash
nmcli connection show --active
```

Inspect a specific device:

```bash
nmcli device show eth0
```

Display NetworkManager logs:

```bash
journalctl -u NetworkManager
```

Follow logs in real time:

```bash
journalctl -u NetworkManager -f
```

Inspect recent messages:

```bash
journalctl -u NetworkManager -n 50
```

Common NetworkManager problems include:

- Device marked as unmanaged.
- Incorrect connection profile.
- DHCP server unavailable.
- Invalid static IP configuration.
- Authentication failures.
- DNS configuration conflicts.
- Duplicate connection profiles.
- Incorrect interface binding.

When troubleshooting, inspect the device state, active profile, IP configuration, routes, and logs before changing settings.

#### Understanding Unmanaged Devices

NetworkManager may identify an interface as unmanaged.

An unmanaged device is not controlled by NetworkManager.

Possible reasons include:

- Configuration policies.
- Explicit unmanaged-device settings.
- Another network management service controlling the interface.
- Distribution-specific configuration.

Inspect the device:

```bash
nmcli device status
```

Inspect NetworkManager configuration files:

```bash
sudo ls -l /etc/NetworkManager/
```

Do not force NetworkManager to manage an interface until you understand whether another service is responsible for it.

Running multiple network managers against the same interface can result in conflicting configuration.

#### Best Practices for NetworkManager

- Identify the active network management service before changing settings.
- Use connection profiles for persistent network configuration.
- Verify device and connection names before running commands.
- Prefer DHCP or static configuration according to the network's requirements.
- Configure DNS and routes through the same management system.
- Protect connection profiles containing credentials.
- Inspect logs when a connection fails.
- Avoid restarting NetworkManager on remote systems without a recovery plan.
- Verify connectivity after every significant configuration change.

#### Network Configuration Command Reference

| Command | Description |
|---|---|
| `ip addr show` | Display IP addresses |
| `ip link show` | Display network interfaces |
| `ip route show` | Display IPv4 routes |
| `ip -6 route show` | Display IPv6 routes |
| `ip route get IP` | Inspect the selected route |
| `ip addr add` | Assign an IP address |
| `ip addr del` | Remove an IP address |
| `ip route add` | Add a route |
| `ip route del` | Remove a route |
| `ip route replace` | Add or replace a route |
| `ip route show default` | Display the default route |
| `nmcli device status` | Display NetworkManager devices |
| `nmcli connection show` | Display saved connections |
| `nmcli connection up` | Activate a connection |
| `nmcli connection down` | Deactivate a connection |
| `nmcli device show` | Display device configuration |
| `nmtui` | Open the text-based NetworkManager interface |
| `journalctl -u NetworkManager` | Inspect NetworkManager logs |

#### Additional Resources

- [Linux IP Manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux IP Address Manual](https://man7.org/linux/man-pages/man8/ip-address.8.html)
- [Linux IP Route Manual](https://man7.org/linux/man-pages/man8/ip-route.8.html)
- [NetworkManager Documentation](https://networkmanager.dev/docs/)
- [NetworkManager nmcli Manual](https://networkmanager.dev/docs/api/latest/nmcli.html)
- [NetworkManager nmtui Manual](https://networkmanager.dev/docs/api/latest/nmtui.html)
- [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 4862 — IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862)
- [RFC 4291 — IPv6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291)

---


## DHCP

Dynamic Host Configuration Protocol (DHCP) is a network protocol that automatically provides IP configuration to devices connected to an IP network.

Instead of requiring administrators to manually configure every device, DHCP allows network clients to obtain IP addresses and other network settings from a DHCP server.

DHCP is widely used in home networks, enterprise environments, data centers, wireless networks, and virtualized infrastructure.

It simplifies network administration, reduces configuration errors, and makes it easier to manage large numbers of network devices.

In Linux, DHCP is commonly used to obtain IPv4 addresses, subnet masks, default gateways, DNS servers, and other network configuration parameters.

### Understanding DHCP

DHCP stands for Dynamic Host Configuration Protocol.

It is an application-layer protocol that allows network devices to obtain configuration information automatically from a DHCP server.

DHCP is based on the earlier Bootstrap Protocol (BOOTP) and extends its capabilities by introducing dynamic address allocation, lease management, and additional configuration options.

DHCP is commonly used in IPv4 networks and has a separate version for IPv6.

#### Why DHCP Is Important

Without DHCP, administrators would need to manually configure network settings on every device.

For example, a manually configured Linux system might require:

```text
IP Address:      192.168.1.100
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:      1.1.1.1
```

When many devices connect to a network, managing these settings manually becomes difficult.

DHCP solves this problem by automatically distributing network configuration.

Its main advantages include:

- Automatic IP address assignment.
- Centralized network configuration.
- Reduced manual configuration.
- Prevention of many common IP configuration mistakes.
- Efficient reuse of IP addresses.
- Centralized management of network parameters.
- Easier deployment of new devices.
- Flexible management of address allocation.

#### Understanding DHCP Components

A DHCP-based network contains several important components.

**1. DHCP Client**

A DHCP client is a device or operating system that requests network configuration from a DHCP server.

Examples include:

- Linux computers.
- Windows workstations.
- Wireless devices.
- Virtual machines.
- Network printers.
- Servers configured to obtain addresses dynamically.

A Linux system can use NetworkManager, a DHCP client daemon, or another networking service to obtain its configuration.

**2. DHCP Server**

A DHCP server manages address allocation and provides network configuration to clients.

It maintains information about available addresses, active leases, reservations, and configuration options.

Common DHCP server implementations include:

- ISC DHCP Server (`dhcpd`), a legacy implementation.
- Kea DHCP, a modern DHCP server implementation.
- dnsmasq, a lightweight DHCP and DNS forwarding service.
- Router-based DHCP services.

**3. DHCP Relay Agent**

A DHCP relay agent forwards DHCP messages between clients and servers located on different IP networks.

DHCPv4 clients initially use broadcast messages, which are not normally forwarded by routers.

A relay agent allows clients in one subnet to communicate with a DHCP server located in another subnet.

**4. DHCP Lease**

A DHCP lease is a temporary assignment of an IP address to a client.

The lease includes information such as:

- Assigned IP address.
- Lease duration.
- Lease start time.
- Lease expiration time.
- DHCP server information.

The client must renew its lease to continue using the assigned address beyond its expiration.

**5. DHCP Address Pool**

An address pool is a range of IP addresses that a DHCP server can assign to clients.

Example:

```text
Network:      192.168.1.0/24
Gateway:      192.168.1.1
DHCP Pool:    192.168.1.100 - 192.168.1.200
DNS Server:   1.1.1.1
```

In this example, the DHCP server can dynamically allocate addresses from the configured pool, subject to its reservations and other allocation policies.

#### Understanding DHCP Ports

DHCPv4 uses UDP for communication between clients and servers.

The standard ports are:

| Port | Protocol | Purpose |
|---|---|---|
| UDP 67 | DHCP Server | Receives client requests |
| UDP 68 | DHCP Client | Receives server responses |

The initial DHCP discovery process commonly uses broadcast communication because the client may not yet have an IP address or know the DHCP server's address.

DHCP relay agents use additional forwarding behavior to communicate with servers across different subnets.

DHCPv6 uses different UDP ports:

| Port | Protocol | Purpose |
|---|---|---|
| UDP 546 | DHCPv6 Client | Client communication |
| UDP 547 | DHCPv6 Server/Relay | Server and relay communication |

DHCPv4 and DHCPv6 are separate protocols with different message formats and configuration mechanisms.

#### Understanding DHCP Address Allocation Methods

DHCP supports three traditional address allocation methods.

**1. Dynamic Allocation**

Dynamic allocation assigns an IP address from a configured address pool for a limited lease period.

When the lease expires and is not renewed, the address may eventually become available for another client.

Example:

```text
Client A -> 192.168.1.100
Client B -> 192.168.1.101
Client C -> 192.168.1.102
```

Dynamic allocation is commonly used for workstations, laptops, and temporary network devices.

**2. Automatic Allocation**

Automatic allocation assigns an address from an available pool and attempts to provide the same address to a client consistently.

The address is generally retained for that client, depending on the server implementation and its allocation policy.

**3. Manual Allocation**

Manual allocation associates a particular client identifier or hardware address with a predefined IP address.

The DHCP server provides that address when the matching client requests configuration.

This approach is commonly implemented using DHCP reservations.

Example:

```text
Client MAC: 00:11:22:33:44:55
Reserved IP: 192.168.1.50
```

The client still obtains its configuration through DHCP, but its address is predetermined by the server.

#### Understanding DHCP Options

DHCP options provide additional configuration information to clients.

A DHCP server can distribute much more than an IP address.

Common DHCPv4 options include:

| Option | Name | Description |
|---|---|---|
| 1 | Subnet Mask | Defines the IPv4 subnet mask |
| 3 | Router | Specifies default gateway addresses |
| 6 | DNS Servers | Specifies DNS server addresses |
| 12 | Host Name | Provides a host name |
| 15 | Domain Name | Specifies the domain name |
| 28 | Broadcast Address | Specifies the subnet broadcast address |
| 42 | NTP Servers | Specifies time synchronization servers |
| 51 | IP Address Lease Time | Defines the lease duration |
| 53 | DHCP Message Type | Identifies the DHCP message type |
| 54 | Server Identifier | Identifies the DHCP server |
| 58 | Renewal Time (T1) | Specifies the lease renewal time |
| 59 | Rebinding Time (T2) | Specifies the lease rebinding time |
| 66 | TFTP Server Name | Specifies a TFTP server name |
| 67 | Bootfile Name | Specifies a boot file name |
| 119 | Domain Search | Provides a domain search list |

The exact options provided depend on the DHCP server configuration.

#### Understanding DHCP and Network Configuration

DHCP can automatically configure several network components.

For example, a client may receive:

```text
IP Address:      192.168.1.120
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Servers:     1.1.1.1, 8.8.8.8
Lease Time:      86400 seconds
```

After receiving this information, the client can configure its network interface and use the provided gateway and DNS servers.

DHCP does not automatically guarantee Internet connectivity. The router, DNS service, firewall, and upstream network must also be configured correctly.

#### Understanding DHCPv4 and DHCPv6

DHCPv4 and DHCPv6 are separate protocols.

| Feature | DHCPv4 | DHCPv6 |
|---|---|---|
| Address Type | IPv4 | IPv6 |
| Client Port | UDP 68 | UDP 546 |
| Server Port | UDP 67 | UDP 547 |
| Initial Discovery | Broadcast | Multicast |
| Address Assignment | IPv4 addresses | IPv6 addresses |
| Configuration | DHCPv4 Options | DHCPv6 Options |
| Router Information | Commonly supplied through DHCP | Default routers are normally learned through Router Advertisements |

DHCPv6 can provide IPv6 addresses and additional network configuration.

However, IPv6 default gateway discovery is normally handled by Router Advertisements rather than by DHCPv6.

DHCPv6 also supports Stateless DHCPv6, where clients obtain additional configuration such as DNS information without receiving their IPv6 addresses through DHCPv6.

#### Understanding DHCP and NetworkManager

NetworkManager can manage DHCP configuration for network interfaces.

For example, configure an Ethernet connection to obtain its IPv4 settings automatically:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method auto
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the assigned address:

```bash
ip -4 addr show
```

Inspect the connection:

```bash
nmcli connection show "Wired connection 1"
```

Display the network device configuration:

```bash
nmcli device show
```

NetworkManager manages the DHCP process through its configured networking backend and DHCP client implementation.

---

### Understanding the DHCP Process

The DHCP process describes how a client discovers a DHCP server, obtains an IP address, and maintains its network configuration.

The most commonly known DHCPv4 process is called DORA.

DORA represents four messages:

1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

These messages allow a client to obtain an IPv4 address and other network configuration information.

#### Understanding the DORA Process

**1. DHCP Discover**

When a client starts without an IPv4 address, it broadcasts a DHCP Discover message to locate available DHCP servers.

The client does not initially know which DHCP server is available.

A typical initial message uses:

```text
Source IP:      0.0.0.0
Destination IP: 255.255.255.255
Source Port:    UDP 68
Destination:    UDP 67
```

The client uses the broadcast destination because it may not yet know the DHCP server's IP address.

The DHCP Discover message contains information about the client and its configuration requirements.

**2. DHCP Offer**

A DHCP server receives the Discover message and may respond with a DHCP Offer.

The Offer contains proposed network configuration.

Example:

```text
Offered IP:     192.168.1.120
Subnet Mask:    255.255.255.0
Gateway:        192.168.1.1
DNS Server:     1.1.1.1
Lease Time:     86400 seconds
```

A network may contain multiple DHCP servers, so a client can receive multiple offers.

The client can evaluate the offers and select one.

**3. DHCP Request**

After selecting an offer, the client sends a DHCP Request message.

During the initial allocation process, this message commonly identifies the selected server and requested address.

The request is often broadcast so that other DHCP servers can see which offer was accepted and release their unselected offers.

**4. DHCP Acknowledge**

The selected DHCP server responds with a DHCP Acknowledge message, commonly called DHCPACK.

It confirms the address assignment and provides the final configuration.

After receiving a valid acknowledgment, the client configures its network interface and can begin using the assigned address.

#### Visualizing the DORA Process

```text
+------------------+                 +------------------+
| DHCP Client      |                 | DHCP Server      |
+------------------+                 +------------------+
         |                                     |
         |                                     |
         |-------- DHCP Discover ------------>|
         |                                     |
         |<----------- DHCP Offer ------------|
         |                                     |
         |-------- DHCP Request ------------->|
         |                                     |
         |<---------- DHCP ACK ---------------|
         |                                     |
         |                                     |
         |       Network Configured            |
         |                                     |
```

The client can now communicate using the assigned network configuration.

#### Understanding DHCP Message Types

DHCP defines several message types beyond the four messages used during initial allocation.

| Message | Type | Purpose |
|---|---:|---|
| DHCPDISCOVER | 1 | Discover available DHCP servers |
| DHCPOFFER | 2 | Offer an IP configuration |
| DHCPREQUEST | 3 | Request an offered or previously assigned address |
| DHCPDECLINE | 4 | Inform the server that an offered address appears to be in use |
| DHCPACK | 5 | Confirm the configuration |
| DHCPNAK | 6 | Reject a client's request |
| DHCPRELEASE | 7 | Release an assigned address |
| DHCPINFORM | 8 | Request configuration parameters without requesting an address |

These message types are used in different stages of DHCP operation.

#### Understanding DHCP Lease Duration

A DHCP lease defines how long a client can use an assigned IP address.

For example:

```text
Lease Duration: 86400 seconds
```

This represents 24 hours.

The lease duration is configured by the DHCP server and communicated to the client.

A lease prevents an address from being permanently reserved for a disconnected device.

When a client obtains an address, it records lease information and attempts to renew the lease before expiration.

#### Understanding Lease Renewal (T1)

DHCP clients normally attempt to renew their leases before they expire.

The first renewal point is called T1.

By default, T1 is commonly set to 50% of the lease duration.

For a lease of 24 hours:

```text
Lease Duration: 24 hours
T1:             12 hours
```

At T1, the client normally sends a DHCPREQUEST directly to the DHCP server that originally assigned the address.

This is known as the renewing state.

If the server responds with DHCPACK, the lease is renewed.

#### Understanding Lease Rebinding (T2)

If the original DHCP server does not respond during the renewal period, the client eventually enters the rebinding state.

The second timer is called T2.

By default, T2 is commonly set to 87.5% of the lease duration.

For a 24-hour lease:

```text
Lease Duration: 24 hours
T1:             12 hours
T2:             21 hours
```

During rebinding, the client can broadcast DHCPREQUEST messages so that another available DHCP server can respond.

If a server sends DHCPACK, the lease is renewed.

If the lease expires without successful renewal, the client must stop using the expired address.

The actual T1 and T2 values can be provided by DHCP server options 58 and 59.

#### Understanding DHCP Lease States

A simplified DHCP client lifecycle includes:

| State | Description |
|---|---|
| INIT | Client has no active DHCP configuration |
| SELECTING | Client waits for DHCP offers |
| REQUESTING | Client requests an offered address |
| BOUND | Client has an active lease |
| RENEWING | Client attempts to renew its current lease |
| REBINDING | Client attempts to renew through any available DHCP server |
| INIT-REBOOT | Client attempts to verify a previously assigned address |

These states describe the DHCPv4 client state machine.

The exact behavior can vary depending on the DHCP client implementation and the network environment.

#### Understanding DHCPNAK

A DHCPNAK message indicates that the server cannot accept a client's requested configuration.

Possible reasons include:

- The requested IP address is no longer valid.
- The address belongs to a different subnet.
- The client is requesting an address that the server cannot assign.
- The client's network configuration has changed.
- The server's lease information does not match the request.

After receiving a DHCPNAK, the client generally restarts the address acquisition process.

#### Understanding DHCPDECLINE

A DHCPDECLINE message is sent when a client detects that an offered IP address may already be in use.

For example, a client may perform an address conflict detection check before using the address.

If another device responds to that check, the client may decline the offered address.

The DHCP server can then mark the address as unavailable or otherwise handle the conflict according to its implementation.

#### Understanding DHCPRELEASE

A client can send DHCPRELEASE to inform the DHCP server that it is no longer using an assigned address.

For example, when a DHCP client shuts down cleanly or releases its lease manually, it may notify the server.

This allows the server to make the address available for reassignment according to its lease management policy.

A client does not always send a Release message when disconnecting unexpectedly.

#### Understanding DHCPINFORM

DHCPINFORM is used by a client that already has an IP address but wants additional configuration parameters from a DHCP server.

For example, a device may have a manually configured IPv4 address but still request DNS or other DHCP options.

The server can respond with DHCPACK containing the requested configuration information.

#### Understanding DHCP Relay Agents

DHCP clients initially communicate using broadcast messages.

Routers normally do not forward IPv4 broadcasts between different subnets.

A DHCP relay agent solves this problem by forwarding DHCP messages between client networks and remote DHCP servers.

Example:

```text
+-------------------+
| DHCP Client       |
| 192.168.10.100    |
+-------------------+
          |
          |
+-------------------+
| Router / Relay    |
| 192.168.10.1      |
+-------------------+
          |
          |
+-------------------+
| DHCP Server       |
| 192.168.1.10      |
+-------------------+
```

The relay agent receives the client's DHCP broadcast and forwards the request to the configured DHCP server.

It also uses the relay information, including the gateway address field (`giaddr`), to help the server identify the client's subnet and select the appropriate address pool.

DHCP relay functionality is particularly important in enterprise networks with multiple VLANs and subnets.

#### Understanding DHCP and Network Security

DHCP is not inherently an authentication protocol.

An unauthorized DHCP server may provide incorrect network configuration to clients.

For example, a rogue DHCP server could distribute:

- An incorrect default gateway.
- Malicious DNS server addresses.
- Invalid network settings.
- Conflicting IP addresses.

These configurations may redirect traffic, interrupt connectivity, or expose users to additional attacks.

Common DHCP security protections include:

- DHCP snooping on supported managed switches.
- Trusted and untrusted switch ports.
- Network segmentation.
- Monitoring DHCP server activity.
- Restricting access to authorized DHCP servers.
- Appropriate switch port security policies.

DHCP snooping allows supported switches to inspect DHCP messages and restrict unauthorized DHCP server responses on untrusted ports.

#### Capturing the DHCP Process with tcpdump

`tcpdump` can capture DHCP traffic for troubleshooting and analysis.

Capture DHCPv4 traffic:

```bash
sudo tcpdump -ni eth0 'udp port 67 or udp port 68'
```

Display packet details:

```bash
sudo tcpdump -nn -vvv -i eth0 \
  'udp port 67 or udp port 68'
```

Capture DHCPv6 traffic:

```bash
sudo tcpdump -ni eth0 'udp port 546 or udp port 547'
```

Save DHCPv4 packets to a file:

```bash
sudo tcpdump -ni eth0 \
  'udp port 67 or udp port 68' \
  -w dhcp-traffic.pcap
```

Read a previously captured file:

```bash
tcpdump -nn -r dhcp-traffic.pcap
```

A packet analyzer such as Wireshark can also be used to inspect DHCP messages and their options.

#### Best Practices for DHCP Process Management

- Use appropriate lease durations for the network environment.
- Ensure DHCP address pools match the correct subnets.
- Avoid overlapping address pools between DHCP servers.
- Use DHCP relay agents for remote subnets when necessary.
- Monitor DHCPACK and DHCPNAK messages during troubleshooting.
- Investigate unexpected DHCP servers.
- Protect DHCP infrastructure with switch-level security controls.
- Capture DHCP traffic when diagnosing address assignment failures.

---

### Managing DHCP Clients

A DHCP client is responsible for requesting, receiving, maintaining, and releasing network configuration from a DHCP server.

Linux supports several DHCP client implementations and network management mechanisms.

Depending on the distribution, DHCP may be managed through NetworkManager, systemd-networkd, `dhclient`, or another DHCP client.

Understanding the active DHCP management system is important because multiple services should not independently configure the same network interface.

#### Understanding DHCP Client Implementations

Common DHCP client implementations and management tools include:

**1. NetworkManager**

NetworkManager manages DHCP for interfaces under its control.

It is widely used on desktop Linux distributions and many server environments.

Inspect its devices:

```bash
nmcli device status
```

Inspect active connections:

```bash
nmcli connection show --active
```

**2. dhclient**

`dhclient` is a DHCP client implementation traditionally provided by the ISC DHCP client software.

It can request and manage IPv4 leases.

Check whether it is installed:

```bash
command -v dhclient
```

Display its version when available:

```bash
dhclient --version
```

The availability and maintenance status of `dhclient` depend on the distribution and installed packages.

**3. systemd-networkd**

`systemd-networkd` can manage DHCP configuration through `.network` files.

It supports DHCP-based network configuration without requiring NetworkManager.

Check its status:

```bash
systemctl status systemd-networkd
```

Inspect managed interfaces:

```bash
networkctl list
```

Inspect a specific interface:

```bash
networkctl status eth0
```

**4. Other DHCP Clients**

Some distributions and lightweight systems use alternative DHCP clients.

Examples include:

- BusyBox `udhcpc`.
- `dhcpcd`.

The correct commands depend on which implementation is installed and responsible for the interface.

#### Checking the Current DHCP Configuration

Before modifying DHCP settings, inspect the current network configuration.

Display network interfaces:

```bash
ip link show
```

Display IPv4 addresses:

```bash
ip -4 addr show
```

Display routing information:

```bash
ip route show
```

Inspect NetworkManager devices:

```bash
nmcli device status
```

Inspect active connections:

```bash
nmcli connection show --active
```

Inspect DNS configuration:

```bash
resolvectl status
```

The last command requires systemd-resolved.

A DHCP-assigned address may appear with information such as:

```text
inet 192.168.1.120/24 brd 192.168.1.255 scope global dynamic eth0
```

The `dynamic` label indicates that the address was dynamically configured, although the exact output can differ by configuration mechanism.

#### Enabling DHCP with NetworkManager

NetworkManager can configure an interface to obtain its IPv4 settings automatically.

First, identify the connection profile:

```bash
nmcli connection show
```

Configure DHCP:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method auto
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the assigned address:

```bash
ip -4 addr show
```

Inspect the connection details:

```bash
nmcli connection show "Wired connection 1"
```

The `ipv4.method auto` setting enables automatic IPv4 configuration, typically through DHCP.

#### Requesting a DHCP Lease with dhclient

On systems that use `dhclient`, a DHCP lease can be requested manually.

Request a lease:

```bash
sudo dhclient eth0
```

The client attempts to obtain IPv4 configuration for the specified interface.

Display current addresses:

```bash
ip -4 addr show dev eth0
```

Inspect the routing table:

```bash
ip route show
```

The exact behavior depends on the installed DHCP client and whether another network manager is already controlling the interface.

Do not run an independent DHCP client against an interface managed by NetworkManager or another service unless the configuration explicitly supports that arrangement.

#### Releasing a DHCP Lease with dhclient

A DHCP client can release an assigned lease.

Example:

```bash
sudo dhclient -r eth0
```

The `-r` option requests the release of the current lease.

Inspect the interface afterward:

```bash
ip -4 addr show dev eth0
```

Releasing a lease can remove network connectivity from the interface.

Do not release the lease on an interface that provides your active remote management connection unless you have another way to recover access.

#### Renewing a DHCP Lease with dhclient

To request or renew a lease:

```bash
sudo dhclient -v eth0
```

The `-v` option enables verbose output.

This helps administrators inspect DHCP communication and identify problems.

Example output may include messages indicating:

```text
DHCPDISCOVER
DHCPOFFER
DHCPREQUEST
DHCPACK
```

The exact output depends on the client implementation and the server response.

A manual DHCP request does not always force the server to assign a different IP address.

The server may renew the existing lease.

#### Understanding DHCP Lease Files

DHCP clients commonly maintain lease information locally.

The location and format depend on the DHCP implementation.

For ISC `dhclient`, a common lease file location is:

```text
/var/lib/dhcp/dhclient.leases
```

Some distributions or versions use interface-specific lease files or other directories.

Inspect the common location if it exists:

```bash
sudo cat /var/lib/dhcp/dhclient.leases
```

Search for lease-related files:

```bash
sudo find /var/lib -type f -iname '*lease*' 2>/dev/null
```

Lease files may contain information such as:

- Assigned IP address.
- DHCP server identifier.
- Lease start time.
- Lease expiration time.
- Renewal and rebinding timers.
- DHCP options.

Not every DHCP client uses this exact file format or location.

#### Understanding NetworkManager DHCP Information

NetworkManager stores connection profiles and manages the runtime configuration received through DHCP.

Inspect a device:

```bash
nmcli device show eth0
```

Display relevant DHCP properties:

```bash
nmcli -f DHCP4 device show eth0
```

For IPv6:

```bash
nmcli -f DHCP6 device show eth0
```

These commands display DHCP information when available.

The exact properties depend on the NetworkManager version and the active DHCP configuration.

#### Renewing DHCP Configuration with NetworkManager

NetworkManager manages lease renewal automatically when a connection uses DHCP.

To request a reconnection and refresh the connection:

```bash
sudo nmcli connection down "Wired connection 1"

sudo nmcli connection up "Wired connection 1"
```

This disconnects and reconnects the profile.

The DHCP server may provide the same IP address again.

A connection restart is not always necessary for ordinary lease renewal because NetworkManager handles renewal automatically.

#### Managing DHCP with systemd-networkd

`systemd-networkd` can manage DHCP through network configuration files.

A basic DHCP-enabled interface configuration may look like:

```ini
[Match]
Name=eth0

[Network]
DHCP=ipv4
```

Save the configuration in a file such as:

```text
/etc/systemd/network/20-wired.network
```

Restart systemd-networkd:

```bash
sudo systemctl restart systemd-networkd
```

Inspect the interface:

```bash
networkctl status eth0
```

Display the assigned IPv4 address:

```bash
ip -4 addr show dev eth0
```

The `DHCP=` option can also be configured for IPv6 or both protocol families.

Example:

```ini
[Match]
Name=eth0

[Network]
DHCP=yes
```

`DHCP=yes` enables DHCP for both IPv4 and IPv6 according to the systemd-networkd configuration and available network services.

Configuration syntax and supported options depend on the systemd version.

#### Understanding DHCP with Netplan

Netplan is a network configuration utility used by some Linux distributions, particularly Ubuntu.

It generates configuration for supported networking backends such as NetworkManager and systemd-networkd.

A DHCP-enabled Ethernet configuration may look like:

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp6: false
```

Save the configuration in an appropriate YAML file under:

```text
/etc/netplan/
```

Generate the backend configuration:

```bash
sudo netplan generate
```

Apply the configuration:

```bash
sudo netplan apply
```

For remote systems, consider using:

```bash
sudo netplan try
```

`netplan try` provides a temporary configuration confirmation mechanism and can revert changes if they are not confirmed within the specified period.

Inspect the resulting configuration:

```bash
ip addr show dev eth0
```

The interface name and configuration backend must match the actual system.

#### Understanding DHCP Client Logs

DHCP-related logs are useful when a client cannot obtain or renew an address.

Inspect NetworkManager logs:

```bash
journalctl -u NetworkManager
```

Display recent messages:

```bash
journalctl -u NetworkManager -n 100
```

Follow messages in real time:

```bash
journalctl -u NetworkManager -f
```

Inspect systemd-networkd logs:

```bash
journalctl -u systemd-networkd
```

For a traditional `dhclient` implementation, messages may also appear in system logs.

Search for DHCP-related events:

```bash
sudo journalctl | grep -i dhcp
```

Inspect recent kernel and network messages:

```bash
dmesg | grep -i -E 'eth|link|network'
```

Log locations and message formats vary between distributions.

#### Troubleshooting DHCP Client Problems

A Linux client may fail to obtain a DHCP address for several reasons.

Common causes include:

- DHCP server unavailable.
- Physical network disconnection.
- Disabled network interface.
- Incorrect VLAN configuration.
- DHCP address pool exhausted.
- Firewall blocking DHCP traffic.
- DHCP relay misconfiguration.
- Conflicting network managers.
- Invalid DHCP server configuration.
- NetworkManager marking the device unmanaged.

A structured troubleshooting process is recommended.

**Step 1: Check the Interface State**

```bash
ip link show dev eth0
```

Ensure the interface is enabled and has a working link when using Ethernet.

**Step 2: Check Existing IP Configuration**

```bash
ip -4 addr show dev eth0
```

Determine whether the interface has a valid IPv4 address.

**Step 3: Check NetworkManager Status**

```bash
nmcli device status
```

Check whether the device is connected, disconnected, or unmanaged.

**Step 4: Check the DHCP Client Logs**

```bash
journalctl -u NetworkManager -n 100
```

Look for DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, DHCPACK, or DHCPNAK messages.

**Step 5: Capture DHCP Traffic**

```bash
sudo tcpdump -ni eth0 \
  'udp port 67 or udp port 68'
```

This helps determine whether DHCP messages are being transmitted and received.

**Step 6: Check the DHCP Server and Address Pool**

If you administer the DHCP server, verify:

- Server availability.
- Address pool capacity.
- Subnet configuration.
- Excluded addresses.
- Reservations.
- Lease database.
- Relay configuration.

**Step 7: Verify the Resulting Configuration**

```bash
ip addr show dev eth0
ip route show
```

Verify that the client received the expected address and route.

#### Best Practices for DHCP Client Management

- Identify the DHCP client implementation before managing leases.
- Avoid running multiple independent DHCP clients on the same interface.
- Use NetworkManager or systemd-networkd consistently.
- Monitor lease renewal and expiration.
- Inspect DHCP logs when address assignment fails.
- Verify the assigned gateway and DNS servers.
- Avoid releasing leases on remote management interfaces.
- Use packet capture to investigate communication problems.
- Protect DHCP configuration and credentials where applicable.

---

### Understanding DHCP Reservations

A DHCP reservation is a configuration that associates a specific client identifier with a predefined IP address.

It allows a DHCP server to assign the same IP address to a particular device whenever that device requests network configuration.

DHCP reservations combine the centralized management of DHCP with the predictability of static addressing.

They are commonly used for servers, printers, network appliances, monitoring devices, and other systems that require stable IP addresses.

#### Understanding Why DHCP Reservations Are Used

Dynamic DHCP allocation may assign different addresses to a device over time.

This can create problems when other systems need to communicate with that device using a predictable IP address.

For example, consider a network printer:

```text
Printer Name: Office-Printer
IP Address:   192.168.1.150
```

If the printer receives a different address after its lease expires, users or applications may no longer be able to reach it using the previous address.

A DHCP reservation solves this problem by associating the printer with a specific address on the DHCP server.

The printer continues to use DHCP, but the server consistently assigns its reserved address.

#### Understanding How DHCP Reservations Work

A DHCP reservation is usually created by associating an IP address with a client identifier.

In many Ethernet networks, the MAC address is used for this association.

Example:

```text
Device:       Office-Printer
MAC Address:  00:11:22:33:44:55
Reserved IP:  192.168.1.150
```

When the printer sends a DHCP request, the server identifies the client and checks its reservation configuration.

If the reservation matches, the server offers the configured address.

The client then completes the DHCP process and obtains the reserved address.

#### Understanding MAC-Based Reservations

Many DHCP servers use the client's hardware address to identify devices.

For example:

```text
MAC Address: 00:11:22:33:44:55
IP Address:  192.168.1.150
```

This is common for Ethernet devices.

However, DHCP client identification is not always based exclusively on the MAC address.

DHCPv4 clients may also use a Client Identifier option.

A server can use different matching rules depending on its implementation and configuration.

#### Understanding DHCP Client Identifiers

DHCPv4 defines a Client Identifier option, known as option 61.

A DHCP client can include this identifier in its messages to identify itself to the DHCP server.

A server may use the client identifier rather than the hardware address when matching reservations.

This distinction is important because a reservation based only on a MAC address may not match a client that uses a different identifier.

For reliable reservations, administrators should understand which identifier the DHCP server actually uses.

#### Understanding DHCP Reservation vs. Static IP Configuration

Both reservations and static IP addresses provide predictable network addressing, but they work differently.

| Feature | DHCP Reservation | Static IP |
|---|---|---|
| Address Assignment | DHCP Server | Manually configured |
| Centralized Management | Yes | Usually no |
| DHCP Required | Yes | No |
| Predictable Address | Yes | Yes |
| Client Configuration | Automatic | Manual |
| Address Changes | Managed by server | Managed locally |
| Lease Management | Yes | No DHCP lease required |

A DHCP reservation is often preferable when centralized address management is important.

Static IP configuration may be more appropriate when a device must operate without depending on DHCP.

#### Understanding Reservation Address Planning

A well-designed DHCP network should have a clear address allocation plan.

Example:

```text
Network:          192.168.1.0/24
Gateway:          192.168.1.1

Infrastructure:   192.168.1.2 - 192.168.1.49
Reserved Devices: 192.168.1.50 - 192.168.1.99
DHCP Pool:        192.168.1.100 - 192.168.1.200
Other Addresses:  192.168.1.201 - 192.168.1.254
```

Example reservations:

| Device | MAC Address | Reserved IP |
|---|---|---|
| Office-Printer | 00:11:22:33:44:55 | 192.168.1.50 |
| File-Server | 00:AA:BB:CC:DD:EE | 192.168.1.51 |
| NAS-Device | 00:12:34:56:78:90 | 192.168.1.52 |

The DHCP server must be configured to avoid assigning reserved addresses to unrelated clients.

The exact address allocation policy depends on the DHCP server implementation.

#### Configuring DHCP Reservations on a DHCP Server

Reservations are configured on the DHCP server, not normally on the client.

The following examples illustrate reservation configuration using different DHCP server implementations.

**1. ISC DHCP Server**

ISC DHCP Server traditionally uses the `dhcpd.conf` configuration file.

A reservation can be defined as follows:

```conf
subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.100 192.168.1.200;

    option routers 192.168.1.1;
    option subnet-mask 255.255.255.0;
    option domain-name-servers 1.1.1.1, 8.8.8.8;

    host office-printer {
        hardware ethernet 00:11:22:33:44:55;
        fixed-address 192.168.1.50;
    }
}
```

In this example:

- The DHCP pool contains `192.168.1.100` through `192.168.1.200`.
- The default gateway is `192.168.1.1`.
- The printer is associated with `192.168.1.50`.
- The printer receives its reserved address through DHCP.

The reservation address should not conflict with another allocation.

Validate the configuration:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

Restart the DHCP server:

```bash
sudo systemctl restart isc-dhcp-server
```

The service name and configuration path vary by distribution.

ISC DHCP Server is a legacy implementation and has reached end-of-life. New deployments should generally consider a maintained alternative such as Kea DHCP.

**2. Kea DHCP Server**

Kea DHCP is a modern DHCP server implementation.

Its DHCPv4 configuration commonly uses JSON.

A simplified reservation example is:

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "eth0" ]
    },

    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },

    "subnet4": [
      {
        "subnet": "192.168.1.0/24",

        "pools": [
          {
            "pool": "192.168.1.100 - 192.168.1.200"
          }
        ],

        "reservations": [
          {
            "hw-address": "00:11:22:33:44:55",
            "ip-address": "192.168.1.50",
            "hostname": "office-printer"
          }
        ],

        "option-data": [
          {
            "name": "routers",
            "data": "192.168.1.1"
          },
          {
            "name": "domain-name-servers",
            "data": "1.1.1.1, 8.8.8.8"
          }
        ]
      }
    ]
  }
}
```

This example illustrates a DHCPv4 reservation based on a hardware address.

Kea supports additional reservation identifiers and configuration options.

Validate the configuration with the appropriate Kea configuration-checking command for the installed version.

For example:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Restart the service:

```bash
sudo systemctl restart kea-dhcp4-server
```

Service names and configuration locations may differ between distributions and Kea packages.

**3. dnsmasq**

`dnsmasq` provides lightweight DNS forwarding and DHCP services.

A reservation can be defined using a `dhcp-host` directive.

Example:

```conf
dhcp-range=192.168.1.100,192.168.1.200,255.255.255.0,24h

dhcp-option=option:router,192.168.1.1

dhcp-option=option:dns-server,1.1.1.1,8.8.8.8

dhcp-host=00:11:22:33:44:55,192.168.1.50,office-printer,24h
```

The `dhcp-host` directive associates the client with its reserved address.

Restart dnsmasq:

```bash
sudo systemctl restart dnsmasq
```

Validate the configuration using the options supported by the installed dnsmasq version and package.

#### Renewing a DHCP Reservation on the Client

After a reservation is created on the DHCP server, the client may need to renew its DHCP configuration.

For a client using `dhclient`:

```bash
sudo dhclient -r eth0
sudo dhclient -v eth0
```

For a client managed by NetworkManager:

```bash
sudo nmcli connection down "Wired connection 1"

sudo nmcli connection up "Wired connection 1"
```

Inspect the resulting address:

```bash
ip -4 addr show dev eth0
```

The client should receive the reserved address if the reservation matches its identifier and the DHCP server is configured correctly.

A reservation does not automatically force an already configured client to immediately change its address.

#### Understanding DHCP Reservations and Address Pools

A DHCP server must manage reservations and dynamic address pools consistently.

Consider:

```text
Network:        192.168.1.0/24
Reserved IP:    192.168.1.50
Dynamic Pool:   192.168.1.100 - 192.168.1.200
```

The reserved address is outside the dynamic pool.

This is a common address planning approach.

Some DHCP servers also support reservations inside dynamic pools and handle those addresses specially.

The exact behavior depends on the server implementation.

Administrators should ensure that reservations do not conflict with:

- Other reservations.
- Manually configured static addresses.
- Active DHCP leases.
- Addresses allocated by other DHCP servers.

#### Understanding DHCP Reservation Security

DHCP reservations provide predictable address allocation, but they are not a strong authentication mechanism.

A MAC address can be changed or spoofed.

An unauthorized device may attempt to imitate a reserved client's identifier.

Therefore, reservations should not be treated as a replacement for network authentication or access control.

Additional security measures may include:

- IEEE 802.1X network authentication.
- DHCP snooping.
- Switch port security.
- Network segmentation.
- Firewall rules.
- Monitoring unexpected DHCP activity.

Reservations help organize network addressing, but they do not prove the identity of a device.

#### Verifying DHCP Reservations

After configuring a reservation, verify the assignment from both the server and client sides.

**On the DHCP Server:**

- Verify the reservation configuration.
- Check the client identifier or hardware address.
- Inspect active leases.
- Review DHCP server logs.
- Check for address conflicts.

**On the DHCP Client:**

Display the assigned address:

```bash
ip -4 addr show
```

Inspect the DHCP connection:

```bash
nmcli device show
```

Inspect the routing table:

```bash
ip route show
```

Test gateway connectivity:

```bash
ping -c 4 192.168.1.1
```

Inspect the DHCP server logs to confirm that the expected reservation was used.

#### Troubleshooting DHCP Reservation Problems

Common DHCP reservation problems include:

- Incorrect MAC address.
- Incorrect client identifier.
- Reservation configured in the wrong subnet.
- Address conflict.
- Reservation outside an incorrectly configured subnet.
- Another DHCP server responding to the client.
- Old lease information.
- Incorrect server configuration.
- Client using a different network interface.
- MAC randomization changing the client's hardware address.

A structured troubleshooting process should include:

**1. Verify the Client MAC Address**

```bash
ip link show dev eth0
```

**2. Inspect the Client's DHCP Configuration**

```bash
nmcli device show eth0
```

**3. Verify the Server Reservation**

Check that the reservation identifier matches the client's actual DHCP identity.

**4. Inspect DHCP Traffic**

```bash
sudo tcpdump -ni eth0 \
  'udp port 67 or udp port 68'
```

**5. Inspect Server Logs**

Check the DHCP server logs for requests, offers, acknowledgments, and rejected assignments.

**6. Renew the Client Lease**

Use the DHCP management mechanism responsible for the interface.

**7. Verify the Assigned Address**

```bash
ip -4 addr show dev eth0
```

#### Best Practices for DHCP Reservations

- Maintain a documented IP address allocation plan.
- Use reservations for devices that require predictable addresses.
- Verify the actual DHCP client identifier.
- Avoid overlapping address assignments.
- Keep reservation records synchronized with network documentation.
- Monitor active leases and address conflicts.
- Remember that MAC addresses can be changed or spoofed.
- Use network authentication and access controls for stronger security.
- Test reservations after changing DHCP server configuration.
- Use maintained DHCP server implementations for new deployments.

#### Additional Resources

- [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 2132 — DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132)
- [RFC 3046 — DHCP Relay Agent Information Option](https://www.rfc-editor.org/rfc/rfc3046)
- [RFC 8415 — DHCP for IPv6](https://www.rfc-editor.org/rfc/rfc8415)
- [ISC DHCP Documentation](https://kb.isc.org/docs/isc-dhcp-44-manual-pages-dhcpdconf)
- [Kea DHCP Documentation](https://kea.readthedocs.io/)
- [dnsmasq Manual](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
- [NetworkManager Documentation](https://networkmanager.dev/docs/)
- [Linux ip Manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux tcpdump Manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html)

---


## IP Routing

IP Routing is the process of determining how network packets travel from a source network to a destination network.

When a Linux system sends an IP packet, it must determine where the packet should be delivered next.

The destination may be:

- Another device on the same local network.
- A device on a different subnet.
- A remote network reachable through a router.
- A destination reachable through the default gateway.

Routing allows devices to communicate across different networks without requiring a direct physical connection between every device.

Linux provides powerful routing capabilities through the kernel networking stack and the `ip` command.

Understanding IP routing is essential for network administration, troubleshooting, server management, and configuring Linux as a router.

### Understanding IP Routing

IP Routing is the process of selecting a path for forwarding IP packets toward their destination.

Routers and other IP-enabled systems use routing information to determine the next hop for each packet.

A routing decision is generally based on the destination IP address, routing table entries, routing policies, and other relevant network parameters.

#### Understanding Why Routing Is Necessary

Consider a network containing three different subnets:

```text
Network A: 192.168.1.0/24
Network B: 192.168.2.0/24
Network C: 192.168.3.0/24
```

Each network contains devices that can communicate directly with other devices on the same local subnet.

However, communication between different subnets requires a router or another device capable of forwarding IP packets.

For example:

```text
+-------------------+
| Network A         |
| 192.168.1.0/24    |
+-------------------+
          |
          |
+-------------------+
| Router            |
|                   |
| 192.168.1.1       |
| 192.168.2.1       |
| 192.168.3.1       |
+-------------------+
     |         |
     |         |
+---------+ +---------+
|Network B| |Network C|
|192.168.2| |192.168.3|
+---------+ +---------+
```

If a computer in Network A wants to communicate with a device in Network B, it sends the packet to its configured gateway.

The router examines the destination address and forwards the packet toward Network B.

Without routing, devices on separate IP networks would not normally be able to communicate with each other.

#### Understanding Routers and Routing Devices

A router is a device that forwards IP packets between different networks.

Routers can be:

- Dedicated hardware routers.
- Linux servers configured to forward packets.
- Virtual routers.
- Cloud networking gateways.
- Firewall appliances.
- Network devices combining routing and firewall functionality.

A Linux system can operate as a router when IP forwarding is enabled and appropriate routes and firewall rules are configured.

For example, a Linux server with two network interfaces could connect two separate networks:

```text
Network A
192.168.10.0/24
       |
       |
    eth0
192.168.10.1
+----------------+
| Linux Router   |
|                |
| IP Forwarding  |
| Enabled        |
+----------------+
192.168.20.1
    eth1
       |
       |
Network B
192.168.20.0/24
```

The Linux router receives packets through one interface and forwards them through another when the routing decision allows it.

#### Understanding the Main Routing Components

Several components participate in the routing process.

**1. Destination IP Address**

The destination IP address identifies the device or network to which a packet is being sent.

Example:

```text
192.168.2.50
```

The routing system uses this address to select an appropriate route.

**2. Source IP Address**

The source IP address identifies the sender of the packet.

It can also influence routing decisions when policy routing, source-specific routes, or multiple routing tables are configured.

**3. Next Hop**

The next hop is the next router or gateway to which a packet should be forwarded.

For example:

```text
Destination: 192.168.2.50
Next Hop:    192.168.1.1
```

The packet is sent to the router at `192.168.1.1`, which is responsible for forwarding it toward the destination.

A route to a directly connected network may not require an explicit gateway because the destination is reachable through the local interface.

**4. Network Interface**

The network interface is the device through which a packet is transmitted.

Examples include:

- `eth0`
- `ens33`
- `enp0s3`
- `wlan0`
- `wlp2s0`
- `lo`

The actual interface name depends on the operating system and hardware.

**5. Routing Table**

The routing table contains information used to determine where packets should be sent.

It can include:

- Destination networks.
- Next-hop gateways.
- Output interfaces.
- Route metrics.
- Routing tables.
- Route types.

Linux maintains routing information inside the kernel.

#### Understanding Directly Connected Networks

When an IP address is assigned to a network interface, Linux normally creates a route for the connected subnet.

For example:

```bash
sudo ip addr add 192.168.1.10/24 dev eth0
sudo ip link set eth0 up
```

The system can now recognize:

```text
192.168.1.0/24
```

as a directly connected network.

A route may look like:

```text
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

This indicates that destinations inside `192.168.1.0/24` are reachable directly through `eth0`.

No separate gateway is required for communication with devices in that subnet.

#### Understanding Default Routes

A default route is used when no more specific matching route is available.

For IPv4, the default route is represented by:

```text
0.0.0.0/0
```

For IPv6, it is represented by:

```text
::/0
```

Example:

```text
default via 192.168.1.1 dev eth0
```

This means that packets without a more specific matching route are sent to the gateway `192.168.1.1` through `eth0`.

A default route is commonly used to provide access to external networks and the Internet.

#### Understanding the Longest Prefix Match

Linux uses the longest prefix match principle when selecting routes based on destination addresses.

This means that the most specific matching route is preferred.

Consider the following routing entries:

```text
192.168.0.0/16 dev eth0
192.168.1.0/24 dev eth1
192.168.1.128/25 dev eth2
default via 192.168.1.1 dev eth0
```

Now consider a packet destined for:

```text
192.168.1.150
```

The destination matches:

- `192.168.0.0/16`
- `192.168.1.0/24`
- `192.168.1.128/25`
- `0.0.0.0/0`

The most specific matching route is:

```text
192.168.1.128/25 dev eth2
```

Therefore, the packet uses `eth2`.

A route with a longer prefix contains a smaller and more specific destination network.

Longest prefix matching is fundamental to IP routing.

#### Understanding Route Metrics

A route metric is a value used to compare routes that otherwise have the same destination prefix and are eligible under the routing rules.

In general, a lower metric is preferred when comparing otherwise equivalent routes in the same routing decision context.

Example:

```text
default via 192.168.1.1 dev eth0 metric 100
default via 192.168.2.1 dev eth1 metric 200
```

The route through `eth0` has a lower metric and is generally preferred.

Metrics are particularly useful when a system has multiple network connections.

For example:

- Ethernet as the primary connection.
- Wi-Fi as a secondary connection.
- A backup Internet gateway.
- Multiple routes to the same destination.

Route metrics are not the only factors involved in routing selection. Policy rules, route scope, route type, and other routing attributes can also affect the decision.

#### Understanding Route Types

Linux supports several route types.

Common route types include:

| Route Type | Description |
|---|---|
| unicast | Normal route used to forward packets |
| local | Route to addresses assigned to the local system |
| broadcast | Route for broadcast destinations |
| multicast | Route associated with multicast traffic |
| blackhole | Silently discards matching packets |
| unreachable | Discards packets and reports the destination as unreachable |
| prohibit | Discards packets and reports communication as administratively prohibited |
| throw | Stops lookup in the current routing table and allows policy routing to continue with another table |

Most ordinary network configurations primarily use unicast routes.

Special route types are useful for advanced routing, traffic control, and security policies.

#### Understanding Routing Protocols

Routers can learn routes manually or dynamically.

Static routing requires administrators to configure routes explicitly.

Dynamic routing protocols exchange routing information between routers.

Common routing protocols include:

| Protocol | Description |
|---|---|
| RIP | Distance-vector routing protocol |
| OSPF | Link-state interior gateway routing protocol |
| IS-IS | Link-state routing protocol |
| BGP | Path-vector routing protocol |

Linux can participate in dynamic routing through additional routing software such as FRRouting (FRR).

Dynamic routing is commonly used in large enterprise networks, service provider networks, and complex infrastructure environments.

For smaller networks, static routes are often sufficient.

#### Understanding IPv4 and IPv6 Routing

Linux supports routing for both IPv4 and IPv6.

The routing commands are similar, but the address formats and protocol behavior differ.

Inspect IPv4 routes:

```bash
ip -4 route show
```

Inspect IPv6 routes:

```bash
ip -6 route show
```

Display all routes:

```bash
ip route show
ip -6 route show
```

IPv4 and IPv6 can use different gateways, interfaces, routing policies, and default routes.

#### Understanding Routing Decisions with ip route get

The `ip route get` command asks the kernel how it would route a packet toward a particular destination.

Example:

```bash
ip route get 8.8.8.8
```

Possible output:

```text
8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.10
```

This indicates:

- Destination: `8.8.8.8`
- Next Hop: `192.168.1.1`
- Output Interface: `eth0`
- Selected Source Address: `192.168.1.10`

This command is especially useful when troubleshooting routing problems.

You can also test a route using a specific source address:

```bash
ip route get 8.8.8.8 from 192.168.1.10
```

For policy-routing environments, the command supports additional parameters such as `mark` and `vrf`, depending on the system configuration.

#### Understanding Routing and ARP

Routing and ARP work together during IPv4 communication.

Routing determines the next hop and output interface.

ARP resolves the IPv4 address of the next hop into a MAC address on the local network.

For example, suppose a Linux computer wants to send a packet to:

```text
Destination: 8.8.8.8
Gateway:     192.168.1.1
```

Because `8.8.8.8` is outside the local subnet, the system sends the Ethernet frame to the gateway.

It uses ARP to discover the MAC address associated with `192.168.1.1`.

The IP packet still contains:

```text
Source IP:      192.168.1.10
Destination IP: 8.8.8.8
```

However, the Ethernet frame contains the gateway's MAC address as its destination.

Routing selects the next hop, while ARP resolves the next hop's local link-layer address.

IPv6 uses Neighbor Discovery Protocol (NDP) instead of ARP.

#### Understanding the Role of the Kernel

Linux performs routing decisions through its kernel networking stack.

The kernel maintains routing information and processes packets received from or sent through network interfaces.

Important components include:

- Network interfaces.
- Routing tables.
- Policy routing rules.
- Neighbor tables.
- Netfilter hooks.
- IP forwarding configuration.

The `ip` command communicates with the kernel through the Netlink interface.

This allows administrators to inspect and modify network configuration without directly modifying kernel data structures.

---

### Inspecting the Routing Table

A routing table contains the information Linux uses to determine how packets should reach their destinations.

Inspecting the routing table is one of the most important steps when troubleshooting network connectivity.

Linux provides the `ip route` command for managing and displaying IPv4 routes.

IPv6 routing information can be inspected with `ip -6 route`.

#### Displaying the IPv4 Routing Table

Display the current IPv4 routing table:

```bash
ip route show
```

A typical output might look like:

```text
default via 192.168.1.1 dev eth0 proto dhcp src 192.168.1.10 metric 100
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

Understanding the output:

| Field | Description |
|---|---|
| default | Default route |
| via | Next-hop gateway |
| dev | Output network interface |
| proto | Route origin or protocol identifier |
| scope | Route scope |
| src | Preferred source IP address |
| metric | Route preference value |

The exact output depends on the network configuration.

#### Understanding Route Protocol Values

The `proto` field describes the route's origin or protocol identifier.

Common values include:

| Protocol | Description |
|---|---|
| kernel | Route created by the kernel, commonly for connected addresses |
| boot | Route installed during system startup |
| static | Route configured manually or by a network manager |
| dhcp | Route installed through DHCP configuration |
| ra | Route learned through IPv6 Router Advertisements |

The `proto` field does not necessarily identify a dynamic routing protocol such as OSPF or BGP.

#### Displaying the IPv6 Routing Table

Display IPv6 routes:

```bash
ip -6 route show
```

Example output:

```text
default via fe80::1 dev eth0 proto ra metric 100
2001:db8:1::/64 dev eth0 proto kernel metric 256
fe80::/64 dev eth0 proto kernel metric 256
```

Understanding the output:

- `default` represents the IPv6 default route.
- `via fe80::1` identifies the next-hop gateway.
- `dev eth0` identifies the output interface.
- `proto ra` indicates a route learned through Router Advertisement.
- `2001:db8:1::/64` represents a directly connected IPv6 network.
- `fe80::/64` represents a link-local network on the interface.

The addresses shown are illustrative.

#### Displaying All Routing Information

Display IPv4 routes:

```bash
ip -4 route
```

Display IPv6 routes:

```bash
ip -6 route
```

Display the main routing table explicitly:

```bash
ip route show table main
```

Display the local routing table:

```bash
ip route show table local
```

Linux maintains multiple routing tables for different routing purposes.

The local table contains routes associated with local addresses and other local destinations.

The main table contains ordinary routes used in common routing decisions.

#### Understanding Linux Routing Tables

Linux supports multiple routing tables.

This capability is used in advanced configurations such as:

- Policy-based routing.
- Multiple Internet connections.
- Source-specific routing.
- Virtual routing environments.
- VPN routing.
- Traffic separation.

Common routing table identifiers include:

| Table | ID | Purpose |
|---|---:|---|
| local | 255 | Local and broadcast routes |
| main | 254 | Main routing table |
| default | 253 | Default routing table |
| custom | 1-252 | Administrator-defined tables |

The routing table names and identifiers are commonly defined in:

```text
/etc/iproute2/rt_tables
```

Inspect the file:

```bash
cat /etc/iproute2/rt_tables
```

Example custom table:

```text
100    custom
200    vpn
```

Custom routing tables are useful when different traffic sources need different routes.

#### Displaying Routing Rules

Linux supports policy routing through routing rules.

Display the current IPv4 rules:

```bash
ip rule show
```

Display IPv6 rules:

```bash
ip -6 rule show
```

A typical output may look like:

```text
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default
```

The rules determine which routing tables are consulted and in what order.

A lower numerical priority is evaluated before a higher numerical priority.

The default rules usually consult the local table first, followed by the main table and then the default table.

Additional rules can select routes based on:

- Source IP address.
- Destination IP address.
- Firewall mark.
- Incoming interface.
- Other supported selectors.

#### Checking the Route to a Destination

Use `ip route get` to inspect how Linux will route traffic to a destination.

Example:

```bash
ip route get 1.1.1.1
```

Possible output:

```text
1.1.1.1 via 192.168.1.1 dev eth0 src 192.168.1.10
```

This shows the selected route and preferred source address.

Test a destination inside a local network:

```bash
ip route get 192.168.1.50
```

The result should normally show a directly connected route if the destination belongs to a connected subnet.

Test a destination outside the local network:

```bash
ip route get 8.8.8.8
```

The result will normally use a default gateway if no more specific route exists.

#### Inspecting Routing Information with route

The `route` command is an older utility from the `net-tools` package.

Display the routing table:

```bash
route -n
```

The `-n` option displays numeric addresses rather than attempting name resolution.

Example output:

```text
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    100    0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
```

The `route` command is useful when working with older Linux systems.

However, the modern recommended tool is:

```bash
ip route
```

#### Inspecting Routing Information with netstat

The `netstat` utility can also display routing information.

Example:

```bash
netstat -rn
```

The `-r` option displays the routing table.

The `-n` option disables name resolution.

Like `route`, `netstat` belongs to the older `net-tools` package.

For modern Linux administration, prefer `ip route`.

#### Inspecting Routes for a Specific Interface

Linux does not provide a universal `ip route` option that lists only routes associated with an interface in every possible routing configuration.

However, route output can be filtered:

```bash
ip route show dev eth0
```

For IPv6:

```bash
ip -6 route show dev eth0
```

This is useful when checking which routes use a specific network interface.

#### Understanding Route Cache and Modern Linux

Older Linux systems exposed a traditional IPv4 routing cache.

Administrators sometimes used commands such as:

```bash
ip route show cache
```

Modern Linux kernels do not use the old global IPv4 route cache in the same way.

Therefore, `ip route show cache` may return no useful information or indicate that the operation is unsupported.

For modern troubleshooting, use:

```bash
ip route get <destination>
```

This asks the kernel to perform a routing lookup for a particular destination.

#### Understanding Routing Table Changes

Routing tables can change when:

- A network interface becomes active or inactive.
- A DHCP lease is obtained or renewed.
- A default gateway changes.
- NetworkManager activates a connection.
- systemd-networkd applies configuration.
- A VPN connection is established.
- A routing daemon learns or removes routes.
- An administrator adds or deletes routes.

Temporary routes may disappear when the system restarts or when the network manager reapplies its configuration.

Persistent routing configuration should be managed through the appropriate network management system.

#### Monitoring Routing Changes

The `ip monitor` command can monitor routing events.

Monitor route changes:

```bash
ip monitor route
```

Monitor IPv4 address and route changes:

```bash
ip monitor address route
```

Monitor neighbor table changes:

```bash
ip monitor neigh
```

This is useful for identifying unexpected changes in network configuration.

Press `Ctrl+C` to stop monitoring.

#### Troubleshooting Routing Table Problems

When a system cannot reach a destination, inspect its routing table.

A practical troubleshooting sequence is:

**Step 1: Check Network Interfaces**

```bash
ip link show
```

**Step 2: Check IP Addresses**

```bash
ip addr show
```

**Step 3: Inspect the Routing Table**

```bash
ip route show
```

**Step 4: Check the Default Gateway**

```bash
ip route show default
```

**Step 5: Inspect the Route to the Destination**

```bash
ip route get 8.8.8.8
```

**Step 6: Check Neighbor Resolution**

```bash
ip neigh show
```

**Step 7: Test Connectivity**

```bash
ping -c 4 192.168.1.1
```

Then test an external IP address:

```bash
ping -c 4 1.1.1.1
```

A failed ping does not always prove that routing is broken because firewalls and remote systems may block ICMP traffic.

#### Best Practices for Routing Table Inspection

- Inspect routes before modifying network configuration.
- Verify the default gateway.
- Check both IPv4 and IPv6 routing tables.
- Use `ip route get` to investigate routing decisions.
- Understand route metrics and prefix lengths.
- Inspect policy routing rules when ordinary routes appear correct.
- Monitor route changes during troubleshooting.
- Prefer `iproute2` tools over legacy `net-tools` utilities.
- Distinguish temporary routes from persistent configuration.

---

### Managing Static Routes

A static route is a manually configured route that defines how packets should reach a particular destination network.

Unlike dynamic routes, static routes are not automatically learned through routing protocols.

Administrators configure static routes when a network requires a specific path that is not already available through directly connected routes or the default gateway.

Static routes are commonly used in:

- Small networks.
- Enterprise infrastructure.
- VPN environments.
- Server networks.
- Data centers.
- Network segmentation.
- Multi-gateway configurations.

Linux provides the `ip route` command to add, modify, and delete static routes.

#### Understanding Static Routes

Consider a Linux system with the following network configuration:

```text
Local Network:  192.168.1.0/24
Local Address:  192.168.1.10
Default Gateway: 192.168.1.1
```

Another network exists behind a different router:

```text
Remote Network: 10.10.10.0/24
Next Hop:       192.168.1.254
```

The Linux system needs to know that packets destined for `10.10.10.0/24` should be sent through `192.168.1.254`.

A static route provides this information.

```text
10.10.10.0/24 via 192.168.1.254
```

Without this route, the system may send traffic through its default gateway instead.

#### Understanding the Syntax of ip route add

The basic syntax is:

```bash
ip route add <destination-network> via <gateway> dev <interface>
```

Example:

```bash
sudo ip route add 10.10.10.0/24 \
  via 192.168.1.254 dev eth0
```

This command adds a route for `10.10.10.0/24` through the gateway `192.168.1.254` using `eth0`.

The gateway must be reachable through the selected interface unless a more advanced routing configuration explicitly provides another resolution mechanism.

#### Adding a Static Route

Add a route to a remote network:

```bash
sudo ip route add 10.10.10.0/24 \
  via 192.168.1.254
```

Specify the output interface:

```bash
sudo ip route add 10.10.10.0/24 \
  via 192.168.1.254 dev eth0
```

Specify a route metric:

```bash
sudo ip route add 10.10.10.0/24 \
  via 192.168.1.254 dev eth0 metric 100
```

The metric helps compare this route with other eligible routes to the same destination prefix.

#### Adding a Directly Connected Route

A route does not always require a gateway.

If a destination network is directly reachable through an interface, a route can specify the interface alone.

Example:

```bash
sudo ip route add 172.16.10.0/24 dev eth1
```

This tells Linux that destinations inside `172.16.10.0/24` can be reached directly through `eth1`.

This configuration assumes that the network is actually reachable on that link.

#### Adding a Host Route

A host route defines a route to a single IP address.

For IPv4, a host route normally uses a `/32` prefix.

Example:

```bash
sudo ip route add 10.10.10.50/32 \
  via 192.168.1.254 dev eth0
```

This route applies specifically to:

```text
10.10.10.50
```

It does not apply to other addresses in `10.10.10.0/24`.

For IPv6, a host route normally uses `/128`.

#### Adding a Default Route

A default route provides a gateway for destinations without a more specific matching route.

Add an IPv4 default route:

```bash
sudo ip route add default via 192.168.1.1 dev eth0
```

Alternatively:

```bash
sudo ip route add 0.0.0.0/0 \
  via 192.168.1.1 dev eth0
```

For IPv6:

```bash
sudo ip -6 route add default via fe80::1 dev eth0
```

IPv6 link-local gateways generally require an output interface because the same link-local address range exists on every link.

Adding a default route can change where all external traffic is sent.

Use caution when modifying default routes on remote systems.

#### Adding Multiple Routes

A Linux system can contain multiple static routes.

Example:

```bash
sudo ip route add 10.10.10.0/24 \
  via 192.168.1.254 dev eth0

sudo ip route add 10.20.20.0/24 \
  via 192.168.1.253 dev eth0

sudo ip route add 172.16.0.0/16 \
  via 192.168.1.252 dev eth0
```

Inspect the routing table:

```bash
ip route show
```

The resulting table may contain:

```text
10.10.10.0/24 via 192.168.1.254 dev eth0
10.20.20.0/24 via 192.168.1.253 dev eth0
172.16.0.0/16 via 192.168.1.252 dev eth0
```

Linux selects the most specific matching route for each destination.

#### Understanding Route Replacement

The `ip route replace` command adds a route if it does not exist or replaces the matching route if it does.

Example:

```bash
sudo ip route replace 10.10.10.0/24 \
  via 192.168.1.253 dev eth0
```

This is useful when updating an existing route without first checking whether it exists.

Compare:

| Command | Purpose |
|---|---|
| `ip route add` | Adds a new route |
| `ip route replace` | Adds or replaces a route |
| `ip route change` | Modifies an existing route |
| `ip route del` | Deletes a route |

The `change` operation requires a matching existing route.

#### Modifying an Existing Static Route

Change the gateway of an existing route:

```bash
sudo ip route change 10.10.10.0/24 \
  via 192.168.1.253 dev eth0
```

Change the metric:

```bash
sudo ip route change 10.10.10.0/24 \
  via 192.168.1.253 dev eth0 metric 200
```

Verify the modification:

```bash
ip route show
```

If the route does not exist, use `add` or `replace` instead.

#### Deleting a Static Route

Delete a route:

```bash
sudo ip route del 10.10.10.0/24
```

A route can also be deleted by specifying its gateway:

```bash
sudo ip route del 10.10.10.0/24 \
  via 192.168.1.254
```

Delete a default route:

```bash
sudo ip route del default
```

Delete an IPv6 route:

```bash
sudo ip -6 route del 2001:db8:10::/64
```

Always verify the routing table after removing routes:

```bash
ip route show
ip -6 route show
```

Removing a route that is currently used for remote access can interrupt connectivity.

#### Understanding Static Route Metrics

Metrics can be used to configure route preference.

Example:

```bash
sudo ip route add 10.10.10.0/24 \
  via 192.168.1.254 dev eth0 metric 100

sudo ip route add 10.10.10.0/24 \
  via 192.168.2.254 dev eth1 metric 200
```

Both routes target the same destination prefix.

The lower-metric route is generally preferred when both routes are otherwise eligible in the same routing decision context.

The second route can provide an alternative path.

However, configuring multiple routes does not automatically guarantee failover or load balancing in every network configuration.

Actual behavior depends on route installation, link state, monitoring, and routing policy.

#### Understanding On-Link Routes

An on-link route indicates that a destination can be reached directly through a particular network interface without using a separate gateway.

Example:

```bash
sudo ip route add 192.168.2.0/24 dev eth1
```

This is appropriate when the destination network is directly connected to `eth1`.

The kernel uses neighbor resolution to discover the destination device's link-layer address.

#### Understanding Static Routes with IPv6

Linux supports static IPv6 routes through `ip -6 route`.

Add an IPv6 route:

```bash
sudo ip -6 route add 2001:db8:20::/64 \
  via 2001:db8:10::1 dev eth0
```

Inspect IPv6 routes:

```bash
ip -6 route show
```

Delete the route:

```bash
sudo ip -6 route del 2001:db8:20::/64
```

For a link-local next-hop gateway, specify the interface:

```bash
sudo ip -6 route add 2001:db8:20::/64 \
  via fe80::1 dev eth0
```

IPv6 routes use the same general routing principles as IPv4, but their address formats and neighbor discovery mechanisms differ.

#### Understanding Policy Routing

Policy routing allows Linux to select routing tables based on more than just the destination address.

For example, a server with two Internet connections may need to send traffic from one source address through one gateway and traffic from another source address through a different gateway.

Inspect routing rules:

```bash
ip rule show
```

Create a custom routing table entry:

```text
100    isp2
```

Add a route to the custom table:

```bash
sudo ip route add default \
  via 192.168.2.1 dev eth1 table isp2
```

Create a rule for traffic from a specific source address:

```bash
sudo ip rule add from 192.168.2.10/32 \
  table isp2 priority 1000
```

Inspect the custom table:

```bash
ip route show table isp2
```

Inspect the routing rules:

```bash
ip rule show
```

Test a routing decision:

```bash
ip route get 8.8.8.8 from 192.168.2.10
```

Remove the policy rule:

```bash
sudo ip rule del from 192.168.2.10/32 \
  table isp2 priority 1000
```

Remove the custom default route:

```bash
sudo ip route del default table isp2
```

Policy routing is an advanced topic and should be tested carefully because incorrect rules can make traffic unreachable.

#### Making Static Routes Persistent

Routes added with `ip route add` are normally temporary.

They are stored in the running kernel configuration and generally disappear after a reboot or when network management software replaces the configuration.

Persistent routes should be configured through the network management system responsible for the interface.

Common approaches include:

- NetworkManager connection profiles.
- systemd-networkd `.network` files.
- Netplan YAML configuration.
- Distribution-specific network configuration files.

The correct method depends on the Linux distribution and active network management service.

**1. Persistent Routes with NetworkManager**

Add a static IPv4 route to a NetworkManager connection:

```bash
sudo nmcli connection modify "Wired connection 1" \
  +ipv4.routes "10.10.10.0/24 192.168.1.254"
```

Reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect configured routes:

```bash
nmcli connection show "Wired connection 1"
```

For IPv6:

```bash
sudo nmcli connection modify "Wired connection 1" \
  +ipv6.routes "2001:db8:20::/64 2001:db8:10::1"
```

The connection profile must use the correct interface, address configuration, and reachable gateway.

**2. Persistent Routes with systemd-networkd**

A `.network` file can contain static routes.

Example:

```ini
[Match]
Name=eth0

[Network]
DHCP=ipv4

[Route]
Destination=10.10.10.0/24
Gateway=192.168.1.254
Metric=100
```

Save the file under:

```text
/etc/systemd/network/
```

Restart systemd-networkd:

```bash
sudo systemctl restart systemd-networkd
```

Inspect the route:

```bash
ip route show
```

**3. Persistent Routes with Netplan**

A Netplan configuration can define static routes.

Example:

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      routes:
        - to: 10.10.10.0/24
          via: 192.168.1.254
          metric: 100
```

Validate and generate the configuration:

```bash
sudo netplan generate
```

Apply the configuration:

```bash
sudo netplan apply
```

For remote systems, consider using:

```bash
sudo netplan try
```

Netplan uses the configured networking backend to apply the resulting routes.

#### Understanding Static Routing Troubleshooting

A static route may not work because:

- The gateway is unreachable.
- The wrong interface is specified.
- The destination prefix is incorrect.
- Another route is more specific.
- The route metric is unfavorable.
- A firewall blocks forwarding or traffic.
- IP forwarding is disabled on an intermediate Linux router.
- The return path is missing.
- Network management software replaces the route.
- Neighbor resolution fails.

Use the following commands to investigate:

```bash
ip route show
ip route get 10.10.10.50
ip addr show
ip neigh show
```

Test the next-hop gateway:

```bash
ping -c 4 192.168.1.254
```

Inspect the path to the destination:

```bash
traceroute 10.10.10.50
```

Or:

```bash
tracepath 10.10.10.50
```

A successful route lookup does not guarantee that the destination is reachable. The next hop, forwarding configuration, firewall, and return route must also work.

#### Best Practices for Static Route Management

- Document destination networks and gateways.
- Verify that gateways are reachable before adding routes.
- Use the correct output interface.
- Prefer the most specific route required.
- Configure metrics when multiple eligible paths exist.
- Understand policy routing before creating custom rules.
- Make routes persistent through the active network manager.
- Verify return routing on remote networks.
- Keep a recovery method when changing routes remotely.
- Remove obsolete routes carefully.

---

### Understanding Packet Forwarding

Packet forwarding is the process of receiving an IP packet on one network interface and transmitting it through another interface toward its destination.

It is one of the fundamental operations performed by routers.

Linux can forward packets between network interfaces when IP forwarding is enabled and the routing and firewall configuration allows it.

Understanding packet forwarding is important when configuring Linux systems as:

- Routers.
- Firewalls.
- VPN gateways.
- Network bridges with routed interfaces.
- Internet gateways.
- Virtual machine gateways.
- Container network gateways.

#### Understanding the Difference Between Routing and Forwarding

Routing and forwarding are related but different concepts.

**Routing** determines which path should be used to reach a destination.

**Forwarding** is the actual process of moving a packet toward its next destination using the selected route.

For example:

```text
Routing:
Destination 10.10.10.50
Next Hop    192.168.1.254
Interface   eth0

Forwarding:
Receive packet
      |
      v
Inspect destination
      |
      v
Perform route lookup
      |
      v
Apply forwarding policies
      |
      v
Transmit packet through selected interface
```

Routing provides the decision.

Forwarding performs the packet transfer.

#### Understanding Host Traffic and Forwarded Traffic

Linux systems process two major categories of IP traffic.

**1. Locally Generated Traffic**

Locally generated traffic originates from applications running on the Linux system.

For example:

```bash
ping -c 4 8.8.8.8
```

The Linux system creates an IP packet and uses its routing table to determine how to send it.

This traffic is routed through the local output path.

**2. Forwarded Traffic**

Forwarded traffic arrives on one interface and is transmitted through another interface.

For example:

```text
Client A
192.168.10.10
      |
      |
    eth0
      |
+------------------+
| Linux Router     |
|                  |
| IP Forwarding    |
| Enabled          |
+------------------+
      |
    eth1
      |
      |
Client B
192.168.20.10
```

The router receives a packet from Client A and forwards it toward Client B.

The packet is not originally generated by an application running on the router.

This distinction is important when configuring Linux firewalls because locally generated traffic and forwarded traffic follow different Netfilter paths.

#### Understanding IP Forwarding

By default, a Linux system configured as an ordinary host typically does not forward IPv4 packets between interfaces.

IP forwarding can be enabled through kernel parameters.

Check the current IPv4 forwarding setting:

```bash
sysctl net.ipv4.ip_forward
```

Possible output:

```text
net.ipv4.ip_forward = 0
```

A value of `0` means IPv4 forwarding is disabled.

A value of `1` means IPv4 forwarding is enabled.

#### Enabling IPv4 Forwarding Temporarily

Enable IPv4 forwarding immediately:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Verify the setting:

```bash
sysctl net.ipv4.ip_forward
```

Alternatively, write directly to the kernel parameter:

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

This change is temporary and generally does not survive a reboot.

#### Disabling IPv4 Forwarding

Disable forwarding:

```bash
sudo sysctl -w net.ipv4.ip_forward=0
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

Disabling forwarding prevents ordinary IPv4 packet forwarding by the kernel, subject to the system's other networking mechanisms.

Do not disable forwarding on systems that depend on routing traffic between networks.

#### Making IPv4 Forwarding Persistent

To enable IPv4 forwarding permanently, configure the system's sysctl settings.

Create a configuration file:

```bash
sudo nano /etc/sysctl.d/99-ip-forwarding.conf
```

Add:

```conf
net.ipv4.ip_forward = 1
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

The setting should remain enabled after reboot.

The `/etc/sysctl.d/` directory is commonly used for persistent kernel parameter configuration.

#### Understanding IPv6 Forwarding

Linux supports IPv6 packet forwarding as well.

Check the global IPv6 forwarding setting:

```bash
sysctl net.ipv6.conf.all.forwarding
```

Enable IPv6 forwarding temporarily:

```bash
sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

Disable it:

```bash
sudo sysctl -w net.ipv6.conf.all.forwarding=0
```

Enable it persistently by adding:

```conf
net.ipv6.conf.all.forwarding = 1
```

to an appropriate sysctl configuration file.

IPv6 forwarding has additional considerations involving Router Advertisements.

When a Linux system becomes an IPv6 router, the kernel's handling of Router Advertisements on interfaces may change.

A router that needs to learn an upstream default route through Router Advertisements may require interface-specific configuration such as:

```conf
net.ipv6.conf.eth0.accept_ra = 2
```

The exact configuration depends on the network design.

IPv6 forwarding should not be enabled without understanding the role of Router Advertisements, default routes, and firewall rules.

#### Understanding the Packet Forwarding Process

When a Linux router receives a packet, several operations take place.

A simplified forwarding process includes:

**1. Packet Reception**

The incoming network interface receives an Ethernet frame.

The network interface passes the frame to the Linux networking stack.

**2. Ethernet Processing**

The kernel processes the link-layer frame and identifies the encapsulated protocol.

For an IPv4 packet, the Ethernet EtherType is normally:

```text
0x0800
```

For IPv6:

```text
0x86DD
```

**3. IP Header Processing**

The kernel examines the IP packet.

Important fields include:

- Source IP address.
- Destination IP address.
- Protocol.
- Packet length.
- Time To Live (TTL) for IPv4.
- Hop Limit for IPv6.

**4. Routing Lookup**

The kernel checks the destination address against its routing configuration.

It determines:

- Whether the destination is local.
- Whether the packet should be forwarded.
- Which route matches.
- Which next hop should be used.
- Which output interface should be selected.

**5. Forwarding and Firewall Processing**

If the packet is intended for another network, it passes through the relevant forwarding path and security checks.

Netfilter firewall rules can allow, reject, or drop forwarded traffic.

**6. TTL or Hop Limit Update**

For IPv4, the TTL is reduced by at least one when the packet is forwarded.

For IPv6, the Hop Limit is reduced by one.

If the value reaches zero, the packet is discarded and an appropriate ICMP error may be generated.

**7. Neighbor Resolution**

The router determines the link-layer address of the next hop.

For IPv4, this commonly uses ARP.

For IPv6, it uses Neighbor Discovery Protocol.

**8. Packet Transmission**

The router creates a new link-layer frame and transmits the packet through the selected output interface.

The IP packet normally retains its source and destination IP addresses during ordinary routing.

However, its link-layer headers change between network segments.

#### Understanding TTL and Hop Limit

TTL and Hop Limit prevent packets from circulating indefinitely through routing loops.

For IPv4, the Time To Live field is reduced by each router that forwards the packet.

For IPv6, the equivalent field is called Hop Limit.

Example:

```text
Initial TTL: 64

After Router 1: 63
After Router 2: 62
After Router 3: 61
```

If the TTL reaches zero, the packet is discarded.

Routers commonly send an ICMP Time Exceeded message to the original source.

This behavior is used by tools such as `traceroute` to discover network paths.

#### Understanding IP Forwarding and Netfilter

Linux uses Netfilter to provide packet filtering, connection tracking, NAT, and other network packet processing capabilities.

Forwarded traffic follows a different firewall path from locally generated traffic.

A simplified Netfilter path for forwarded IPv4 traffic is:

```text
Incoming Interface
        |
        v
   PREROUTING
        |
        v
  Routing Decision
        |
        v
    FORWARD
        |
        v
   POSTROUTING
        |
        v
Outgoing Interface
```

The main hooks have different purposes:

| Hook | Purpose |
|---|---|
| PREROUTING | Processes incoming packets before the routing decision |
| INPUT | Processes packets destined for the local system |
| FORWARD | Processes packets routed through the system |
| OUTPUT | Processes packets generated locally |
| POSTROUTING | Processes packets before they leave the system |

This distinction is important when configuring Linux firewalls.

For example, allowing SSH access to a Linux router involves the INPUT path, while allowing clients to communicate through the router involves the FORWARD path.

#### Understanding Forwarding and Firewall Rules

Enabling IP forwarding does not automatically allow all traffic to pass through the Linux system.

Firewall policies may still block forwarded packets.

Inspect the nftables ruleset:

```bash
sudo nft list ruleset
```

If the system uses iptables:

```bash
sudo iptables -L -n -v
```

Inspect the forwarding chain:

```bash
sudo iptables -L FORWARD -n -v
```

A firewall may have a default forwarding policy of DROP.

In that case, packets may be routed correctly but still be blocked by firewall rules.

The exact firewall configuration depends on the system and whether it uses nftables, iptables compatibility tools, firewalld, or another firewall manager.

#### Understanding Packet Forwarding and NAT

Network Address Translation (NAT) modifies IP packet addresses as traffic passes through a network device.

NAT is commonly used when multiple private IPv4 devices share one public IPv4 address.

For example:

```text
Private Network:
192.168.1.0/24

Client:
192.168.1.10

Linux Gateway:
192.168.1.1

Public Interface:
eth1
```

When the client accesses an external network, the gateway can translate the private source address to its public address.

This is commonly implemented using Source NAT (SNAT) or masquerading.

NAT is not the same as routing.

Routing selects where packets should go.

NAT changes selected packet address or port information.

A system may perform routing without NAT, and NAT requires appropriate packet forwarding when it is used between networks.

#### Understanding Source NAT and Masquerading

Source NAT changes the source address of outgoing packets.

Masquerading is a form of Source NAT commonly used when the external interface receives a dynamic address.

A conceptual example using nftables:

```bash
sudo nft add table ip nat

sudo nft 'add chain ip nat postrouting {
    type nat hook postrouting priority srcnat;
    policy accept;
}'

sudo nft add rule ip nat postrouting \
  oifname "eth1" ip saddr 192.168.1.0/24 \
  masquerade
```

This example performs masquerading for traffic from `192.168.1.0/24` leaving through `eth1`.

It is only an example of a NAT rule.

A complete gateway configuration also requires appropriate forwarding rules, correct routes, interface configuration, and a suitable firewall policy.

Do not apply firewall rules on a production or remote system without understanding their effect.

#### Understanding Connection Tracking

Linux Netfilter can track network connections using connection tracking.

Connection tracking maintains information about traffic flows.

Common connection states include:

| State | Description |
|---|---|
| NEW | A connection or flow not yet established in the tracked state |
| ESTABLISHED | Packets belonging to an established tracked flow |
| RELATED | Traffic associated with an existing connection |
| INVALID | Traffic that cannot be associated with a valid tracked connection |
| UNTRACKED | Traffic explicitly excluded from connection tracking |

Connection tracking is frequently used to allow response traffic through a stateful firewall.

For example, a firewall may allow new outbound connections and established response traffic while rejecting unsolicited inbound connections.

The exact state transitions depend on the protocol and connection-tracking implementation.

#### Configuring a Basic Linux Router

Consider a Linux system with two network interfaces:

```text
eth0: 192.168.10.1/24
eth1: 192.168.20.1/24
```

The goal is to allow devices in both networks to communicate through the Linux router.

**Step 1: Inspect Network Interfaces**

```bash
ip link show
ip addr show
```

**Step 2: Configure the Interfaces**

Example temporary configuration:

```bash
sudo ip addr add 192.168.10.1/24 dev eth0
sudo ip addr add 192.168.20.1/24 dev eth1

sudo ip link set eth0 up
sudo ip link set eth1 up
```

Only use these commands if the addresses are not already configured.

**Step 3: Verify Connected Routes**

```bash
ip route show
```

The routing table should contain connected routes similar to:

```text
192.168.10.0/24 dev eth0
192.168.20.0/24 dev eth1
```

**Step 4: Enable IPv4 Forwarding**

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

**Step 5: Configure the Client Gateways**

Devices in Network A should use:

```text
Default Gateway: 192.168.10.1
```

Devices in Network B should use:

```text
Default Gateway: 192.168.20.1
```

**Step 6: Configure Firewall Rules**

Ensure that the firewall allows the required traffic through the FORWARD path.

For example, a controlled nftables forwarding policy might permit traffic between these two interfaces.

The precise rules should reflect the intended security policy rather than blindly allowing all forwarding.

**Step 7: Test Connectivity**

From a device in Network A:

```bash
ping 192.168.20.10
```

From a device in Network B:

```bash
ping 192.168.10.10
```

Successful communication depends on both sides having correct routes, valid addresses, and firewall rules that permit the traffic.

#### Understanding Return Routes

One of the most common routing problems is a missing return route.

A packet may reach its destination, but the destination may not know how to send the response back.

For example:

```text
Network A
192.168.10.0/24
        |
        |
   Linux Router
        |
        |
Network B
192.168.20.0/24
```

If a device in Network B does not use the Linux router as its gateway and has no alternative route to Network A, the response may travel through another gateway or fail.

Routing must work in both directions for successful bidirectional communication.

Always verify the forward path and return path.

#### Understanding Forwarding and Reverse Path Filtering

Linux supports Reverse Path Filtering (RPF) for IPv4.

It helps protect against certain IP source address spoofing scenarios by checking whether the source address of an incoming packet has a plausible route through the receiving interface.

Inspect the setting:

```bash
sysctl net.ipv4.conf.all.rp_filter
```

Common values:

| Value | Mode |
|---|---|
| 0 | Disabled |
| 1 | Strict mode |
| 2 | Loose mode |

Strict mode requires the best reverse route to the packet's source to use the receiving interface.

Loose mode checks whether a route to the source exists through any interface.

This setting can affect asymmetric routing and multi-homed systems.

Do not disable reverse path filtering without understanding the network's security and routing requirements.

#### Understanding Packet Forwarding Troubleshooting

If a Linux router cannot forward traffic, investigate each stage of the forwarding process.

**Step 1: Check Interface Status**

```bash
ip link show
```

**Step 2: Check IP Addresses**

```bash
ip addr show
```

**Step 3: Inspect Routing Tables**

```bash
ip route show
ip -6 route show
```

**Step 4: Check Forwarding Settings**

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

**Step 5: Inspect Firewall Rules**

```bash
sudo nft list ruleset
```

Or, if using iptables:

```bash
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
```

**Step 6: Inspect Neighbor Tables**

```bash
ip neigh show
```

**Step 7: Capture Packets on Both Interfaces**

Incoming traffic:

```bash
sudo tcpdump -ni eth0
```

Outgoing traffic:

```bash
sudo tcpdump -ni eth1
```

If a packet appears on the incoming interface but not the outgoing interface, investigate routing, forwarding settings, firewall rules, and kernel packet processing.

**Step 8: Check the Return Path**

Inspect the routing table on the destination device and verify that it can reach the original source network.

#### Best Practices for Packet Forwarding

- Enable forwarding only when the system needs to route traffic.
- Configure explicit and appropriate firewall policies.
- Verify routes on both sides of a connection.
- Understand the difference between INPUT and FORWARD firewall traffic.
- Use NAT only when the network design requires it.
- Monitor packet forwarding with `tcpdump`.
- Inspect connection tracking when troubleshooting stateful firewall behavior.
- Understand IPv4 and IPv6 forwarding separately.
- Consider reverse path filtering in multi-homed environments.
- Avoid exposing internal networks through unintended forwarding rules.

#### Additional Resources

- [RFC 791 — Internet Protocol (IPv4)](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 8200 — Internet Protocol, Version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 1812 — Requirements for IPv4 Routers](https://www.rfc-editor.org/rfc/rfc1812)
- [Linux IP Route Manual](https://man7.org/linux/man-pages/man8/ip-route.8.html)
- [Linux IP Rule Manual](https://man7.org/linux/man-pages/man8/ip-rule.8.html)
- [Linux Sysctl Documentation](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/)
- [Linux Netfilter Documentation](https://www.netfilter.org/documentation/)
- [FRRouting Documentation](https://docs.frrouting.org/)
- [Linux TCP/IP Networking Documentation](https://www.kernel.org/doc/html/latest/networking/)

---


## DNS

The Domain Name System (DNS) is a fundamental component of modern computer networks. It translates human-readable domain names into IP addresses that computers use to communicate with each other.

For example, users can access a website using:

```text
www.example.com
```

However, computers communicate across IP networks using addresses such as:

```text
93.184.216.34
```

DNS provides the mechanism that connects domain names to their corresponding network information.

DNS is essential for accessing websites, connecting to remote servers, sending emails, discovering network services, and communicating across the Internet.

Linux systems rely on DNS to resolve domain names into IP addresses and may use local DNS resolvers, network managers, caching services, or external DNS servers.

### Understanding the Domain Name System

The Domain Name System (DNS) is a distributed and hierarchical naming system used to associate domain names with information about network resources.

Its most common function is resolving domain names into IP addresses.

For example:

```text
www.example.com
```

Can resolve to:

```text
93.184.216.34
```

This allows users and applications to work with memorable names instead of numerical IP addresses.

#### Understanding Why DNS Is Necessary

Computers use IP addresses to identify network destinations.

Remembering numerical addresses for every website, server, and network service would be difficult.

DNS solves this problem by providing a human-readable naming system.

Consider the following example:

```text
User enters:
www.example.com

        |
        v

DNS Resolution

        |
        v

93.184.216.34

        |
        v

Connection to the destination server
```

DNS does not establish the actual application connection. It provides information that applications can use to locate the destination.

After resolution, the application uses the returned IP address to establish a connection through protocols such as TCP or QUIC.

#### Understanding the DNS Hierarchy

DNS uses a hierarchical structure.

The hierarchy starts at the root of the DNS namespace and continues through top-level domains and lower-level domains.

Example:

```text
                         .
                       Root
                         |
             +-----------+-----------+
             |           |           |
            .com        .org        .net
             |
          example
             |
            www
```

A complete domain name is made up of multiple labels separated by dots.

Consider:

```text
www.example.com.
```

Its components are:

| Component | Description |
|---|---|
| `.` | Root domain |
| `com` | Top-Level Domain (TLD) |
| `example` | Second-Level Domain |
| `www` | Subdomain or host label |

The final dot represents the DNS root.

It is commonly omitted in everyday use.

#### Understanding the Root DNS Servers

Root DNS servers are responsible for directing DNS resolvers toward the appropriate top-level domain servers.

They do not normally store the IP addresses of every website.

Instead, they provide referrals to authoritative name servers responsible for specific top-level domains.

There are 13 logical root server identities:

```text
A.ROOT-SERVERS.NET
B.ROOT-SERVERS.NET
C.ROOT-SERVERS.NET
...
M.ROOT-SERVERS.NET
```

These identities are operated through a globally distributed system of many physical instances using Anycast.

The root server system is managed by multiple independent organizations.

#### Understanding Top-Level Domains

A Top-Level Domain (TLD) is the final major label in a domain name.

Examples include:

| TLD | Description |
|---|---|
| `.com` | Commercial and general-purpose domains |
| `.org` | Originally intended for organizations |
| `.net` | Originally associated with network services |
| `.edu` | Educational institutions in the United States |
| `.gov` | U.S. government organizations |
| `.io` | Country-code TLD originally assigned to the British Indian Ocean Territory |
| `.uk` | United Kingdom |
| `.de` | Germany |
| `.ir` | Iran |
| `.tr` | Türkiye |

TLDs can be divided into several categories:

- Generic Top-Level Domains (gTLDs).
- Country-Code Top-Level Domains (ccTLDs).
- Sponsored Top-Level Domains (sTLDs).
- Internationalized Domain Names and TLDs.

TLDs are managed through the DNS root zone and their corresponding registries.

#### Understanding Authoritative DNS Servers

An authoritative DNS server stores DNS information for one or more DNS zones.

When a resolver needs information about a domain, it eventually obtains an answer from an authoritative source or from a valid cached copy.

For example, an authoritative server for:

```text
example.com
```

may provide records such as:

```text
www.example.com
mail.example.com
ftp.example.com
```

Authoritative servers provide the official DNS records for their configured zones.

There are two common authoritative server roles:

**Primary (Master) DNS Server**

The primary server is the source of zone data in a primary-secondary DNS configuration.

Administrators manage the zone information on this server.

**Secondary (Slave) DNS Server**

A secondary server obtains zone information from another authoritative server through zone transfers.

It can answer DNS queries independently, providing redundancy and improved availability.

The terms primary and secondary describe zone administration and transfer relationships, not necessarily which server is faster or more important.

#### Understanding Recursive and Authoritative DNS Servers

DNS servers can perform different roles.

**Recursive DNS Resolver**

A recursive resolver performs the work required to obtain an answer for a client.

It may contact:

- Root DNS servers.
- TLD DNS servers.
- Authoritative DNS servers.

It can also return previously cached results.

Examples include:

- Cloudflare DNS: `1.1.1.1`
- Google Public DNS: `8.8.8.8`
- Quad9 DNS: `9.9.9.9`

**Authoritative DNS Server**

An authoritative server provides official DNS records for the zones it manages.

It does not need to recursively resolve unrelated domain names.

**Forwarding DNS Server**

A forwarding server sends DNS queries to another resolver instead of performing the entire resolution process itself.

For example, a local DNS server may forward external queries to an upstream provider.

These roles can be implemented by different software and are not necessarily mutually exclusive in every deployment.

#### Understanding DNS Zones

A DNS zone is an administrative portion of the DNS namespace managed through a set of DNS records.

For example:

```text
example.com
```

may be managed as a DNS zone containing:

```text
example.com
www.example.com
mail.example.com
api.example.com
```

A zone does not necessarily contain every possible subdomain.

A subdomain can be delegated to another set of authoritative name servers.

For example:

```text
example.com
    |
    +-- www.example.com
    |
    +-- mail.example.com
    |
    +-- dev.example.com
            |
            +-- api.dev.example.com
```

The `dev.example.com` subdomain could be delegated to separate authoritative servers.

#### Understanding DNS Queries

A DNS query is a request for information about a domain name.

Common query types include:

- A record queries.
- AAAA record queries.
- MX record queries.
- NS record queries.
- TXT record queries.
- PTR record queries.

For example, an application may request the IPv4 address of:

```text
www.example.com
```

The resolver sends a DNS query asking for an A record.

The response may contain:

```text
www.example.com. 300 IN A 93.184.216.34
```

This response includes the domain name, TTL, class, record type, and returned value.

#### Understanding DNS Transport Protocols

DNS commonly uses UDP port 53 for standard queries.

It also uses TCP port 53 in several situations, including:

- Zone transfers.
- Responses that require TCP fallback.
- Queries or responses where TCP is otherwise selected.
- DNS implementations that support DNS over TCP.

Both UDP and TCP are important to DNS operation.

Other DNS transport methods include:

| Protocol | Default Port | Description |
|---|---:|---|
| Traditional DNS over UDP | 53 | Common DNS query transport |
| Traditional DNS over TCP | 53 | TCP-based DNS communication |
| DNS over TLS (DoT) | 853 | Encrypts DNS traffic using TLS |
| DNS over HTTPS (DoH) | 443 | Sends DNS queries over HTTPS |
| DNS over QUIC (DoQ) | 853 | Sends DNS queries over QUIC |

DoH and DoT encrypt DNS communication between the client and its configured resolver.

They do not automatically make every DNS response trustworthy or guarantee that the resolver has no logging policy.

#### Understanding DNS Caching

DNS caching stores previously obtained DNS answers for a period of time.

Caching improves performance and reduces unnecessary DNS queries.

For example:

```text
First Request:

Application
    |
    v
DNS Resolver
    |
    v
Authoritative DNS Server
    |
    v
IP Address Returned
    |
    v
Answer Cached
```

A later request may be answered directly from the cache.

DNS caching can happen at several levels:

- Application-level cache.
- Operating system or local resolver cache.
- Local network DNS server.
- Recursive DNS resolver.
- Intermediate DNS infrastructure.

Caching behavior depends on the application, operating system, resolver, and DNS record.

#### Understanding Time to Live (TTL)

Time to Live (TTL) specifies how long a DNS record may be cached.

TTL is expressed in seconds.

For example:

```text
www.example.com. 3600 IN A 93.184.216.34
```

The TTL is:

```text
3600 seconds
```

This means a caching resolver may retain the answer for up to one hour, subject to DNS caching rules.

Common TTL values include:

| TTL | Duration |
|---:|---|
| 60 | 1 minute |
| 300 | 5 minutes |
| 1800 | 30 minutes |
| 3600 | 1 hour |
| 86400 | 24 hours |

A lower TTL allows cached information to expire sooner but can increase DNS query traffic.

A higher TTL reduces repeated queries but can cause changes to take longer to appear in caches.

Changing a DNS record does not immediately remove copies that were already cached.

#### Understanding DNS Security

DNS was originally designed without comprehensive authentication or encryption.

Several technologies improve its security.

**DNSSEC**

DNS Security Extensions provide cryptographic authentication of DNS data.

DNSSEC helps resolvers verify that DNS responses have not been modified and originate from the expected DNS hierarchy.

Important DNSSEC record types include:

- DNSKEY
- RRSIG
- DS
- NSEC
- NSEC3

DNSSEC provides data origin authentication and integrity, but it does not encrypt ordinary DNS queries.

**DNS over TLS (DoT)**

DoT encrypts DNS communication using TLS.

Its commonly used port is:

```text
853/TCP
```

**DNS over HTTPS (DoH)**

DoH carries DNS queries over HTTPS.

Its commonly used port is:

```text
443/TCP
```

DoH can make DNS traffic resemble ordinary HTTPS traffic.

**DNS over QUIC (DoQ)**

DoQ carries DNS messages over QUIC and commonly uses:

```text
853/UDP
```

These technologies solve different problems.

DNSSEC protects DNS data integrity and authenticity, while encrypted DNS transports protect the communication channel between a client and its resolver.

---

### Understanding DNS Records

DNS records contain information about domain names and the services associated with them.

They are stored in DNS zones and returned in response to DNS queries.

Each record contains several fields, including:

- Name.
- TTL.
- Class.
- Type.
- Record data.

Example:

```text
www.example.com. 3600 IN A 93.184.216.34
```

Understanding DNS records is essential for configuring domains, hosting websites, setting up email services, and troubleshooting name resolution.

#### Understanding the Structure of a DNS Record

A typical DNS resource record follows this structure:

```text
NAME    TTL    CLASS    TYPE    VALUE
```

Example:

```text
www.example.com. 3600 IN A 93.184.216.34
```

Explanation:

| Field | Value | Description |
|---|---|---|
| NAME | `www.example.com.` | Domain name |
| TTL | `3600` | Cache lifetime in seconds |
| CLASS | `IN` | Internet class |
| TYPE | `A` | Record type |
| VALUE | `93.184.216.34` | IPv4 address |

The trailing dot represents the fully qualified domain name ending at the DNS root.

#### Understanding A Records

An A record maps a domain name to an IPv4 address.

Example:

```dns
example.com.     3600 IN A 93.184.216.34
www.example.com. 3600 IN A 93.184.216.34
```

This allows clients to resolve the domain names into IPv4 addresses.

Query an A record:

```bash
dig example.com A
```

Or:

```bash
host -t A example.com
```

A domain can have multiple A records.

This can be used for basic distribution of traffic across multiple IPv4 addresses, although DNS alone does not guarantee load balancing or health checking.

#### Understanding AAAA Records

An AAAA record maps a domain name to an IPv6 address.

Example:

```dns
example.com. 3600 IN AAAA 2001:db8::10
```

Query an AAAA record:

```bash
dig example.com AAAA
```

Or:

```bash
host -t AAAA example.com
```

A domain can have both A and AAAA records.

Applications may use either address family depending on system configuration, network connectivity, and address selection policies.

#### Understanding CNAME Records

A CNAME record creates an alias from one domain name to another canonical domain name.

Example:

```dns
www.example.com. 3600 IN CNAME example.com.
```

This means that `www.example.com` is an alias for `example.com`.

Query a CNAME record:

```bash
dig www.example.com CNAME
```

Important considerations:

- A CNAME points to another domain name, not directly to an IP address.
- The resolver follows the alias to obtain the final address.
- A CNAME normally cannot coexist with other ordinary data at the same owner name.
- A zone apex generally cannot use a conventional CNAME because it must contain records such as SOA and NS.

Some DNS providers offer ALIAS or ANAME-like features to provide apex alias behavior, but these are provider-specific mechanisms rather than standard DNS record types.

#### Understanding MX Records

An MX (Mail Exchange) record identifies the mail servers responsible for receiving email for a domain.

Example:

```dns
example.com. 3600 IN MX 10 mail.example.com.
```

The number `10` represents the preference value.

Lower preference values are preferred over higher values.

A domain can have multiple MX records:

```dns
example.com. 3600 IN MX 10 mail1.example.com.
example.com. 3600 IN MX 20 mail2.example.com.
```

In this example, mail systems normally prefer `mail1.example.com`.

If it is unavailable, they may attempt delivery through `mail2.example.com`.

Query MX records:

```bash
dig example.com MX
```

Or:

```bash
host -t MX example.com
```

The hostnames referenced by MX records should normally have appropriate address records.

#### Understanding NS Records

An NS (Name Server) record identifies the authoritative name servers for a DNS zone.

Example:

```dns
example.com. 3600 IN NS ns1.example.com.
example.com. 3600 IN NS ns2.example.com.
```

These records identify the servers responsible for answering authoritative queries for the zone.

Query NS records:

```bash
dig example.com NS
```

Or:

```bash
host -t NS example.com
```

NS records are important for DNS delegation and zone administration.

#### Understanding SOA Records

An SOA (Start of Authority) record contains administrative information about a DNS zone.

Example:

```dns
example.com. 3600 IN SOA ns1.example.com. admin.example.com. (
    2026112901
    3600
    900
    1209600
    300
)
```

The SOA record contains several important fields:

| Field | Description |
|---|---|
| MNAME | Primary name server for the zone |
| RNAME | Responsible party's email address in DNS format |
| Serial | Zone version number |
| Refresh | Interval before a secondary checks for updates |
| Retry | Interval before retrying a failed refresh |
| Expire | Time after which a secondary may stop serving expired zone data |
| Minimum | Historically used as the default negative-cache TTL; modern negative caching uses this SOA value |

The serial number should be updated when zone data changes so secondary servers can identify newer versions.

Query the SOA record:

```bash
dig example.com SOA
```

#### Understanding TXT Records

A TXT record stores text associated with a domain.

TXT records are commonly used for domain verification and email security.

Example:

```dns
example.com. 3600 IN TXT "verification=abc123"
```

Common uses include:

- Domain ownership verification.
- SPF records.
- DKIM-related public keys.
- DMARC policies.
- Service configuration.

Query TXT records:

```bash
dig example.com TXT
```

A TXT record can contain multiple character strings within a single record, and the DNS response format may display them separately.

#### Understanding SPF Records

Sender Policy Framework (SPF) specifies which mail servers are authorized to send email for a domain.

SPF is published as a TXT record.

Example:

```dns
example.com. 3600 IN TXT "v=spf1 ip4:192.0.2.10 include:_spf.example.net -all"
```

Common SPF mechanisms include:

| Mechanism | Description |
|---|---|
| `ip4` | Authorizes an IPv4 address or network |
| `ip6` | Authorizes an IPv6 address or network |
| `include` | Includes another domain's SPF policy |
| `a` | Uses addresses associated with the domain's A or AAAA records |
| `mx` | Uses addresses of the domain's MX hosts |
| `all` | Matches all remaining senders |

Common qualifiers include:

| Qualifier | Meaning |
|---|---|
| `+` | Pass |
| `-` | Fail |
| `~` | SoftFail |
| `?` | Neutral |

An SPF policy should be designed carefully.

A domain should publish only one SPF policy record for a given owner name.

#### Understanding DKIM Records

DomainKeys Identified Mail (DKIM) allows receiving mail systems to verify a cryptographic signature associated with an email.

The public key is published in DNS as a TXT record.

Example:

```dns
selector1._domainkey.example.com. 3600 IN TXT "v=DKIM1; k=rsa; p=PUBLIC_KEY"
```

The selector identifies the key used for a particular signing configuration.

A mail server uses the corresponding private key to sign messages.

Receiving systems retrieve the public key from DNS and use it to verify the signature.

DKIM helps verify message integrity and the association between a message and a signing domain.

#### Understanding DMARC Records

Domain-based Message Authentication, Reporting, and Conformance (DMARC) provides a policy framework for email authentication.

It builds on SPF and DKIM.

A DMARC record is published as a TXT record under:

```text
_dmarc.example.com
```

Example:

```dns
_dmarc.example.com. 3600 IN TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"
```

Common DMARC policy values:

| Policy | Description |
|---|---|
| `none` | Monitoring without requesting enforcement |
| `quarantine` | Requests suspicious messages be treated as suspicious |
| `reject` | Requests rejection of messages that fail DMARC |

DMARC also supports aggregate and forensic reporting options, subject to receiver support and privacy considerations.

#### Understanding PTR Records

A PTR (Pointer) record performs reverse DNS resolution.

It maps an IP address to a domain name.

For example:

```dns
34.216.184.93.in-addr.arpa. 3600 IN PTR example.com.
```

PTR records for IPv4 use the special `in-addr.arpa` namespace.

For IPv6, reverse DNS uses the `ip6.arpa` namespace.

Query a PTR record:

```bash
dig -x 8.8.8.8
```

Or:

```bash
host 8.8.8.8
```

PTR records are commonly used for:

- Mail server configuration.
- Network diagnostics.
- Logging and monitoring.
- Reverse DNS verification.

Reverse DNS is not guaranteed to exist for every IP address.

#### Understanding SRV Records

An SRV (Service) record specifies the location of a service.

It can define the hostname and port used by a service.

Example:

```dns
_sip._tcp.example.com. 3600 IN SRV 10 5 5060 sipserver.example.com.
```

The record contains:

```text
Priority Weight Port Target
```

| Field | Description |
|---|---|
| Priority | Lower values are preferred |
| Weight | Relative selection weight among records with the same priority |
| Port | Service port |
| Target | Hostname providing the service |

SRV records are used by services such as:

- SIP.
- XMPP.
- LDAP-related service discovery.
- Microsoft Active Directory.
- Other applications that support DNS service discovery.

Query SRV records:

```bash
dig _sip._tcp.example.com SRV
```

#### Understanding CAA Records

A Certification Authority Authorization (CAA) record specifies which certificate authorities are authorized to issue certificates for a domain.

Example:

```dns
example.com. 3600 IN CAA 0 issue "letsencrypt.org"
```

Common CAA tags include:

- `issue`: Controls authorization for ordinary certificates.
- `issuewild`: Controls authorization for wildcard certificates.
- `iodef`: Specifies a reporting destination for certain policy violations.

Query CAA records:

```bash
dig example.com CAA
```

CAA records help domain owners communicate certificate issuance restrictions to participating certificate authorities.

#### Understanding DNS Record Types

The following table summarizes common DNS records:

| Record | Purpose |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| CNAME | Creates an alias |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| SOA | Provides zone administration information |
| TXT | Stores text data |
| PTR | Maps an IP address to a domain name |
| SRV | Identifies a service endpoint |
| CAA | Defines certificate authority authorization |
| DNSKEY | Publishes DNSSEC public keys |
| DS | Establishes a DNSSEC delegation relationship |
| RRSIG | Contains a DNSSEC signature |
| NSEC | Provides authenticated denial-of-existence information |
| NSEC3 | Provides hashed denial-of-existence information |

#### Querying Different DNS Record Types

The `dig` command can retrieve specific record types.

A record:

```bash
dig example.com A
```

AAAA record:

```bash
dig example.com AAAA
```

MX record:

```bash
dig example.com MX
```

NS record:

```bash
dig example.com NS
```

SOA record:

```bash
dig example.com SOA
```

TXT record:

```bash
dig example.com TXT
```

CNAME record:

```bash
dig www.example.com CNAME
```

CAA record:

```bash
dig example.com CAA
```

PTR record:

```bash
dig -x 8.8.8.8
```

SRV record:

```bash
dig _sip._tcp.example.com SRV
```

These commands are useful when configuring domains and diagnosing DNS-related problems.

---

### Understanding DNS Resolution

DNS resolution is the process of obtaining DNS information for a domain name.

The most common example is resolving a domain name into an IP address.

When an application needs to connect to:

```text
www.example.com
```

It must obtain a usable IP address before establishing the network connection.

The DNS resolution process involves local configuration, resolver libraries, caching, recursive resolvers, and authoritative DNS servers.

#### Understanding the DNS Resolution Process

A typical DNS resolution process follows these steps:

```text
Application
    |
    v
Local Name Resolution
    |
    v
DNS Stub Resolver
    |
    v
Recursive DNS Resolver
    |
    v
Root DNS Server
    |
    v
TLD DNS Server
    |
    v
Authoritative DNS Server
    |
    v
DNS Response
    |
    v
Application Receives IP Address
```

The exact process may be shorter if an answer is already available in a cache.

For example, a recursive resolver may already have a valid cached answer and return it without contacting the root or authoritative servers.

#### Step 1: Application Requests Name Resolution

An application needs to connect to a hostname.

Example:

```text
www.example.com
```

The application requests the corresponding address through the operating system's name resolution interface.

On Linux, applications commonly use functions provided by the system C library and the Name Service Switch (NSS) configuration.

Not every application uses the operating system resolver. Some applications implement their own DNS resolution or use encrypted DNS services directly.

#### Step 2: Checking Local Name Resolution Sources

Before querying a DNS server, the operating system may check local name sources.

One important source is:

```text
/etc/hosts
```

Example:

```text
127.0.0.1 localhost
192.168.1.10 server.local server
```

If a hostname matches an entry in `/etc/hosts` and the configured resolution order uses it, the operating system can return the corresponding address without sending a DNS query.

Inspect the file:

```bash
cat /etc/hosts
```

The system's name resolution order is commonly configured through:

```text
/etc/nsswitch.conf
```

Inspect the hosts database configuration:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

Example:

```text
hosts: files dns
```

This indicates that local files are checked before DNS in the configured NSS lookup order.

Actual configurations may include additional modules such as:

- `myhostname`
- `resolve`
- `mdns`
- `sss`
- `ldap`

The exact order and behavior depend on the Linux distribution and installed services.

#### Step 3: Querying the Local DNS Resolver

If the hostname cannot be resolved through an earlier source, the system may send a query to its configured DNS resolver.

The resolver configuration can be inspected through:

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 192.168.1.1
nameserver 1.1.1.1
search example.local
```

The `nameserver` entries identify DNS servers.

The `search` directive defines domains that may be appended to unqualified names during resolution.

For example, resolving:

```text
server
```

may also involve querying:

```text
server.example.local
```

The exact behavior depends on resolver search rules and configuration.

On systems using systemd-resolved, `/etc/resolv.conf` may be a symbolic link to a generated or managed file.

#### Step 4: Querying the Recursive Resolver

A recursive DNS resolver is responsible for obtaining the requested answer.

It may first check its cache.

If a valid cached record exists, it can return the answer immediately.

Otherwise, it performs the required DNS lookups.

For example, it may begin by querying a root DNS server.

#### Step 5: Querying a Root DNS Server

The recursive resolver asks a root server where it can find information about the requested TLD.

For:

```text
www.example.com
```

The resolver needs information about:

```text
.com
```

The root server responds with a referral to the appropriate `.com` TLD name servers.

The root server normally does not provide the final IP address of `www.example.com`.

#### Step 6: Querying a TLD DNS Server

The recursive resolver contacts a `.com` TLD server.

It asks for the authoritative name servers responsible for:

```text
example.com
```

The TLD server returns a referral containing the relevant NS records and, when needed, glue records.

The resolver can then contact the authoritative DNS servers.

#### Step 7: Querying the Authoritative DNS Server

The recursive resolver contacts an authoritative server for `example.com`.

It requests the relevant record, such as:

```text
www.example.com A
```

The authoritative server returns the configured answer.

For example:

```text
www.example.com. 300 IN A 93.184.216.34
```

This is the authoritative DNS data for the requested name, subject to the zone configuration.

#### Step 8: Returning the DNS Response

The recursive resolver returns the answer to the client.

The answer may be cached according to its TTL.

The application receives the resolved address and can attempt to establish a connection.

For example:

```text
www.example.com
        |
        v
93.184.216.34
```

The application can now use the address to connect to the destination server.

#### Understanding Recursive and Iterative Queries

DNS supports different query behaviors.

**Recursive Query**

In a recursive query, the client asks a resolver to return a final answer or an error.

The resolver is responsible for performing the necessary work.

Example:

```text
Client
  |
  | Recursive Query
  v
Recursive Resolver
  |
  | Performs additional lookups
  v
Authoritative Servers
```

**Iterative Query**

In an iterative query, a DNS server returns the best information it has, which may be a referral to another server.

The querying resolver then contacts the next server itself.

Example:

```text
Resolver
   |
   v
Root Server
   |
   v
Referral to .com
   |
   v
.com Server
   |
   v
Referral to example.com
   |
   v
Authoritative Server
```

Recursive resolvers commonly use iterative queries when contacting root, TLD, and authoritative servers.

#### Understanding DNS Query Types

DNS messages can use different query types.

Common DNS query types include:

| Query Type | Description |
|---|---|
| Recursive | Requests a final answer from the server |
| Iterative | Allows referrals and partial information |
| Forward | Requests information through another resolver |
| Reverse | Resolves an IP address into a name using PTR records |

The query type describes the desired resolution behavior, not the DNS resource record type.

For example, an A record query can be sent as either a recursive or iterative query depending on the DNS client and server interaction.

#### Understanding DNS Caching During Resolution

Caching improves DNS performance by avoiding repeated lookups.

Suppose a resolver obtains:

```text
example.com A 93.184.216.34
```

with a TTL of 300 seconds.

The resolver may retain this result for up to five minutes.

During that period, subsequent clients may receive the cached answer.

Caching can occur in:

- Local applications.
- Local DNS services.
- Recursive resolvers.
- Network infrastructure.

A cached answer may have a remaining TTL lower than the original TTL.

For example:

```text
Original TTL: 300
Elapsed Time: 100
Remaining TTL: 200
```

Once the TTL expires, the resolver must obtain fresh information before using that cached record again.

#### Understanding Positive and Negative Caching

DNS resolvers cache both successful and unsuccessful results.

**Positive Caching**

A positive response contains the requested record.

Example:

```text
example.com A 93.184.216.34
```

**Negative Caching**

A negative response indicates that requested DNS information does not exist or cannot be provided.

Two important negative response types are:

- NXDOMAIN: The queried domain name does not exist.
- NODATA: The name exists, but the requested record type is not available.

Negative caching helps reduce repeated queries for nonexistent names or record types.

Negative-cache duration is generally derived from the SOA information in the authoritative response, according to DNS caching rules.

#### Understanding NXDOMAIN and SERVFAIL

DNS responses contain response codes that help identify the result of a query.

Common response codes include:

| Code | Name | Description |
|---:|---|---|
| 0 | NOERROR | Query completed without a DNS error |
| 1 | FORMERR | Query format error |
| 2 | SERVFAIL | Server failure |
| 3 | NXDOMAIN | Domain name does not exist |
| 4 | NOTIMP | Operation not implemented |
| 5 | REFUSED | Server refused the query |

A NOERROR response does not necessarily mean that the requested record exists.

For example, a response may return NOERROR with no answer records, indicating that the name exists but does not have the requested record type.

#### Understanding Forward and Reverse DNS Resolution

**Forward DNS Resolution**

Forward DNS maps a domain name to an IP address.

Example:

```text
www.example.com
        |
        v
93.184.216.34
```

Common record types:

- A
- AAAA

**Reverse DNS Resolution**

Reverse DNS maps an IP address to a domain name.

Example:

```text
8.8.8.8
   |
   v
dns.google
```

Reverse resolution uses PTR records.

For IPv4, the reverse lookup namespace is:

```text
in-addr.arpa
```

For IPv6, it is:

```text
ip6.arpa
```

Reverse DNS is configured separately from forward DNS.

Having an A or AAAA record does not automatically create a matching PTR record.

#### Understanding Split-Horizon DNS

Split-horizon DNS, also called split DNS, provides different DNS answers depending on the source network or resolver context.

For example:

Internal users may receive:

```text
server.example.com
192.168.1.10
```

External users may receive:

```text
server.example.com
203.0.113.10
```

This allows an organization to use different internal and external addresses for the same domain name.

Split DNS is commonly used in:

- Enterprise networks.
- VPN environments.
- Internal applications.
- Private infrastructure.
- Hybrid cloud networks.

It requires careful configuration to avoid exposing internal information or creating inconsistent resolution behavior.

#### Understanding DNS Propagation

DNS propagation is a common term used to describe the time required for DNS changes to become visible through different resolvers.

For example, an administrator changes:

```text
example.com A 192.0.2.10
```

to:

```text
example.com A 192.0.2.20
```

Some resolvers may continue returning the old address because they have cached it.

The new value becomes visible as cached records expire and resolvers obtain updated information.

DNS does not have a single global propagation process that pushes every update to every resolver immediately.

The visibility of changes depends on:

- Previous record TTL values.
- Negative caching.
- Resolver caching behavior.
- Authoritative DNS synchronization.
- Zone transfer timing.
- DNS delegation changes.

#### Understanding DNS Resolution with dig

The `dig` command is one of the most useful tools for investigating DNS resolution.

Basic query:

```bash
dig example.com
```

Query a specific record:

```bash
dig example.com A
```

Query using a specific DNS server:

```bash
dig @1.1.1.1 example.com A
```

Query using Google Public DNS:

```bash
dig @8.8.8.8 example.com A
```

Display a short answer:

```bash
dig +short example.com
```

Display the complete response:

```bash
dig +noall +answer example.com
```

Trace the resolution process:

```bash
dig +trace example.com
```

The `+trace` option performs an iterative trace starting from the DNS root, where network access and server configuration permit it.

#### Understanding DNS Resolution with nslookup

`nslookup` is a command-line tool for querying DNS servers.

Basic query:

```bash
nslookup example.com
```

Query a specific DNS server:

```bash
nslookup example.com 1.1.1.1
```

Query an MX record:

```bash
nslookup -type=MX example.com
```

Query an NS record:

```bash
nslookup -type=NS example.com
```

Although `nslookup` is widely available, `dig` generally provides more detailed control and output for advanced DNS troubleshooting.

#### Understanding DNS Resolution with host

The `host` command provides a simple interface for DNS lookups.

Resolve a domain:

```bash
host example.com
```

Query an IPv4 record:

```bash
host -t A example.com
```

Query an IPv6 record:

```bash
host -t AAAA example.com
```

Query MX records:

```bash
host -t MX example.com
```

Perform a reverse lookup:

```bash
host 8.8.8.8
```

The `host` command is useful for quick DNS checks.

#### Understanding DNS Resolution with getent

The `getent` command queries databases configured through the Name Service Switch.

Resolve a hostname using the system's configured name resolution process:

```bash
getent hosts example.com
```

Query IPv4 addresses:

```bash
getent ahostsv4 example.com
```

Query IPv6 addresses:

```bash
getent ahostsv6 example.com
```

Unlike a direct `dig` query, `getent` follows the system's NSS configuration.

This makes it particularly useful for checking how applications using the standard system name resolution interface may resolve a hostname.

---

### Configuring DNS on Linux

Linux systems require DNS configuration to resolve domain names into IP addresses.

DNS configuration determines which resolver services or DNS servers are used when applications request name resolution.

Depending on the Linux distribution and network configuration, DNS may be managed by:

- `/etc/resolv.conf`
- systemd-resolved
- NetworkManager
- systemd-networkd
- Netplan
- DHCP clients
- Manually configured resolver services

Understanding which component manages DNS is important because directly editing a generated configuration file may not produce persistent results.

#### Understanding /etc/resolv.conf

The `/etc/resolv.conf` file is a traditional resolver configuration file.

It commonly contains DNS server addresses and search domains.

Inspect the file:

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 192.168.1.1
nameserver 1.1.1.1
search example.local
```

Important directives include:

| Directive | Description |
|---|---|
| `nameserver` | Specifies a DNS server |
| `search` | Defines search domains |
| `domain` | Defines a default domain |
| `options` | Configures resolver behavior |

A resolver may use up to three `nameserver` entries in the traditional glibc resolver configuration.

The exact behavior can vary depending on the resolver implementation and additional local services.

#### Configuring DNS Manually Through resolv.conf

On a system where `/etc/resolv.conf` is manually managed, it can be edited directly.

Open the file:

```bash
sudo nano /etc/resolv.conf
```

Example configuration:

```text
nameserver 1.1.1.1
nameserver 8.8.8.8
search example.local
```

Save the file and test resolution:

```bash
getent hosts example.com
```

Or:

```bash
dig example.com
```

Important considerations:

- The file may be generated automatically.
- NetworkManager or systemd-resolved may overwrite it.
- Manual changes may not survive a reboot.
- Some resolver implementations support only a limited number of nameserver entries.

Direct editing is appropriate only when the file is actually managed manually.

#### Understanding systemd-resolved

`systemd-resolved` is a system service that provides DNS resolution and caching functionality.

It can manage:

- DNS server configuration.
- Per-interface DNS settings.
- DNS search domains.
- DNS caching.
- DNSSEC validation, depending on configuration.
- DNS-over-TLS, depending on configuration.

Check whether the service is running:

```bash
systemctl status systemd-resolved
```

Check its version:

```bash
systemd-resolve --version
```

On many modern distributions, the preferred command is:

```bash
resolvectl --version
```

The older `systemd-resolve` command may not be available on newer systems.

#### Inspecting DNS Configuration with resolvectl

Display global DNS configuration:

```bash
resolvectl status
```

This command displays:

- Global DNS servers.
- DNS servers assigned to interfaces.
- Search domains.
- Default-route DNS information.
- DNSSEC configuration.
- DNS-over-TLS configuration.

Inspect DNS information for a specific interface:

```bash
resolvectl status eth0
```

The actual interface name may be different.

#### Querying DNS with resolvectl

Resolve a domain through systemd-resolved:

```bash
resolvectl query example.com
```

Query a specific record type:

```bash
resolvectl query --type=AAAA example.com
```

Inspect DNS information for a hostname:

```bash
resolvectl query www.example.com
```

This is useful when checking whether systemd-resolved can successfully resolve a name.

#### Configuring DNS Servers with resolvectl

A DNS server can be assigned to a specific interface at runtime.

Example:

```bash
sudo resolvectl dns eth0 1.1.1.1 8.8.8.8
```

Assign a search domain:

```bash
sudo resolvectl domain eth0 example.local
```

Configure a DNS server for global use:

```bash
sudo resolvectl dns 1.1.1.1
```

These commands modify the runtime configuration of systemd-resolved.

The settings may be replaced when network configuration changes or the service restarts.

For persistent configuration, use the network manager responsible for the interface.

#### Flushing the systemd-resolved Cache

Clear the local DNS cache:

```bash
sudo resolvectl flush-caches
```

Display cache statistics:

```bash
resolvectl statistics
```

Cache flushing is useful when investigating stale local DNS responses.

However, it does not clear caches maintained by upstream recursive resolvers or remote DNS servers.

#### Configuring DNS with NetworkManager

NetworkManager manages network connections and can configure DNS servers for each connection.

Display available connections:

```bash
nmcli connection show
```

Inspect a connection:

```bash
nmcli connection show "Wired connection 1"
```

Display active network devices:

```bash
nmcli device status
```

Configure DNS servers:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Configure a search domain:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns-search "example.local"
```

Reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the resulting DNS configuration:

```bash
nmcli device show eth0
```

The connection name and device name must match the actual system configuration.

#### Configuring IPv6 DNS with NetworkManager

NetworkManager also supports IPv6 DNS configuration.

Example:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv6.dns "2606:4700:4700::1111 2001:4860:4860::8888"
```

Configure an IPv6 DNS search domain:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv6.dns-search "example.local"
```

Reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the configuration:

```bash
nmcli device show eth0
```

#### Understanding DNS and DHCP

DNS settings are often provided automatically through DHCP.

A DHCP server can provide DNS server addresses using DHCP option 6.

For example, a client may receive:

```text
IP Address:      192.168.1.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:      192.168.1.1
```

The client can then use the DNS server provided by the DHCP server.

Inspect NetworkManager's active DNS configuration:

```bash
nmcli device show
```

Inspect the DHCP lease information using the tools and lease-file locations available on the distribution.

If a connection uses DHCP but administrators want to provide additional DNS servers, NetworkManager can be configured to ignore automatically supplied DNS information.

Example:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.ignore-auto-dns yes
```

Then configure explicit DNS servers:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Use this configuration carefully because ignoring DHCP-provided DNS may break access to internal domain names.

#### Configuring DNS with systemd-networkd

Systems using systemd-networkd can configure DNS servers through `.network` files.

Example:

```ini
[Match]
Name=eth0

[Network]
DHCP=ipv4
DNS=1.1.1.1
DNS=8.8.8.8
Domains=example.local
```

Save the configuration under:

```text
/etc/systemd/network/
```

Restart the service:

```bash
sudo systemctl restart systemd-networkd
```

If systemd-resolved is responsible for DNS resolution, inspect the resulting configuration:

```bash
resolvectl status
```

The exact configuration depends on whether systemd-resolved is integrated into the network setup.

#### Configuring DNS with Netplan

Netplan allows DNS configuration through YAML files.

Example:

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
        search:
          - example.local
```

Validate the configuration:

```bash
sudo netplan generate
```

Apply it:

```bash
sudo netplan apply
```

For remote systems, `netplan try` can be safer because it provides an opportunity to confirm the configuration.

The DNS settings are applied through the configured backend, such as NetworkManager or systemd-networkd.

#### Understanding DNS Configuration Priority

DNS configuration may come from several sources.

For example:

```text
Static Network Configuration
          |
          v
NetworkManager / systemd-networkd
          |
          v
systemd-resolved
          |
          v
/etc/resolv.conf
          |
          v
Applications
```

This is a simplified representation; actual integration varies by distribution.

Important points:

- `/etc/resolv.conf` may be a symbolic link.
- NetworkManager may manage DNS settings.
- systemd-resolved may provide a local stub resolver.
- DHCP may supply DNS servers.
- VPN software may install DNS settings and search domains.
- Applications may use custom DNS resolvers.

Inspect the file type:

```bash
ls -l /etc/resolv.conf
```

Check its contents:

```bash
cat /etc/resolv.conf
```

Inspect the system resolver configuration:

```bash
resolvectl status
```

Identify the active network management service:

```bash
systemctl status NetworkManager
systemctl status systemd-networkd
systemctl status systemd-resolved
```

Not every Linux system uses all three services.

#### Understanding the Local DNS Stub Resolver

A stub resolver is a local component that forwards DNS queries to an upstream resolver.

On many systems using systemd-resolved, the local stub listener uses:

```text
127.0.0.53
```

The `/etc/resolv.conf` file may contain:

```text
nameserver 127.0.0.53
```

This means applications send DNS queries to the local resolver service rather than directly to an external DNS server.

The local service then forwards queries according to its configured DNS servers and routing domains.

Check whether the local DNS listener is available:

```bash
resolvectl status
```

Inspect the listening socket:

```bash
sudo ss -luntp | grep ':53'
```

The exact listening addresses depend on the resolver configuration.

#### Configuring DNS Manually on a Server

A server may require static DNS configuration rather than automatically obtaining DNS settings through DHCP.

For a system using NetworkManager, an example configuration is:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses "192.168.1.10/24" \
  ipv4.gateway "192.168.1.1" \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Verify the result:

```bash
ip addr show
ip route show
resolvectl status
```

This example assumes that the connection should use a static IPv4 address.

For production servers, DNS servers should be selected according to network architecture and security requirements.

Internal servers may need internal DNS resolvers to access private domain names.

#### Understanding DNS Search Domains

A DNS search domain allows applications to resolve short hostnames using configured domain suffixes.

Example:

```text
search example.local
```

An application requesting:

```text
server01
```

may also attempt to resolve:

```text
server01.example.local
```

Search domains are useful in private networks and enterprise environments.

However, multiple search domains can increase the number of DNS queries generated for short names.

The `ndots` resolver option also affects when search domains are attempted.

For example:

```text
options ndots:2
```

This changes the number of dots required before a name is initially treated as fully qualified.

Search behavior should be configured carefully, especially when resolving names across VPNs or multiple internal domains.

#### Understanding DNS and VPN Connections

VPN software may install DNS servers and search domains when a tunnel becomes active.

For example:

```text
VPN DNS Server: 10.10.10.53
Search Domain:  internal.example.com
```

This allows VPN users to resolve private internal names.

Split DNS configuration may route queries for specific domains to the VPN DNS server while sending other queries to the normal resolver.

Inspect the result:

```bash
resolvectl status
```

When troubleshooting VPN DNS problems, check:

- Whether the VPN DNS server is reachable.
- Whether the expected search domain is configured.
- Whether DNS queries are routed through the correct interface.
- Whether VPN routing and firewall rules permit DNS traffic.

---

### Troubleshooting DNS Issues

DNS problems can prevent applications from accessing websites, servers, APIs, email services, and other network resources.

A system may have working network connectivity but still be unable to resolve domain names.

Effective DNS troubleshooting requires separating DNS problems from routing, firewall, application, and server availability problems.

Linux provides several tools for investigating DNS configuration, testing DNS servers, inspecting DNS records, and monitoring DNS traffic.

#### Understanding Common DNS Problems

Common DNS issues include:

- Incorrect DNS server addresses.
- Unreachable DNS servers.
- Incorrect DNS records.
- Expired or stale cached responses.
- DNS server timeouts.
- Incorrect search domains.
- Misconfigured `/etc/resolv.conf`.
- Problems with systemd-resolved.
- NetworkManager configuration errors.
- Firewall rules blocking DNS traffic.
- Incorrect DNS delegation.
- Missing reverse DNS records.
- DNSSEC validation failures.
- VPN-related DNS configuration problems.

Identifying the source of the problem is more important than immediately changing DNS server addresses.

#### Step 1: Check Network Connectivity

Before investigating DNS, verify that the system has a working network connection.

Check network interfaces:

```bash
ip link show
```

Check assigned IP addresses:

```bash
ip addr show
```

Inspect the routing table:

```bash
ip route show
```

Test connectivity to the default gateway:

```bash
ping -c 4 192.168.1.1
```

Test connectivity to an external IP address:

```bash
ping -c 4 1.1.1.1
```

If the system cannot reach external IP addresses, the problem may involve routing, connectivity, firewall rules, or the upstream network rather than DNS.

Remember that ICMP traffic can be blocked even when other network services are available.

#### Step 2: Check DNS Configuration

Inspect the resolver configuration:

```bash
cat /etc/resolv.conf
```

Inspect systemd-resolved configuration:

```bash
resolvectl status
```

Inspect NetworkManager DNS information:

```bash
nmcli device show
```

Look for:

- Incorrect DNS server addresses.
- Missing nameserver entries.
- Unexpected search domains.
- Incorrect interface-specific DNS settings.
- Local stub resolver addresses without a functioning resolver service.

Also inspect the NSS configuration:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

This helps determine whether local files, DNS, or other name services are involved.

#### Step 3: Test DNS Resolution

Use `getent` to test system name resolution:

```bash
getent hosts example.com
```

Use `dig` to query DNS:

```bash
dig example.com
```

Use `nslookup`:

```bash
nslookup example.com
```

Use `host`:

```bash
host example.com
```

If `dig` succeeds but `getent` fails, investigate the system's NSS configuration, local resolver integration, or application resolution path.

If all tools fail, the DNS server or network configuration may be incorrect.

#### Step 4: Test a Specific DNS Server

A system may be configured with an unreachable or malfunctioning DNS server.

Query a known public resolver directly:

```bash
dig @1.1.1.1 example.com
```

Test Google Public DNS:

```bash
dig @8.8.8.8 example.com
```

Compare the results with the system's default resolver:

```bash
dig example.com
```

Interpretation:

- If direct queries succeed but the default query fails, investigate the configured resolver.
- If both fail, investigate connectivity, firewall rules, upstream restrictions, or the target domain.
- If one resolver works and another fails, compare their responses and reachability.

Public resolvers are examples, not universal recommendations.

Private networks may require internal DNS servers for local domain resolution.

#### Step 5: Check DNS Server Reachability

Traditional DNS normally uses UDP port 53 and may also use TCP port 53.

Check whether a DNS server is reachable over UDP:

```bash
nc -vzu 1.1.1.1 53
```

Test TCP port 53:

```bash
nc -vz 1.1.1.1 53
```

A successful UDP check does not always prove that DNS queries are functioning correctly.

A DNS query using `dig` provides a more meaningful test:

```bash
dig @1.1.1.1 example.com
```

Some networks restrict external DNS traffic and require clients to use a designated internal resolver.

#### Step 6: Inspect DNS Query Details with dig

The `dig` command provides detailed information about DNS responses.

Example:

```bash
dig example.com
```

Important output sections include:

**HEADER**

Contains the query status and response flags.

**QUESTION SECTION**

Shows the requested domain and record type.

**ANSWER SECTION**

Contains returned DNS records.

**AUTHORITY SECTION**

May contain authoritative information or referrals.

**ADDITIONAL SECTION**

May contain additional useful records.

**Query Time**

Shows how long the query took.

**SERVER**

Identifies the DNS server that responded.

**WHEN**

Displays the query timestamp.

**MSG SIZE**

Shows the DNS message size.

For a shorter output:

```bash
dig +noall +answer example.com
```

For additional debugging information:

```bash
dig +stats example.com
```

#### Step 7: Understand Common DNS Response Codes

DNS response codes help identify the type of failure.

Example:

```bash
dig nonexistent-domain.example A
```

Common responses include:

**NOERROR**

The query completed without a DNS error.

However, the requested record may still be absent.

**NXDOMAIN**

The queried domain name does not exist according to the responding DNS server.

Possible causes:

- Incorrect domain spelling.
- Missing DNS zone.
- Incorrect delegation.
- A genuinely nonexistent domain.

**SERVFAIL**

The server failed to complete the query.

Possible causes:

- DNSSEC validation failure.
- Upstream DNS problems.
- Authoritative server failures.
- Resolver configuration problems.
- DNS server software errors.

**REFUSED**

The DNS server refused to answer the request.

Possible causes:

- Access restrictions.
- Query policy.
- Recursion disabled for the client.
- Firewall or DNS server security configuration.

**FORMERR**

The DNS server could not process the query because its format was invalid or unsupported.

Always investigate the response code before changing resolver configuration.

#### Step 8: Troubleshoot DNS Timeouts

A DNS timeout occurs when a client does not receive a response within the expected time.

Possible causes include:

- DNS server unavailable.
- Network packet loss.
- Firewall filtering.
- Incorrect routes.
- UDP port 53 blocked.
- TCP fallback blocked.
- Overloaded resolver.
- Incorrect DNS server address.

Test the server:

```bash
dig @1.1.1.1 example.com
```

Set a query timeout:

```bash
dig +time=3 +tries=2 @1.1.1.1 example.com
```

The options control how long `dig` waits and how many attempts it makes.

Inspect network connectivity:

```bash
ip route get 1.1.1.1
```

Check DNS traffic:

```bash
sudo tcpdump -ni any port 53
```

This helps identify whether queries leave the system and whether responses return.

#### Step 9: Troubleshoot Incorrect DNS Records

A domain may resolve successfully but return an incorrect address.

Query its A record:

```bash
dig example.com A
```

Query its AAAA record:

```bash
dig example.com AAAA
```

Query its MX records:

```bash
dig example.com MX
```

Query its authoritative name servers:

```bash
dig example.com NS
```

Query the SOA record:

```bash
dig example.com SOA
```

Compare responses from different resolvers:

```bash
dig @1.1.1.1 example.com A
dig @8.8.8.8 example.com A
```

If the answers differ, possible explanations include:

- Different cache states.
- DNS changes not yet reflected in all resolvers.
- Split-horizon DNS.
- Different authoritative data.
- DNS load balancing.
- Geo-aware DNS responses.

Different answers are not necessarily evidence of a DNS failure.

#### Step 10: Check DNS Delegation

Incorrect DNS delegation can prevent resolvers from locating authoritative servers.

Inspect NS records:

```bash
dig example.com NS
```

Trace the DNS hierarchy:

```bash
dig +trace example.com
```

Check the SOA record:

```bash
dig example.com SOA
```

Look for:

- Incorrect name server entries.
- Missing authoritative servers.
- Delegation mismatches.
- Unreachable authoritative servers.
- Missing glue records where required.
- Incorrect zone configuration.

A zone may be correctly configured on its authoritative server but still be unreachable if the parent zone delegates to the wrong servers.

#### Step 11: Check DNSSEC Problems

DNSSEC validation failures can cause resolvers to return SERVFAIL even when ordinary DNS records appear to be configured correctly.

Query DNSKEY records:

```bash
dig example.com DNSKEY
```

Query DS records:

```bash
dig example.com DS
```

Check DNSSEC validation status using:

```bash
dig +dnssec example.com
```

The `+dnssec` option requests DNSSEC-related data.

It does not by itself guarantee that the answer has been validated.

If the system uses systemd-resolved, inspect its DNSSEC configuration:

```bash
resolvectl status
```

A DNSSEC validation failure may be caused by:

- Incorrect DS records.
- Invalid signatures.
- Expired signatures.
- Incorrect DNSKEY records.
- Incorrect system time.
- Broken DNS delegation.

Disabling DNSSEC validation is not a good first troubleshooting step.

Investigate the DNSSEC chain and authoritative records instead.

#### Step 12: Troubleshoot systemd-resolved

Check the service status:

```bash
systemctl status systemd-resolved
```

Check recent logs:

```bash
journalctl -u systemd-resolved -n 50
```

Follow logs in real time:

```bash
journalctl -u systemd-resolved -f
```

Inspect DNS configuration:

```bash
resolvectl status
```

Query a domain:

```bash
resolvectl query example.com
```

Flush the local DNS cache:

```bash
sudo resolvectl flush-caches
```

Restart the service if necessary:

```bash
sudo systemctl restart systemd-resolved
```

Restarting the service can temporarily affect DNS resolution.

Do not restart it blindly on production systems without understanding how DNS is managed.

#### Step 13: Troubleshoot NetworkManager DNS

Inspect NetworkManager:

```bash
systemctl status NetworkManager
```

List connections:

```bash
nmcli connection show
```

Inspect active devices:

```bash
nmcli device status
```

Display DNS information:

```bash
nmcli device show
```

Inspect a specific connection:

```bash
nmcli connection show "Wired connection 1"
```

Check DNS-related connection properties:

```bash
nmcli -f ipv4.dns,ipv4.dns-search,ipv4.ignore-auto-dns \
  connection show "Wired connection 1"
```

If the configuration is incorrect, modify the connection profile rather than editing a generated `/etc/resolv.conf` file.

#### Step 14: Flush DNS Caches

DNS caching can cause an old address to continue appearing after a DNS change.

The appropriate cache-clearing method depends on the system.

For systemd-resolved:

```bash
sudo resolvectl flush-caches
```

For an `nscd` service:

```bash
sudo systemctl restart nscd
```

For dnsmasq:

```bash
sudo systemctl restart dnsmasq
```

Not every Linux system runs a local DNS cache.

Applications and upstream resolvers may also maintain their own caches.

Flushing a local cache does not clear remote resolver caches.

#### Step 15: Inspect DNS Traffic with tcpdump

`tcpdump` can capture DNS traffic for detailed analysis.

Capture traditional DNS traffic:

```bash
sudo tcpdump -ni any port 53
```

Capture only UDP DNS:

```bash
sudo tcpdump -ni any udp port 53
```

Capture only TCP DNS:

```bash
sudo tcpdump -ni any tcp port 53
```

Capture traffic involving a specific DNS server:

```bash
sudo tcpdump -ni any host 1.1.1.1 and port 53
```

Capture and save packets to a file:

```bash
sudo tcpdump -ni any port 53 -w dns-traffic.pcap
```

Read the captured file:

```bash
tcpdump -r dns-traffic.pcap
```

Packet captures can reveal:

- Whether queries are being transmitted.
- Which DNS server receives them.
- Whether responses return.
- DNS response codes.
- Query timing.
- Retransmissions.
- Unexpected DNS traffic.

Traditional port 53 filters do not capture all encrypted DNS traffic.

DoH, DoT, and DoQ require different identification and inspection methods.

#### Step 16: Troubleshoot DNS Search Domain Problems

A hostname may resolve correctly when fully qualified but fail when using a short name.

For example:

```bash
getent hosts server01.example.local
```

may succeed while:

```bash
getent hosts server01
```

fails.

Inspect search domains:

```bash
cat /etc/resolv.conf
```

If systemd-resolved is used:

```bash
resolvectl status
```

If NetworkManager is used:

```bash
nmcli device show
```

Check whether the correct search domain is configured.

Also inspect:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

A missing search domain or incorrect NSS configuration may explain the difference.

#### Step 17: Troubleshoot Reverse DNS

If an IP address does not resolve to a hostname, check its PTR record.

Example:

```bash
dig -x 8.8.8.8
```

Or:

```bash
host 8.8.8.8
```

If no PTR record exists, reverse resolution may fail even when forward resolution works.

Reverse DNS records are usually managed by the organization or provider responsible for the relevant IP address range.

For example, a cloud provider may require administrators to configure reverse DNS through its control panel.

#### Step 18: Use a Structured DNS Troubleshooting Workflow

A consistent workflow helps identify DNS problems more efficiently.

**1. Verify Network Configuration**

```bash
ip addr show
ip route show
```

**2. Verify DNS Configuration**

```bash
cat /etc/resolv.conf
resolvectl status
```

**3. Test System Name Resolution**

```bash
getent hosts example.com
```

**4. Test DNS Directly**

```bash
dig example.com
```

**5. Test an Alternative Resolver**

```bash
dig @1.1.1.1 example.com
```

**6. Inspect Specific DNS Records**

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
```

**7. Trace the DNS Hierarchy**

```bash
dig +trace example.com
```

**8. Inspect DNS Logs**

```bash
journalctl -u systemd-resolved -n 50
```

**9. Capture DNS Traffic if Necessary**

```bash
sudo tcpdump -ni any port 53
```

**10. Correct the Actual Problem**

Depending on the findings, fix:

- Resolver configuration.
- DNS server availability.
- Network connectivity.
- Firewall rules.
- DNS records.
- DNS delegation.
- DNSSEC configuration.
- Local resolver services.

After making changes, test resolution again.

#### DNS Troubleshooting Command Reference

| Command | Purpose |
|---|---|
| `cat /etc/resolv.conf` | Inspect resolver configuration |
| `getent hosts example.com` | Test system name resolution |
| `dig example.com` | Perform DNS lookup |
| `dig +trace example.com` | Trace DNS delegation |
| `dig @1.1.1.1 example.com` | Query a specific resolver |
| `nslookup example.com` | Perform DNS lookup |
| `host example.com` | Perform a simple DNS query |
| `resolvectl status` | Inspect systemd-resolved configuration |
| `resolvectl query example.com` | Query through systemd-resolved |
| `resolvectl flush-caches` | Clear systemd-resolved cache |
| `nmcli device show` | Inspect NetworkManager DNS information |
| `journalctl -u systemd-resolved` | Inspect resolver logs |
| `tcpdump -ni any port 53` | Capture traditional DNS traffic |
| `ss -luntp` | Inspect listening sockets |

#### Best Practices for DNS Administration

- Use reliable DNS resolvers.
- Configure redundant DNS servers where appropriate.
- Keep DNS records accurate and consistent.
- Understand the difference between authoritative and recursive DNS.
- Use appropriate TTL values.
- Configure internal and external DNS separately when necessary.
- Protect DNS infrastructure against unauthorized changes.
- Use DNSSEC where appropriate.
- Consider encrypted DNS when the network design requires it.
- Monitor DNS server availability and response times.
- Avoid changing `/etc/resolv.conf` when another service manages it.
- Verify both forward and reverse DNS when operating servers.
- Keep internal DNS dependencies documented.
- Test DNS configuration after network changes.
- Investigate the actual failure before changing resolvers.

#### Additional Resources

- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2308 — Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308)
- [RFC 4033 — DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 7858 — DNS over TLS](https://www.rfc-editor.org/rfc/rfc7858)
- [RFC 8484 — DNS Queries over HTTPS](https://www.rfc-editor.org/rfc/rfc8484)
- [RFC 9250 — DNS over Dedicated QUIC Connections](https://www.rfc-editor.org/rfc/rfc9250)
- [BIND Documentation](https://bind9.readthedocs.io/)
- [systemd-resolved Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
- [Linux resolv.conf Manual](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
- [Linux NSSwitch Configuration Manual](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html)
- [DNS-OARC](https://www.dns-oarc.net/)

---


## Netfilter and Firewall Management

A firewall is a fundamental component of Linux network security. It controls incoming, outgoing, and forwarded network traffic based on predefined rules. By filtering packets, a firewall helps protect systems from unauthorized access, limits network exposure, and enforces security policies.

Linux provides a powerful packet-filtering framework called **Netfilter**. Several tools interact with this framework, including `iptables`, `nftables`, `UFW`, and `firewalld`.

Understanding how these components work is essential for configuring network security, controlling access to services, and troubleshooting connectivity problems.

### Understanding Netfilter

**Netfilter** is a framework built into the Linux kernel that provides packet filtering, network address translation (NAT), packet mangling, and connection tracking capabilities.

It allows the Linux kernel to inspect and process network packets as they enter, pass through, or leave the system.

Unlike a traditional standalone firewall application, Netfilter operates inside the kernel. User-space tools such as `iptables` and `nftables` communicate with it to configure packet-processing rules.

#### Main Netfilter Capabilities

Netfilter provides several important networking capabilities:

| Capability | Description |
|---|---|
| Packet Filtering | Allows or blocks packets based on configured rules. |
| Connection Tracking | Tracks the state of network connections. |
| Network Address Translation (NAT) | Translates source or destination IP addresses and ports. |
| Packet Mangling | Modifies selected packet fields. |
| Port Forwarding | Redirects incoming traffic to another address or port. |
| Packet Redirection | Changes how packets are delivered locally. |

#### Understanding Netfilter Hooks

Netfilter uses specific points, called **hooks**, in the Linux networking stack to inspect and process packets.

The main IPv4 and IPv6 hooks are:

| Hook | Description |
|---|---|
| `PREROUTING` | Processes incoming packets before the routing decision. |
| `INPUT` | Processes packets destined for the local system. |
| `FORWARD` | Processes packets routed through the system. |
| `OUTPUT` | Processes packets generated by the local system. |
| `POSTROUTING` | Processes packets after the routing decision, before they leave the system. |

These hooks allow Netfilter to apply different rules depending on where a packet is traveling.

For example:

- Incoming SSH traffic destined for the local machine passes through `INPUT`.
- Traffic forwarded from one network interface to another passes through `FORWARD`.
- A locally generated DNS request passes through `OUTPUT`.
- Incoming packets may be modified or translated at `PREROUTING`.
- Outgoing packets may undergo source NAT at `POSTROUTING`.

#### Understanding Packet Flow

The following simplified diagrams show how packets move through the Netfilter hooks.

**Incoming traffic:**

```text
Network
   |
   v
PREROUTING
   |
   v
Routing Decision
   |
   +----------------------+
   |                      |
   v                      v
Local Destination     Forwarded Traffic
   |                      |
   v                      v
INPUT                  FORWARD
   |                      |
   v                      v
Local Process         POSTROUTING
                          |
                          v
                       Network
```

**Outgoing traffic:**

```text
Local Process
   |
   v
OUTPUT
   |
   v
Routing Decision
   |
   v
POSTROUTING
   |
   v
Network
```

These diagrams represent the general packet-processing paths. NAT, connection tracking, and other kernel operations can influence the exact processing sequence.

#### Understanding Netfilter Tables

Netfilter rules are organized into tables according to their purpose.

Traditional `iptables` uses several tables:

| Table | Purpose |
|---|---|
| `filter` | Controls whether packets are accepted or dropped. |
| `nat` | Performs network address translation. |
| `mangle` | Modifies packet headers and related packet information. |
| `raw` | Configures exceptions to connection tracking and handles raw packet processing. |
| `security` | Supports security-related packet processing, including integration with Linux Security Modules. |

The `filter` table is commonly used for firewall rules.

The `nat` table is typically used for address translation and port forwarding.

The `mangle` table can modify packet fields such as Type of Service (ToS) or packet marks.

The `raw` table is processed before connection tracking and can be used to exclude selected traffic from connection tracking.

#### Understanding Connection Tracking

**Connection tracking**, commonly called `conntrack`, allows Linux to keep track of network connections.

Instead of examining every packet independently, the kernel maintains information about connections and their states.

Common connection states include:

| State | Description |
|---|---|
| `NEW` | A packet is starting a new connection or is the first packet seen for a connection. |
| `ESTABLISHED` | The packet belongs to a connection that has already exchanged traffic. |
| `RELATED` | The packet belongs to a new connection associated with an existing connection. |
| `INVALID` | The packet does not match a valid tracked connection. |
| `UNTRACKED` | The packet has been explicitly excluded from connection tracking. |

For example, when a client establishes a TCP connection to a web server, Netfilter tracks the connection. Subsequent packets can be recognized as part of the established connection.

You can inspect connection-tracking entries with:

```bash
sudo conntrack -L
```

To display connection-tracking statistics:

```bash
sudo conntrack -S
```

To monitor connection events in real time:

```bash
sudo conntrack -E
```

The `conntrack` utility may need to be installed separately.

#### Understanding Stateful and Stateless Firewalls

A **stateless firewall** evaluates each packet independently using its configured rules.

A **stateful firewall** tracks connections and uses connection state information when making filtering decisions.

For example, a stateful firewall can allow incoming response traffic belonging to an established outgoing connection without requiring a separate rule for every possible response packet.

Connection tracking makes stateful filtering possible in Linux.

**Key distinction:**

- Stateless filtering evaluates packet attributes without maintaining connection state.
- Stateful filtering considers the relationship between packets belonging to a connection.

### Understanding iptables

`iptables` is a user-space command-line utility used to configure packet-filtering and NAT rules through the Netfilter framework.

It allows administrators to define policies for incoming, outgoing, and forwarded network traffic.

Although `nftables` is the modern Linux packet-filtering framework, `iptables` remains widely encountered in existing systems, scripts, documentation, and compatibility environments.

#### Understanding iptables Structure

The traditional `iptables` rule hierarchy consists of:

1. **Tables:** Organize rules according to their purpose.
2. **Chains:** Define packet-processing locations.
3. **Rules:** Specify conditions and actions.
4. **Targets:** Define what happens when a rule matches.

For example:

```bash
sudo iptables -t filter -A INPUT -p tcp --dport 22 -j ACCEPT
```

This command:

- Uses the `filter` table.
- Appends a rule to the `INPUT` chain.
- Matches TCP packets.
- Checks whether the destination port is `22`.
- Accepts matching packets.

#### Understanding Built-in Chains

The `filter` table contains three primary built-in chains:

| Chain | Description |
|---|---|
| `INPUT` | Filters packets destined for the local system. |
| `OUTPUT` | Filters packets generated by the local system. |
| `FORWARD` | Filters packets routed through the system. |

Other tables contain additional chains.

For example, the `nat` table commonly uses:

- `PREROUTING`
- `INPUT`
- `OUTPUT`
- `POSTROUTING`

The available chains depend on the table and the packet-processing path.

#### Understanding iptables Commands

The general command structure is:

```bash
sudo iptables [options] chain [rule specification] -j target
```

Common command options include:

| Option | Description |
|---|---|
| `-t` | Selects a table. |
| `-A` | Appends a rule to a chain. |
| `-I` | Inserts a rule at a specified position. |
| `-D` | Deletes a rule. |
| `-R` | Replaces an existing rule. |
| `-L` | Lists rules. |
| `-F` | Flushes rules from a chain or table. |
| `-P` | Sets the default policy of a built-in chain. |
| `-N` | Creates a custom chain. |
| `-X` | Deletes an empty custom chain. |
| `-C` | Checks whether a rule exists. |
| `-v` | Displays detailed information. |
| `-n` | Displays numeric addresses and ports. |
| `--line-numbers` | Displays rule numbers. |

#### Listing Existing Rules

To display rules in the `filter` table:

```bash
sudo iptables -L
```

To display rules with numeric addresses and additional details:

```bash
sudo iptables -L -n -v
```

To display rules from a specific chain:

```bash
sudo iptables -L INPUT -n -v
```

To display rule numbers:

```bash
sudo iptables -L INPUT --line-numbers
```

To inspect the complete rule configuration in command format:

```bash
sudo iptables -S
```

To inspect NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

#### Understanding Default Policies

Each built-in chain can have a default policy.

Common policies include:

- `ACCEPT`: Allows packets that do not match another rule.
- `DROP`: Silently discards packets.
- `REJECT`: Rejects packets and may send an error response.

To inspect current policies:

```bash
sudo iptables -L
```

To set the default policy of the `INPUT` chain to `DROP`:

```bash
sudo iptables -P INPUT DROP
```

To allow outgoing traffic by default:

```bash
sudo iptables -P OUTPUT ACCEPT
```

To allow forwarded traffic by default:

```bash
sudo iptables -P FORWARD DROP
```

**Important:** Setting the `INPUT` policy to `DROP` without first allowing required traffic can disconnect remote administrators, including SSH users.

Before changing a default policy, create and test the necessary allow rules. Keep an existing administrative session open and have an alternative recovery method available.

#### Creating Basic iptables Rules

**Allowing SSH connections:**

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

**Allowing HTTP traffic:**

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
```

**Allowing HTTPS traffic:**

```bash
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

**Allowing traffic on a specific interface:**

```bash
sudo iptables -A INPUT -i eth0 -p tcp --dport 22 -j ACCEPT
```

**Allowing traffic from a specific IP address:**

```bash
sudo iptables -A INPUT -s 192.168.1.100 -j ACCEPT
```

**Blocking traffic from a specific IP address:**

```bash
sudo iptables -A INPUT -s 192.168.1.200 -j DROP
```

**Allowing loopback traffic:**

```bash
sudo iptables -A INPUT -i lo -j ACCEPT
```

#### Understanding Connection-State Rules

A common firewall configuration allows established connections and permits new connections only to selected services.

For example:

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

This rule allows packets associated with established or related connections.

To allow new SSH connections:

```bash
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
```

To allow new HTTP and HTTPS connections:

```bash
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j ACCEPT
```

A basic IPv4 filtering configuration could look like this:

```bash
# Allow loopback traffic
sudo iptables -A INPUT -i lo -j ACCEPT

# Allow established and related connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT

# Allow HTTP and HTTPS
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j ACCEPT

# Set default policies
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
```

The rules should be added before changing the default `INPUT` policy.

This is only a basic example. Production systems may also need ICMP rules, IPv6 rules, service-specific access, monitoring, and additional security policies.

#### Deleting and Modifying Rules

To delete a specific rule by its exact specification:

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j ACCEPT
```

To delete a rule using its line number:

```bash
sudo iptables -D INPUT 2
```

To remove all rules from the `INPUT` chain:

```bash
sudo iptables -F INPUT
```

To flush all rules from the default `filter` table:

```bash
sudo iptables -F
```

To delete all user-defined chains:

```bash
sudo iptables -X
```

**Warning:** Flushing rules can remove important security protections. It does not automatically change the default policies.

Always inspect the configuration before removing rules.

#### Understanding NAT with iptables

Network Address Translation changes packet addresses or ports as traffic passes through the system.

The `nat` table is commonly used for source NAT, destination NAT, and port forwarding.

**Source NAT (SNAT):**

SNAT changes the source IP address of outgoing packets to a specified address.

```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 203.0.113.10
```

**Masquerading:**

Masquerading is a form of source NAT that automatically uses the outgoing interface's address.

```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

It is commonly used when the external IP address is dynamic.

**Destination NAT (DNAT):**

DNAT changes the destination address of incoming packets.

For example, redirect incoming TCP traffic on port `8080` to an internal server:

```bash
sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80
```

To allow the forwarded traffic:

```bash
sudo iptables -A FORWARD -p tcp -d 192.168.1.10 --dport 80 -m conntrack --ctstate NEW,ESTABLISHED,RELATED -j ACCEPT
```

The return traffic must also be permitted. A suitable established-connection rule is commonly used:

```bash
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

The system must also have IP forwarding enabled.

#### Saving and Restoring iptables Rules

Traditional `iptables` rules are generally stored in kernel memory and may disappear after a reboot.

To save the current IPv4 rules to a file:

```bash
sudo iptables-save > /etc/iptables/rules.v4
```

To restore rules from a file:

```bash
sudo iptables-restore < /etc/iptables/rules.v4
```

The exact persistence method depends on the distribution.

On Debian-based systems, the `iptables-persistent` package can help load saved rules automatically:

```bash
sudo apt install iptables-persistent
```

On other distributions, administrators may use systemd services or distribution-specific firewall management tools.

IPv6 rules are managed separately using `ip6tables` in traditional environments.

**Note:** Modern `iptables` installations may use the `iptables-nft` compatibility backend. The commands can look like traditional iptables commands while the rules are implemented through the nftables infrastructure.

### Understanding nftables

`nftables` is the modern Linux packet-filtering framework designed to replace the traditional iptables, ip6tables, arptables, and ebtables rule-management interfaces.

It provides a unified framework for managing IPv4, IPv6, and other supported protocol families.

The primary command-line utility is:

```bash
nft
```

Unlike traditional iptables, nftables provides a more flexible rule language, improved rule management, and a unified approach to packet filtering.

#### Understanding nftables Architecture

The nftables architecture consists of several components:

1. **Tables:** Organize firewall rules.
2. **Chains:** Define where packets are processed.
3. **Rules:** Contain packet-matching conditions and actions.
4. **Sets:** Store collections of values that can be matched efficiently.
5. **Maps:** Associate keys with values.
6. **Expressions:** Define conditions and operations performed on packets.

A table can contain multiple chains, and each chain can contain multiple rules.

#### Understanding nftables Families

Nftables supports several address families:

| Family | Description |
|---|---|
| `ip` | IPv4 packet filtering. |
| `ip6` | IPv6 packet filtering. |
| `inet` | Combined IPv4 and IPv6 filtering. |
| `arp` | ARP packet filtering. |
| `bridge` | Ethernet bridge packet filtering. |
| `netdev` | Filtering at the network device ingress or egress path. |

The `inet` family is particularly useful because it allows IPv4 and IPv6 rules to be managed together.

#### Understanding nftables Chains

Nftables supports different chain types.

Common base chain types include:

| Chain Type | Description |
|---|---|
| `filter` | Filters packets. |
| `nat` | Performs network address translation. |
| `route` | Allows routing-related processing for locally generated packets. |

Base chains are attached to Netfilter hooks.

For example:

```bash
table inet filter {
    chain input {
        type filter hook input priority 0;
        policy drop;
    }
}
```

This creates an `inet` table with an input chain attached to the `INPUT` hook.

The chain uses a default policy of `drop`.

#### Inspecting nftables Rules

To display the complete ruleset:

```bash
sudo nft list ruleset
```

To list all tables:

```bash
sudo nft list tables
```

To list chains in a table:

```bash
sudo nft list chains
```

To display a specific table:

```bash
sudo nft list table inet filter
```

To inspect rules with handles:

```bash
sudo nft -a list ruleset
```

Handles are identifiers that can be used when deleting specific rules.

#### Creating an nftables Table and Chain

Create an IPv4 and IPv6 table:

```bash
sudo nft add table inet filter
```

Create an input chain:

```bash
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
```

Create an output chain:

```bash
sudo nft add chain inet filter output '{ type filter hook output priority 0; policy accept; }'
```

Create a forwarding chain:

```bash
sudo nft add chain inet filter forward '{ type filter hook forward priority 0; policy drop; }'
```

These commands create the basic firewall structure.

A chain created without a hook is a regular chain. It can be reached from another chain through a jump or goto statement, but it does not independently process packets at a Netfilter hook.

#### Adding nftables Rules

**Allowing loopback traffic:**

```bash
sudo nft add rule inet filter input iifname "lo" accept
```

**Allowing established and related connections:**

```bash
sudo nft add rule inet filter input ct state established,related accept
```

**Allowing SSH connections:**

```bash
sudo nft add rule inet filter input tcp dport 22 ct state new accept
```

**Allowing HTTP and HTTPS:**

```bash
sudo nft add rule inet filter input tcp dport '{ 80, 443 }' accept
```

**Allowing ICMP traffic:**

```bash
sudo nft add rule inet filter input ip protocol icmp accept
```

**Allowing IPv6 ICMP traffic:**

```bash
sudo nft add rule inet filter input meta l4proto ipv6-icmp accept
```

IPv6 ICMP is important for functions such as Neighbor Discovery and Path MTU Discovery. Avoid blocking it indiscriminately.

**Blocking traffic from a specific IPv4 address:**

```bash
sudo nft add rule inet filter input ip saddr 192.168.1.200 drop
```

**Allowing traffic on a specific interface:**

```bash
sudo nft add rule inet filter input iifname "eth0" tcp dport 22 accept
```

#### Understanding nftables Rule Ordering

Nftables evaluates rules in order.

When a rule matches and contains a verdict such as `accept` or `drop`, packet processing is affected according to that verdict.

For example:

```bash
sudo nft add rule inet filter input ip saddr 192.168.1.200 drop
sudo nft add rule inet filter input tcp dport 22 accept
```

The first rule drops packets from the specified address before they can reach the SSH acceptance rule.

This is why rule order is important when designing firewall policies.

#### Managing nftables Rules

To insert a rule at the beginning of a chain:

```bash
sudo nft insert rule inet filter input tcp dport 443 accept
```

To delete a rule using its handle:

```bash
sudo nft -a list chain inet filter input
```

Then:

```bash
sudo nft delete rule inet filter input handle 5
```

Replace `5` with the actual handle displayed on your system.

To flush all rules from a chain:

```bash
sudo nft flush chain inet filter input
```

To delete a chain:

```bash
sudo nft delete chain inet filter input
```

To delete a table:

```bash
sudo nft delete table inet filter
```

Deleting a table removes its chains, sets, maps, and rules.

#### Creating a Basic nftables Firewall

The following is an example of a basic firewall configuration for a system that accepts SSH, HTTP, and HTTPS connections.

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {

    chain input {
        type filter hook input priority 0;
        policy drop;

        # Allow loopback traffic
        iifname "lo" accept

        # Allow established and related connections
        ct state established,related accept

        # Drop invalid packets
        ct state invalid drop

        # Allow SSH
        tcp dport 22 ct state new accept

        # Allow HTTP and HTTPS
        tcp dport { 80, 443 } accept

        # Allow essential ICMP and ICMPv6 traffic
        ip protocol icmp accept
        meta l4proto ipv6-icmp accept
    }

    chain forward {
        type filter hook forward priority 0;
        policy drop;
    }

    chain output {
        type filter hook output priority 0;
        policy accept;
    }
}
```

Save the configuration as:

```text
/etc/nftables.conf
```

Check the syntax before applying it:

```bash
sudo nft -c -f /etc/nftables.conf
```

Load the configuration:

```bash
sudo nft -f /etc/nftables.conf
```

Enable the nftables service if provided by your distribution:

```bash
sudo systemctl enable --now nftables
```

Service names and configuration paths can vary between distributions.

**Important:** The example uses `flush ruleset`, which removes the existing nftables ruleset before loading the new configuration. Do not apply it blindly on a production system or a remote machine. Review existing rules and prepare a recovery plan first.

#### Understanding nftables Sets

Sets allow multiple values to be grouped together and referenced by firewall rules.

For example, create a set of trusted IPv4 addresses:

```bash
sudo nft add set inet filter trusted_hosts '{ type ipv4_addr; }'
```

Add addresses to the set:

```bash
sudo nft add element inet filter trusted_hosts '{ 192.168.1.10, 192.168.1.20 }'
```

Allow traffic from addresses in the set:

```bash
sudo nft add rule inet filter input ip saddr @trusted_hosts accept
```

Sets are useful when managing large numbers of addresses or ports.

#### Understanding nftables NAT

Nftables supports source NAT and destination NAT.

A basic NAT table can be created as follows:

```bash
sudo nft add table ip nat
```

Create a postrouting chain:

```bash
sudo nft add chain ip nat postrouting '{ type nat hook postrouting priority 100; policy accept; }'
```

Configure masquerading on an external interface:

```bash
sudo nft add rule ip nat postrouting oifname "eth0" masquerade
```

For destination NAT, create a prerouting chain:

```bash
sudo nft add chain ip nat prerouting '{ type nat hook prerouting priority -100; policy accept; }'
```

Redirect incoming TCP traffic on port `8080` to an internal server:

```bash
sudo nft add rule ip nat prerouting tcp dport 8080 dnat to 192.168.1.10:80
```

Forwarding rules and IP forwarding must also be configured when traffic is routed to another machine.

#### Saving and Restoring nftables Rules

Nftables configurations can be stored in text files.

To save the current ruleset:

```bash
sudo nft list ruleset > /etc/nftables.conf
```

To restore the rules:

```bash
sudo nft -f /etc/nftables.conf
```

To validate a configuration without applying it:

```bash
sudo nft -c -f /etc/nftables.conf
```

Using a configuration file makes firewall rules easier to review, version-control, and maintain.

### Managing Firewall Rules

Firewall rules define which network packets are accepted, rejected, dropped, or modified.

A well-designed firewall should follow the principle of **least privilege**: allow only the network traffic required for the system to operate.

#### Understanding Firewall Rule Components

A firewall rule commonly contains several components:

| Component | Description |
|---|---|
| Source Address | Identifies where the packet originates. |
| Destination Address | Identifies the intended destination. |
| Protocol | Specifies TCP, UDP, ICMP, or another protocol. |
| Source Port | Identifies the source transport port. |
| Destination Port | Identifies the destination service port. |
| Interface | Specifies the network interface. |
| Connection State | Matches connection-tracking states. |
| Action | Defines how matching traffic is handled. |

For example, a rule allowing SSH from a trusted network might specify:

- Source network: `192.168.1.0/24`
- Protocol: TCP
- Destination port: `22`
- Action: ACCEPT

#### Understanding ACCEPT, DROP, and REJECT

Firewall rules commonly use three actions:

| Action | Description |
|---|---|
| ACCEPT | Allows the matching packet to continue through processing. |
| DROP | Silently discards the matching packet. |
| REJECT | Discards the packet and returns an error response when supported. |

Use `DROP` when packets should be silently discarded.

Use `REJECT` when an explicit response is useful for clients or troubleshooting.

The exact behavior of a reject response depends on the protocol and the configured reject type.

#### Understanding Inbound, Outbound, and Forwarded Traffic

Firewall policies generally control three traffic directions.

**Inbound traffic:**

Traffic entering the local system and destined for one of its services.

Examples:

- SSH connections.
- HTTP requests.
- HTTPS requests.
- DNS queries to a local DNS server.

**Outbound traffic:**

Traffic generated by local applications and sent to other systems.

Examples:

- Web browsing.
- Package downloads.
- DNS queries.
- Remote API requests.

**Forwarded traffic:**

Traffic passing through the Linux machine from one network to another.

Examples:

- A Linux router connecting two networks.
- A gateway providing Internet access to an internal network.
- A machine forwarding traffic to an internal web server.

These traffic categories are associated with the Netfilter `INPUT`, `OUTPUT`, and `FORWARD` hooks.

#### Allowing Access to Specific Services

A firewall should expose only the services that are required.

For example, a web server might need:

| Service | Protocol | Port |
|---|---|---|
| SSH | TCP | 22 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |

A database server should generally restrict access to its database port rather than exposing it to every network.

For example, MySQL commonly uses TCP port `3306`.

A rule allowing access only from a trusted subnet is safer than allowing access from every source.

#### Restricting Access by Source Network

Source-based filtering limits which systems can connect to a service.

For example, allow SSH only from a trusted network:

```bash
sudo iptables -A INPUT -p tcp -s 192.168.1.0/24 --dport 22 -j ACCEPT
```

The equivalent nftables rule is:

```bash
sudo nft add rule inet filter input ip saddr 192.168.1.0/24 tcp dport 22 accept
```

This approach reduces the number of systems that can attempt to access administrative services.

#### Managing Port Ranges and Protocols

Firewall rules can match individual ports or ranges.

For example, with iptables:

```bash
sudo iptables -A INPUT -p tcp --dport 10000:10100 -j ACCEPT
```

With nftables:

```bash
sudo nft add rule inet filter input tcp dport 10000-10100 accept
```

TCP and UDP use separate port namespaces.

If an application requires both protocols, create rules for both where appropriate.

For example:

```bash
sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 53 -j ACCEPT
```

DNS commonly uses UDP, but TCP is also required in several situations.

#### Understanding IPv6 Firewall Rules

IPv6 requires its own firewall consideration.

Blocking IPv4 traffic does not automatically protect IPv6 traffic.

A firewall must account for both protocol families.

The `ip6tables` utility manages traditional IPv6 firewall rules:

```bash
sudo ip6tables -L -n -v
```

Nftables can manage IPv4 and IPv6 together through the `inet` family:

```bash
sudo nft list table inet filter
```

Do not block essential ICMPv6 traffic indiscriminately. IPv6 relies on ICMPv6 for Neighbor Discovery, Router Advertisements, and Path MTU Discovery.

#### Understanding Logging and Monitoring

Logging helps administrators understand which packets are being dropped or rejected.

With iptables, a logging rule can be added before a drop rule:

```bash
sudo iptables -A INPUT -p tcp --dport 23 -j LOG --log-prefix "BLOCKED-TELNET: "
sudo iptables -A INPUT -p tcp --dport 23 -j DROP
```

With nftables:

```bash
sudo nft add rule inet filter input tcp dport 23 log prefix "BLOCKED-TELNET: " drop
```

Firewall messages may appear in the kernel journal or system logs, depending on the logging configuration.

Inspect kernel messages:

```bash
sudo journalctl -k
```

Follow kernel messages in real time:

```bash
sudo journalctl -kf
```

Avoid excessive logging because high-volume firewall logs can consume disk space and affect system performance.

#### Understanding Firewall Persistence

Firewall rules should survive system reboots when persistent protection is required.

The persistence method depends on the firewall tool and distribution.

Common approaches include:

- Saving and restoring iptables rules.
- Using the `nftables` configuration file and service.
- Managing rules through UFW.
- Managing zones and services through firewalld.

Avoid managing the same firewall rules independently through multiple tools.

For example, manually changing nftables rules while a firewall manager is also controlling the ruleset can create unexpected behavior.

### Understanding UFW and firewalld

`UFW` and `firewalld` are firewall management tools that simplify firewall configuration.

Instead of requiring administrators to write every low-level Netfilter rule manually, they provide higher-level interfaces for managing access policies.

Both tools ultimately configure Linux packet-filtering functionality, but they use different management models.

#### Understanding UFW

**Uncomplicated Firewall (UFW)** is a user-friendly firewall management utility commonly used on Ubuntu and other Debian-based systems.

It provides a simple command-line interface for managing firewall policies.

UFW is designed to make common firewall operations easier without requiring administrators to work directly with complex iptables or nftables rules.

#### Installing UFW

On Debian-based distributions:

```bash
sudo apt update
sudo apt install ufw
```

On distributions that provide UFW through other package managers, installation commands may differ.

Check the installed version:

```bash
sudo ufw version
```

#### Checking UFW Status

To display the current firewall status:

```bash
sudo ufw status
```

To display detailed information:

```bash
sudo ufw status verbose
```

To display numbered rules:

```bash
sudo ufw status numbered
```

#### Enabling and Disabling UFW

Enable UFW:

```bash
sudo ufw enable
```

Disable UFW:

```bash
sudo ufw disable
```

Check whether UFW is active:

```bash
sudo ufw status
```

**Important:** Before enabling UFW on a remote server, allow SSH access using the correct port and source restrictions. Otherwise, you may lose remote access.

#### Configuring Default Policies

UFW allows administrators to define default policies for incoming, outgoing, and routed traffic.

To deny incoming connections by default:

```bash
sudo ufw default deny incoming
```

To allow outgoing connections:

```bash
sudo ufw default allow outgoing
```

To deny forwarded traffic by default:

```bash
sudo ufw default deny routed
```

These policies provide a baseline firewall configuration.

#### Allowing and Denying Services

Allow SSH:

```bash
sudo ufw allow ssh
```

Allow HTTP:

```bash
sudo ufw allow http
```

Allow HTTPS:

```bash
sudo ufw allow https
```

Allow a specific port:

```bash
sudo ufw allow 8080/tcp
```

Allow UDP traffic on port `1194`:

```bash
sudo ufw allow 1194/udp
```

Deny traffic on port `23`:

```bash
sudo ufw deny 23/tcp
```

UFW can use service names defined in its application profiles.

To list available application profiles:

```bash
sudo ufw app list
```

To inspect a profile:

```bash
sudo ufw app info OpenSSH
```

#### Restricting Access by IP Address

Allow SSH connections only from a specific address:

```bash
sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
```

Allow access from an entire subnet:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

Deny traffic from a specific address:

```bash
sudo ufw deny from 192.168.1.200
```

These rules are useful for restricting administrative access to trusted systems.

#### Managing UFW Rules

Delete a rule using its exact specification:

```bash
sudo ufw delete allow 8080/tcp
```

Alternatively, list numbered rules:

```bash
sudo ufw status numbered
```

Delete a rule by its displayed number:

```bash
sudo ufw delete 2
```

Replace `2` with the actual rule number.

Reset UFW to its default state:

```bash
sudo ufw reset
```

**Warning:** Resetting UFW removes its configured rules and returns it to an inactive default configuration. Review the consequences before using this command on a production system.

#### Configuring UFW Application Profiles

UFW application profiles describe commonly used services and their required ports.

Profiles are commonly stored under:

```text
/etc/ufw/applications.d/
```

An example profile might look like:

```ini
[RootBound-Web]
title=RootBound Web Server
description=Web application access
ports=80,443/tcp
```

After creating or modifying a profile, refresh the application definitions:

```bash
sudo ufw app update RootBound-Web
```

Then allow the application:

```bash
sudo ufw allow RootBound-Web
```

The profile name must match the section name in the configuration file.

#### Understanding firewalld

**firewalld** is a dynamic firewall management service commonly used on Fedora, Red Hat Enterprise Linux, Rocky Linux, AlmaLinux, and related distributions.

It provides a higher-level way to manage firewall policies using zones, services, ports, and runtime or permanent configurations.

Unlike a simple list of independent firewall rules, firewalld organizes network interfaces and source addresses into security zones.

#### Understanding firewalld Zones

A **zone** represents a predefined level of trust for network connections.

Each zone contains rules that determine which network traffic is permitted.

Common firewalld zones include:

| Zone | Description |
|---|---|
| `drop` | Drops incoming packets without sending a response. |
| `block` | Rejects incoming connections with an appropriate error response. |
| `public` | Intended for untrusted public networks. |
| `external` | Intended for external networks, commonly with NAT. |
| `dmz` | Intended for systems located in a demilitarized zone. |
| `work` | Intended for work networks. |
| `home` | Intended for trusted home networks. |
| `internal` | Intended for internal networks. |
| `trusted` | Allows all network connections. |

The `trusted` zone should be used carefully because it permits all traffic.

#### Checking firewalld Status

Check whether firewalld is running:

```bash
sudo systemctl status firewalld
```

Display the firewall state:

```bash
sudo firewall-cmd --state
```

List available zones:

```bash
sudo firewall-cmd --get-zones
```

Display the active zones:

```bash
sudo firewall-cmd --get-active-zones
```

Display the default zone:

```bash
sudo firewall-cmd --get-default-zone
```

#### Inspecting Zone Configuration

Display the configuration of the public zone:

```bash
sudo firewall-cmd --zone=public --list-all
```

List all configured services in the public zone:

```bash
sudo firewall-cmd --zone=public --list-services
```

List allowed ports:

```bash
sudo firewall-cmd --zone=public --list-ports
```

List all zone configurations:

```bash
sudo firewall-cmd --list-all-zones
```

#### Understanding Runtime and Permanent Rules

Firewalld supports two main configuration modes.

**Runtime configuration:**

Changes are applied immediately but are not necessarily preserved after a reload or reboot.

**Permanent configuration:**

Changes are stored in the permanent configuration and remain available after a reload or restart.

For example, add HTTP to the public zone at runtime:

```bash
sudo firewall-cmd --zone=public --add-service=http
```

Add HTTP permanently:

```bash
sudo firewall-cmd --zone=public --add-service=http --permanent
```

Apply permanent changes by reloading firewalld:

```bash
sudo firewall-cmd --reload
```

A reload replaces the runtime configuration with the permanent configuration. Runtime-only changes that were not saved permanently may be lost.

#### Allowing and Removing Services

Allow SSH permanently:

```bash
sudo firewall-cmd --zone=public --add-service=ssh --permanent
```

Allow HTTPS permanently:

```bash
sudo firewall-cmd --zone=public --add-service=https --permanent
```

Remove HTTP from the public zone:

```bash
sudo firewall-cmd --zone=public --remove-service=http --permanent
```

Reload the configuration:

```bash
sudo firewall-cmd --reload
```

#### Managing Ports with firewalld

Allow TCP port `8080` permanently:

```bash
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
```

Allow UDP port `1194`:

```bash
sudo firewall-cmd --zone=public --add-port=1194/udp --permanent
```

Remove TCP port `8080`:

```bash
sudo firewall-cmd --zone=public --remove-port=8080/tcp --permanent
```

Reload firewalld after changing permanent rules:

```bash
sudo firewall-cmd --reload
```

#### Assigning Interfaces to Zones

A network interface can be associated with a specific zone.

Display the zone assigned to an interface:

```bash
sudo firewall-cmd --get-zone-of-interface=eth0
```

Assign an interface to the public zone at runtime:

```bash
sudo firewall-cmd --zone=public --change-interface=eth0
```

Assign it permanently:

```bash
sudo firewall-cmd --zone=public --change-interface=eth0 --permanent
```

The exact interface and zone names must match the system configuration.

Be careful when changing zones on an interface used for remote administration.

#### Managing Sources and Rich Rules

Firewalld can assign traffic from specific source addresses or networks to zones.

For example:

```bash
sudo firewall-cmd --zone=trusted --add-source=192.168.1.0/24 --permanent
```

This assigns traffic from the specified subnet to the trusted zone.

Firewalld also supports **rich rules**, which provide more detailed filtering conditions.

For example, allow SSH only from a specific source address:

```bash
sudo firewall-cmd --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.1.100" service name="ssh" accept' \
  --permanent
```

Reload the configuration:

```bash
sudo firewall-cmd --reload
```

Rich rules can specify source addresses, destinations, services, ports, protocols, logging, and actions.

#### Understanding NAT with firewalld

Firewalld supports masquerading and other NAT-related configurations.

Enable masquerading in the external zone:

```bash
sudo firewall-cmd --zone=external --add-masquerade --permanent
```

Reload the configuration:

```bash
sudo firewall-cmd --reload
```

Check whether masquerading is enabled:

```bash
sudo firewall-cmd --zone=external --query-masquerade
```

Masquerading is commonly used when a Linux machine acts as a gateway for an internal network.

IP forwarding and appropriate forwarding policies must also be configured.

#### Comparing UFW and firewalld

Both UFW and firewalld simplify firewall management, but they have different approaches.

| Feature | UFW | firewalld |
|---|---|---|
| Primary Design | Simple firewall management | Dynamic zone-based management |
| Common Distributions | Ubuntu and Debian-based systems | Fedora and RHEL-based systems |
| Configuration Model | Allow and deny rules | Zones, services, ports, and rich rules |
| Runtime Changes | Applied immediately | Applied immediately |
| Permanent Configuration | Managed through UFW configuration | Explicit permanent configuration |
| Interface Management | Less focused on zones | Supports zone-based interface assignment |
| Advanced Rules | Supports application profiles and rule files | Supports rich rules and policies |
| Main Command | `ufw` | `firewall-cmd` |

Choose the tool that fits the distribution and administrative environment.

Avoid using multiple firewall managers to control the same ruleset simultaneously unless their interaction is explicitly understood.

#### Firewall Management Best Practices

Following these practices helps maintain a secure and reliable Linux firewall:

1. Apply the principle of least privilege.
2. Allow only the ports and services required by the system.
3. Restrict administrative services such as SSH to trusted networks whenever possible.
4. Configure both IPv4 and IPv6 firewall policies.
5. Allow established and related traffic when using stateful filtering.
6. Keep firewall rules organized and documented.
7. Review existing rules before making changes.
8. Save and test persistent configurations.
9. Monitor firewall logs without generating excessive log traffic.
10. Avoid changing firewall policies remotely without a recovery plan.
11. Test new rules in a controlled environment before deploying them.
12. Avoid managing the same rules independently through multiple firewall tools.

#### Summary

| Tool or Concept | Purpose |
|---|---|
| Netfilter | Linux kernel framework for packet filtering and network processing. |
| iptables | Traditional command-line interface for Netfilter rules. |
| nftables | Modern unified Linux packet-filtering framework. |
| UFW | Simplified firewall management utility. |
| firewalld | Dynamic firewall manager based on zones and services. |
| `INPUT` | Processes traffic destined for the local system. |
| `OUTPUT` | Processes traffic generated by the local system. |
| `FORWARD` | Processes traffic routed through the system. |
| `ACCEPT` | Allows matching packets. |
| `DROP` | Silently discards matching packets. |
| `REJECT` | Discards packets and returns an error response when supported. |
| NAT | Translates source or destination addresses and ports. |
| Connection Tracking | Maintains information about network connections. |

#### Additional Resources

- [Netfilter Project](https://www.netfilter.org/)
- [nftables Documentation](https://wiki.nftables.org/)
- [nftables Manual](https://manpages.debian.org/nftables/nft.8.en.html)
- [iptables Manual](https://man7.org/linux/man-pages/man8/iptables.8.html)
- [UFW Documentation](https://manpages.ubuntu.com/manpages/latest/en/man8/ufw.8.html)
- [firewalld Documentation](https://firewalld.org/documentation/)
- [Linux Kernel Networking Documentation](https://docs.kernel.org/networking/)

---


## SSH and Remote Access

Secure Shell (SSH) is one of the most important protocols used for remote administration and secure communication in Linux environments.

It allows users and administrators to connect to remote systems, execute commands, transfer files, and manage servers through an encrypted connection.

SSH is widely used in system administration, cloud infrastructure, DevOps, and network management because it provides secure remote access without transmitting sensitive information in plain text.

### Understanding SSH

**Secure Shell (SSH)** is a cryptographic network protocol designed to provide secure communication between two systems over an insecure network.

It is commonly used to access remote Linux servers through a command-line interface.

SSH encrypts communication between the client and server, protecting transmitted information against eavesdropping and unauthorized modification.

Unlike older protocols such as Telnet, SSH does not transmit authentication credentials and session data in plain text.

#### Understanding SSH Architecture

SSH uses a client-server architecture.

The two main components are:

| Component | Description |
|---|---|
| SSH Client | Initiates a secure connection to a remote system. |
| SSH Server | Accepts SSH connections and provides remote access. |

The SSH client runs on the local machine, while the SSH server runs on the remote machine.

For example:

```text
Local Machine                         Remote Linux Server
+----------------+                    +------------------+
|                |                    |                  |
|   SSH Client   | -----------------> |    SSH Server    |
|                |   Encrypted        |                  |
|                |   Connection      |                  |
+----------------+                    +------------------+
```

The client establishes a connection to the server, authenticates the user, and creates an encrypted session.

#### Understanding SSH Versions

There are two major versions of the SSH protocol:

| Version | Description |
|---|---|
| SSH-1 | Original version with known security weaknesses. |
| SSH-2 | Modern version with stronger security and improved functionality. |

SSH-1 is obsolete and should not be used.

Modern SSH implementations use SSH-2.

The most widely used implementation on Linux is **OpenSSH**, which provides client and server applications along with utilities for key management and secure file transfer.

#### Understanding OpenSSH Components

OpenSSH includes several important commands and services:

| Component | Description |
|---|---|
| `ssh` | Connects to remote systems. |
| `sshd` | SSH server daemon. |
| `ssh-keygen` | Generates and manages SSH keys. |
| `ssh-agent` | Stores private keys temporarily for authentication. |
| `ssh-add` | Adds private keys to the SSH agent. |
| `ssh-keyscan` | Collects public host keys from remote servers. |
| `ssh-copy-id` | Installs a public key on a remote account. |
| `scp` | Transfers files securely over SSH. |
| `sftp` | Provides interactive file transfer over SSH. |
| `sftp-server` | Provides the server-side SFTP subsystem. |

Some distributions package these components separately.

#### Understanding the SSH Connection Process

When an SSH client connects to a server, several operations take place.

The general process includes:

1. The client establishes a TCP connection to the SSH server.
2. The client and server exchange protocol version information.
3. Both sides negotiate supported cryptographic algorithms.
4. They perform a key exchange to establish shared session keys.
5. The client verifies the server's host identity.
6. The user authenticates using an allowed authentication method.
7. An encrypted SSH session is established.

SSH uses cryptographic algorithms to protect confidentiality, integrity, and authentication.

#### Understanding SSH Encryption

SSH uses several cryptographic mechanisms:

**1. Key Exchange**

Key exchange establishes shared session keys between the client and server.

Common modern key exchange algorithms include:

- Curve25519-based key exchange.
- Elliptic Curve Diffie-Hellman (ECDH).
- Diffie-Hellman groups.

The shared session keys are used to protect the connection.

**2. Encryption**

Encryption protects the confidentiality of transmitted data.

Common modern encryption algorithms include:

- AES-GCM.
- ChaCha20-Poly1305.
- AES-CTR in configurations where it is appropriately paired with an integrity mechanism.

**3. Message Authentication and Integrity**

SSH protects data against unauthorized modification.

Modern authenticated encryption algorithms provide integrity protection as part of the encryption process. Other cipher configurations may use separate message authentication codes (MACs).

**4. Digital Signatures**

Digital signatures are used in server authentication and public-key authentication.

Common SSH public-key signature algorithms include:

- Ed25519.
- ECDSA.
- RSA with modern signature schemes such as RSA-SHA2.

The algorithms available depend on the OpenSSH version and system configuration.

#### Understanding the SSH Default Port

SSH normally uses TCP port `22`.

To check whether an SSH server is listening:

```bash
sudo ss -tlnp | grep ':22'
```

To check whether a remote server accepts SSH connections:

```bash
nc -zv 192.168.1.100 22
```

Replace the address with the actual server IP.

The SSH port can be changed through the server configuration, but changing it is not a substitute for strong authentication and firewall protection.

#### Installing OpenSSH

On Debian and Ubuntu:

Install the SSH client:

```bash
sudo apt install openssh-client
```

Install the SSH server:

```bash
sudo apt install openssh-server
```

On Fedora and RHEL-based distributions:

```bash
sudo dnf install openssh-clients openssh-server
```

On Arch Linux:

```bash
sudo pacman -S openssh
```

Check the installed client version:

```bash
ssh -V
```

Check whether the server service exists:

```bash
systemctl status ssh
```

On some distributions, the service is named `sshd` instead:

```bash
systemctl status sshd
```

#### Understanding SSH Host Keys

An SSH server uses host keys to prove its identity to connecting clients.

Host keys are different from user authentication keys.

| Key Type | Purpose |
|---|---|
| Host Key | Identifies the SSH server to clients. |
| User Public Key | Used by the server to authenticate a user. |
| User Private Key | Kept by the user and used to prove possession of the corresponding public key. |

Host keys are commonly stored under:

```text
/etc/ssh/
```

Examples include:

```text
/etc/ssh/ssh_host_ed25519_key
/etc/ssh/ssh_host_ed25519_key.pub
/etc/ssh/ssh_host_rsa_key
/etc/ssh/ssh_host_rsa_key.pub
```

Private host keys must be protected from unauthorized access.

A client usually stores previously trusted server host keys in:

```text
~/.ssh/known_hosts
```

This file helps detect unexpected changes to a server's identity.

### Connecting to Remote Systems

The `ssh` command provides a simple way to establish secure connections to remote systems.

It allows users to log in, execute remote commands, create tunnels, and manage remote machines.

#### Understanding the SSH Command Syntax

The general syntax is:

```bash
ssh [options] [user@]hostname
```

Where:

- `ssh` starts the SSH client.
- `user` specifies the remote account.
- `hostname` specifies the remote hostname or IP address.
- `options` modify connection behavior.

#### Connecting to a Remote Server

To connect using a username and IP address:

```bash
ssh username@192.168.1.100
```

To connect using a hostname:

```bash
ssh username@server.example.com
```

If the connection is successful, the server may request authentication.

After authentication, the user receives a remote shell.

#### Connecting to a Different SSH Port

If the server uses a non-default port, specify it with `-p`:

```bash
ssh -p 2222 username@192.168.1.100
```

The `-p` option specifies the remote TCP port.

#### Connecting with a Specific Private Key

To use a particular private key:

```bash
ssh -i ~/.ssh/id_ed25519 username@192.168.1.100
```

This is useful when different servers require different authentication keys.

#### Executing Commands on Remote Systems

SSH can execute commands without opening an interactive shell.

For example:

```bash
ssh username@192.168.1.100 "uptime"
```

Display disk usage:

```bash
ssh username@192.168.1.100 "df -h"
```

Check running services:

```bash
ssh username@192.168.1.100 "systemctl --failed"
```

Run multiple commands:

```bash
ssh username@192.168.1.100 "hostname && uptime && free -h"
```

This functionality is useful for remote administration and automation.

#### Understanding SSH Configuration Options

The SSH client supports many useful options.

| Option | Description |
|---|---|
| `-p` | Specifies the remote port. |
| `-i` | Specifies the identity file. |
| `-v` | Enables verbose connection output. |
| `-vv` | Enables more detailed debugging output. |
| `-vvv` | Enables maximum client debugging output. |
| `-L` | Creates local port forwarding. |
| `-R` | Creates remote port forwarding. |
| `-D` | Creates dynamic SOCKS forwarding. |
| `-N` | Does not execute a remote command. |
| `-T` | Disables pseudo-terminal allocation. |
| `-t` | Forces pseudo-terminal allocation. |
| `-X` | Enables X11 forwarding. |
| `-J` | Connects through a jump host. |
| `-o` | Specifies an individual configuration option. |

#### Using SSH Verbose Mode

Verbose mode helps diagnose connection problems.

```bash
ssh -v username@192.168.1.100
```

For more detailed output:

```bash
ssh -vvv username@192.168.1.100
```

Verbose output can reveal:

- DNS resolution problems.
- TCP connection failures.
- Host key verification problems.
- Authentication failures.
- Unsupported algorithms.
- Incorrect SSH configuration.

Avoid sharing verbose logs publicly without reviewing them for usernames, hostnames, addresses, and other sensitive information.

#### Using SSH Configuration Files

SSH allows users to store connection settings in a configuration file.

The user-level configuration file is:

```text
~/.ssh/config
```

Create the directory if it does not exist:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Create or edit the configuration file:

```bash
nano ~/.ssh/config
```

Example:

```sshconfig
Host rootbound-server
    HostName 192.168.1.100
    User rootbound
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

After saving the configuration, connect using:

```bash
ssh rootbound-server
```

SSH automatically reads the matching configuration entry.

#### Using Multiple SSH Host Configurations

You can define multiple servers in the same configuration file.

Example:

```sshconfig
Host production
    HostName 203.0.113.10
    User admin
    Port 22
    IdentityFile ~/.ssh/production_key

Host development
    HostName 192.168.1.50
    User developer
    Port 2222
    IdentityFile ~/.ssh/development_key

Host database
    HostName db.example.internal
    User dbadmin
    IdentityFile ~/.ssh/database_key
```

Connect to each system using its alias:

```bash
ssh production
```

```bash
ssh development
```

```bash
ssh database
```

This makes managing multiple remote systems easier.

#### Connecting Through a Jump Host

A jump host, also called a bastion host, provides an intermediate connection point to systems that are not directly accessible.

For example:

```text
Local Machine
     |
     v
Jump Server
     |
     v
Internal Linux Server
```

Use `-J` to connect through a jump host:

```bash
ssh -J jumpuser@203.0.113.20 admin@192.168.1.100
```

You can also configure a jump host in `~/.ssh/config`:

```sshconfig
Host internal-server
    HostName 192.168.1.100
    User admin
    ProxyJump jumpuser@203.0.113.20
```

Then connect normally:

```bash
ssh internal-server
```

The jump host must be able to reach the internal destination.

#### Understanding SSH Port Forwarding

SSH supports encrypted tunnels that forward network connections between systems.

There are three common forwarding types.

**1. Local Port Forwarding**

Local forwarding makes a remote service available through a port on the local machine.

Example:

```bash
ssh -L 8080:localhost:80 username@192.168.1.100
```

This forwards connections to local port `8080` through the SSH connection to port `80` on the remote server.

Open the following address locally:

```text
http://localhost:8080
```

The request is forwarded to the remote server's port `80`.

**2. Remote Port Forwarding**

Remote forwarding exposes a local service through a port on the remote machine.

Example:

```bash
ssh -R 9000:localhost:3000 username@192.168.1.100
```

This forwards connections to port `9000` on the remote server back to port `3000` on the local machine.

Remote forwarding is useful when a remote system needs access to a service running locally.

By default, remote forwarding commonly listens only on the remote loopback interface. Exposing it on other interfaces requires additional server configuration and should be considered carefully.

**3. Dynamic Port Forwarding**

Dynamic forwarding creates a local SOCKS proxy.

Example:

```bash
ssh -D 1080 username@192.168.1.100
```

Applications configured to use the local SOCKS proxy can send traffic through the SSH connection.

A SOCKS5 proxy can be configured using:

```text
127.0.0.1:1080
```

#### Keeping SSH Sessions Alive

Long-running SSH sessions can disconnect because of network interruptions or idle timeouts.

The client supports keepalive settings.

For example:

```bash
ssh -o ServerAliveInterval=60 -o ServerAliveCountMax=3 username@192.168.1.100
```

These options send periodic messages through the connection and help detect an unresponsive server.

They do not guarantee that every network interruption can be prevented.

For long-running remote tasks, tools such as `tmux` or `screen` can help preserve terminal sessions after disconnection.

### Managing SSH Keys

SSH supports public-key authentication, which allows users to authenticate without repeatedly entering their account password.

This method uses a cryptographic key pair consisting of:

- A private key.
- A public key.

The private key remains on the client machine, while the corresponding public key is installed on the remote server.

Public-key authentication is widely used because it supports strong authentication and automation.

#### Understanding Public-Key Authentication

An SSH key pair consists of two mathematically related keys.

| Key | Description |
|---|---|
| Private Key | Secret key stored securely on the client. |
| Public Key | Key shared with the server for authentication. |

During authentication, the client proves that it possesses the private key corresponding to an authorized public key.

The private key is not sent to the server.

The server verifies the client's proof using the public key.

This process allows authentication without transmitting the private key over the network.

#### Understanding SSH Key Algorithms

OpenSSH supports several key algorithms.

| Algorithm | Description |
|---|---|
| Ed25519 | Modern elliptic-curve signature algorithm, commonly recommended. |
| ECDSA | Elliptic-curve digital signature algorithm. |
| RSA | Widely supported algorithm that can be used with modern signature schemes. |
| DSA | Obsolete and disabled in modern OpenSSH configurations. |

For most modern systems, Ed25519 is a good default choice.

RSA may be useful when compatibility with older systems is required, but use an adequate key size and modern signature algorithms.

#### Generating an SSH Key Pair

Use `ssh-keygen` to generate a key pair.

Generate an Ed25519 key:

```bash
ssh-keygen -t ed25519 -C "rootbound@example.com"
```

The command asks for:

1. The location where the key should be saved.
2. An optional passphrase to protect the private key.

The default key location is usually:

```text
~/.ssh/id_ed25519
```

The corresponding public key is:

```text
~/.ssh/id_ed25519.pub
```

A passphrase adds protection if someone obtains access to the private key file.

#### Generating an RSA Key Pair

For systems that require RSA compatibility:

```bash
ssh-keygen -t rsa -b 4096 -C "rootbound@example.com"
```

This creates an RSA key pair with a 4096-bit key size.

Modern OpenSSH supports RSA keys with SHA-2 signatures. Avoid relying on the obsolete `ssh-rsa` SHA-1 signature algorithm.

#### Understanding SSH Key Files

After generating a key pair, the `.ssh` directory may contain:

```text
~/.ssh/
├── id_ed25519
├── id_ed25519.pub
├── known_hosts
└── config
```

Their purposes are:

| File | Purpose |
|---|---|
| `id_ed25519` | Private SSH key. |
| `id_ed25519.pub` | Public SSH key. |
| `known_hosts` | Previously trusted server host keys. |
| `config` | User-specific SSH client configuration. |
| `authorized_keys` | Public keys allowed to authenticate to an account; stored on the server. |

Never share or upload a private key.

Public keys are designed to be shared, but private keys must remain confidential.

#### Understanding SSH File Permissions

SSH checks file permissions to prevent unauthorized access to private keys and authentication files.

Common permissions include:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/config
```

On the remote server, the `.ssh` directory and `authorized_keys` file should also have appropriate ownership and permissions.

For example:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

The files should be owned by the account that uses them.

Incorrect permissions or ownership can cause public-key authentication to fail.

#### Installing a Public Key on a Remote Server

The `ssh-copy-id` utility simplifies the process of installing a public key.

Example:

```bash
ssh-copy-id username@192.168.1.100
```

To specify a particular public key:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub username@192.168.1.100
```

The command connects to the remote account and adds the public key to:

```text
~/.ssh/authorized_keys
```

The server must allow the initial authentication method required by `ssh-copy-id`.

If `ssh-copy-id` is unavailable, the public key can be installed manually.

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

On the remote server, create the required directory:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Add the public key to:

```bash
nano ~/.ssh/authorized_keys
```

Then apply the correct permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

Each public key should occupy its own line.

#### Testing Public-Key Authentication

After installing the public key, test the connection:

```bash
ssh username@192.168.1.100
```

To explicitly select the private key:

```bash
ssh -i ~/.ssh/id_ed25519 username@192.168.1.100
```

To display authentication debugging information:

```bash
ssh -v username@192.168.1.100
```

A successful public-key authentication should allow access without requesting the remote account password.

If the private key has a passphrase, the client may still request that passphrase unless an SSH agent is being used.

#### Understanding ssh-agent

`ssh-agent` is a background process that holds decrypted private keys in memory and makes them available to SSH clients.

It reduces the need to enter a private key passphrase repeatedly.

Start an agent in a shell when needed:

```bash
eval "$(ssh-agent -s)"
```

Add a private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

List keys currently loaded into the agent:

```bash
ssh-add -l
```

Remove a specific key:

```bash
ssh-add -d ~/.ssh/id_ed25519
```

Remove all loaded keys:

```bash
ssh-add -D
```

The lifetime of keys in an agent can also be limited.

For example:

```bash
ssh-add -t 1h ~/.ssh/id_ed25519
```

This adds the key with a one-hour lifetime.

An SSH agent does not make a compromised private key safe. Protect access to the agent and the local user account.

#### Understanding SSH Host Key Verification

When connecting to a server for the first time, SSH usually displays a message asking whether the server's host key should be trusted.

Example:

```text
The authenticity of host '192.168.1.100' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

The fingerprint identifies the server's host key.

Before accepting a new host key, verify its fingerprint through a trusted channel, especially in production environments.

After acceptance, the key is normally stored in:

```text
~/.ssh/known_hosts
```

On subsequent connections, SSH compares the presented host key with the stored key.

If the key unexpectedly changes, SSH displays a warning.

This may happen because:

- The server's host keys were regenerated.
- The server was reinstalled.
- The hostname or IP address now points to another machine.
- A possible man-in-the-middle attack is occurring.

Do not ignore host key warnings without verifying the reason.

To inspect a known host entry:

```bash
ssh-keygen -F 192.168.1.100
```

To remove a known host entry after verifying a legitimate key change:

```bash
ssh-keygen -R 192.168.1.100
```

The new host key should still be verified before accepting it.

### Configuring the SSH Server

The SSH server allows remote users to connect to a Linux machine.

OpenSSH provides the server daemon called `sshd`, which listens for incoming SSH connections and handles authentication and session management.

Administrators can control server behavior through configuration files.

#### Understanding the SSH Server Service

The SSH server daemon is commonly managed by systemd.

On Debian and Ubuntu, the service is usually named:

```bash
sudo systemctl status ssh
```

On many other distributions, it is named:

```bash
sudo systemctl status sshd
```

Start the service:

```bash
sudo systemctl start ssh
```

Or:

```bash
sudo systemctl start sshd
```

Enable it at boot:

```bash
sudo systemctl enable ssh
```

Or:

```bash
sudo systemctl enable sshd
```

Restart the service:

```bash
sudo systemctl restart ssh
```

Or:

```bash
sudo systemctl restart sshd
```

Use the service name available on your distribution.

#### Understanding the SSH Server Configuration File

The main OpenSSH server configuration file is:

```text
/etc/ssh/sshd_config
```

This file controls settings such as:

- Listening ports.
- Listening addresses.
- Authentication methods.
- Password authentication.
- Public-key authentication.
- Root login permissions.
- Maximum authentication attempts.
- Idle session behavior.
- Access restrictions.
- Forwarding capabilities.

Before editing the file, create a backup:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

Edit the configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Some distributions also use additional configuration files under:

```text
/etc/ssh/sshd_config.d/
```

The effective configuration depends on the main file, included files, and OpenSSH configuration parsing rules.

#### Changing the SSH Listening Port

The default SSH port is `22`.

To use a different port, locate:

```text
#Port 22
```

For example, configure:

```text
Port 2222
```

After changing the port, ensure the new port is allowed through the firewall.

For UFW:

```bash
sudo ufw allow 2222/tcp
```

For firewalld:

```bash
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload
```

Also consider SELinux port labeling on SELinux-enabled distributions. A non-default SSH port may need to be assigned the appropriate SSH port type.

Validate the configuration and restart the SSH service only after ensuring that the new port is accessible.

Changing the port can reduce some automated background scanning, but it does not replace strong authentication or proper firewall rules.

#### Configuring the SSH Listening Address

By default, sshd commonly listens on all suitable local network addresses.

The `ListenAddress` directive controls the addresses on which the server accepts connections.

For example:

```text
ListenAddress 192.168.1.100
```

This restricts listening to the specified local address.

Multiple listening addresses can be configured:

```text
ListenAddress 192.168.1.100
ListenAddress 10.0.0.10
```

The configured addresses must exist on the system when sshd starts.

#### Configuring Public-Key Authentication

To enable public-key authentication:

```text
PubkeyAuthentication yes
```

The default authorized keys file is commonly:

```text
.ssh/authorized_keys
```

This path is relative to the user's home directory unless configured otherwise.

To specify an alternative location:

```text
AuthorizedKeysFile .ssh/authorized_keys
```

Public-key authentication should be tested successfully before disabling password authentication.

#### Configuring Password Authentication

Password authentication can be controlled using:

```text
PasswordAuthentication yes
```

To disable password authentication:

```text
PasswordAuthentication no
```

When password authentication is disabled, users generally need another permitted authentication method, such as public-key authentication.

Do not disable password authentication until you have verified that key-based login works for all required administrative accounts.

Also remember that other authentication methods, such as keyboard-interactive authentication, are configured separately.

#### Configuring Root Login

Remote root login can be controlled with:

```text
PermitRootLogin no
```

This prevents direct SSH login as root.

A safer administrative approach is to connect using a regular account and use `sudo` when elevated privileges are needed.

Other possible values include:

| Value | Description |
|---|---|
| `yes` | Allows root login using permitted authentication methods. |
| `no` | Disables root login through SSH. |
| `prohibit-password` | Disables password and keyboard-interactive authentication for root while allowing permitted non-password methods. |
| `forced-commands-only` | Allows root public-key authentication only for forced commands. |

The exact behavior depends on the OpenSSH version and other configured authentication options.

#### Limiting Authentication Attempts

The `MaxAuthTries` directive limits the number of authentication attempts allowed per connection.

Example:

```text
MaxAuthTries 3
```

This limits repeated authentication attempts within a single SSH connection.

It is not a complete brute-force protection mechanism by itself.

Additional protections may include rate limiting, firewall controls, monitoring, and tools such as Fail2ban.

#### Configuring Maximum Sessions

The `MaxSessions` directive controls the maximum number of shell, login, or subsystem sessions allowed per network connection.

Example:

```text
MaxSessions 5
```

This can help control session usage.

It is different from `MaxStartups`, which controls the handling of unauthenticated connections.

#### Configuring Idle Session Timeouts

The following directives can help terminate inactive SSH sessions:

```text
ClientAliveInterval 300
ClientAliveCountMax 2
```

The server sends a client-alive message after an interval of 300 seconds.

If the client does not respond within the configured number of attempts, the connection may be terminated.

These settings can help manage abandoned sessions, but they should be selected carefully because network interruptions may cause legitimate sessions to close.

#### Restricting SSH Access to Specific Users

The `AllowUsers` directive specifies which users are allowed to connect.

Example:

```text
AllowUsers admin rootbound
```

To restrict users to specific source addresses:

```text
AllowUsers admin@192.168.1.100 rootbound@192.168.1.0/24
```

The `AllowGroups` directive can restrict access to members of specified groups:

```text
AllowGroups sshusers
```

Other access-control directives include:

```text
DenyUsers guest
DenyGroups blockedusers
```

Be careful when configuring allow and deny directives. An incorrect access rule can prevent administrators from connecting.

#### Validating SSH Server Configuration

Before restarting the SSH service, validate the configuration syntax:

```bash
sudo sshd -t
```

If the command produces no output and exits successfully, the configuration syntax is valid.

To inspect the effective configuration:

```bash
sudo sshd -T
```

To inspect the effective configuration for a specific connection context, use:

```bash
sudo sshd -T -C user=rootbound,host=server.example.com,addr=192.168.1.100
```

This can help identify the effect of conditional configuration blocks such as `Match`.

#### Applying SSH Server Configuration Changes

After editing the configuration, validate it:

```bash
sudo sshd -t
```

Then reload the service when supported:

```bash
sudo systemctl reload ssh
```

Or:

```bash
sudo systemctl reload sshd
```

If the service does not support reload, a restart may be necessary:

```bash
sudo systemctl restart ssh
```

Keep the existing administrative SSH session open while testing a new connection.

Open a second terminal and verify that the new settings work before closing the original session.

#### Understanding SSH Server Logs

SSH server logs are useful for diagnosing authentication failures and connection problems.

On systems using systemd:

```bash
sudo journalctl -u ssh
```

Or:

```bash
sudo journalctl -u sshd
```

Follow logs in real time:

```bash
sudo journalctl -u sshd -f
```

On Debian and Ubuntu, authentication events may also be stored in:

```text
/var/log/auth.log
```

On many RHEL-based distributions, they may be stored in:

```text
/var/log/secure
```

Search for failed authentication attempts:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

The log file and service name depend on the distribution and logging configuration.

### Securing SSH Connections

SSH provides encrypted remote access, but its security still depends on correct configuration and good administrative practices.

An improperly configured SSH server may expose the system to password attacks, unauthorized access, credential theft, and other security risks.

Securing SSH involves strengthening authentication, limiting access, protecting private keys, monitoring activity, and keeping software updated.

#### Using Strong Authentication Methods

Public-key authentication is generally preferable to password-only authentication for administrative access.

A strong SSH authentication strategy should include:

- Using modern cryptographic keys.
- Protecting private keys with passphrases.
- Restricting access to authorized public keys.
- Disabling unnecessary authentication methods.
- Protecting administrative accounts.
- Removing obsolete or unused keys.

For example, an Ed25519 key can be generated with:

```bash
ssh-keygen -t ed25519
```

Protect the private key with an appropriate passphrase.

#### Disabling Password Authentication

After confirming that public-key authentication works, password authentication can be disabled.

In `/etc/ssh/sshd_config`:

```text
PubkeyAuthentication yes
PasswordAuthentication no
```

Depending on the distribution and configuration, also review keyboard-interactive authentication:

```text
KbdInteractiveAuthentication no
```

Validate the configuration:

```bash
sudo sshd -t
```

Then reload or restart the SSH service.

**Important:** Do not disable password or keyboard-interactive authentication until you have tested key-based access in a separate session and confirmed that you have a recovery method.

#### Disabling Direct Root Login

Direct root login increases the risk of exposing the most privileged account to remote attacks.

A common security setting is:

```text
PermitRootLogin no
```

Instead, use a regular administrative account:

```bash
ssh admin@192.168.1.100
```

Then execute administrative commands through `sudo`:

```bash
sudo systemctl restart nginx
```

This approach improves accountability and limits direct root access.

#### Restricting SSH Access

Limit SSH access to trusted users or groups.

For example:

```text
AllowUsers admin rootbound
```

Or:

```text
AllowGroups sshusers
```

Firewall rules can also restrict the sources allowed to connect to the SSH port.

For example, with UFW:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

Combining authentication controls with network restrictions provides multiple layers of protection.

#### Protecting Private Keys

A private SSH key grants access to systems that trust its corresponding public key.

If an attacker obtains the private key and can use it, the attacker may be able to authenticate as its owner.

Follow these practices:

1. Never share private keys.
2. Use a strong passphrase.
3. Apply restrictive file permissions.
4. Store keys in a protected location.
5. Remove compromised or unused keys from authorized accounts.
6. Avoid placing private keys in public repositories.
7. Use separate keys for different environments when appropriate.
8. Rotate keys when compromise is suspected.

Example permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

#### Managing Authorized Keys

The server stores authorized public keys in:

```text
~/.ssh/authorized_keys
```

Administrators should review this file regularly.

Display authorized keys:

```bash
cat ~/.ssh/authorized_keys
```

Remove an obsolete public key by editing the file:

```bash
nano ~/.ssh/authorized_keys
```

Each key is stored on a separate line.

Removing a public key prevents that key from being used for future public-key authentication to that account, provided no other authorization mechanism grants access.

#### Understanding Brute-Force Attacks

A brute-force attack attempts many possible passwords or credentials to gain unauthorized access.

SSH servers exposed to the Internet may receive automated login attempts from bots and scanners.

Common defensive measures include:

- Disabling password authentication when practical.
- Restricting SSH access by source address.
- Using strong public-key authentication.
- Applying connection rate limits.
- Monitoring authentication logs.
- Removing unused accounts.
- Keeping OpenSSH updated.

Changing the default SSH port may reduce background scanning noise, but it is not a substitute for real authentication and access controls.

#### Using Fail2ban

**Fail2ban** is a security tool that monitors log files and can temporarily block IP addresses that repeatedly generate suspicious activity.

It is commonly used to reduce repeated brute-force login attempts.

Install it on Debian-based systems:

```bash
sudo apt install fail2ban
```

On Fedora or RHEL-based systems, package availability and installation instructions depend on the distribution and enabled repositories.

Check its service status:

```bash
sudo systemctl status fail2ban
```

Enable it at boot:

```bash
sudo systemctl enable --now fail2ban
```

Fail2ban configurations are commonly stored under:

```text
/etc/fail2ban/
```

Create or edit a local configuration file:

```bash
sudo nano /etc/fail2ban/jail.local
```

A basic SSH jail example:

```ini
[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
maxretry = 5
findtime = 10m
bantime = 1h
```

This configuration enables the SSH jail and defines:

- `maxretry`: Maximum failed attempts before a ban.
- `findtime`: Time window used to count failures.
- `bantime`: Duration of the temporary ban.

The actual log backend and paths depend on the distribution and Fail2ban configuration.

Restart Fail2ban after modifying its configuration:

```bash
sudo systemctl restart fail2ban
```

Check the SSH jail status:

```bash
sudo fail2ban-client status sshd
```

Fail2ban is an additional security layer, not a replacement for strong authentication and firewall configuration.

#### Monitoring SSH Authentication Activity

Regularly reviewing SSH logs helps detect suspicious activity.

Inspect authentication logs:

```bash
sudo journalctl -u sshd
```

Follow events in real time:

```bash
sudo journalctl -u sshd -f
```

Search for failed login attempts:

```bash
sudo journalctl -u sshd | grep -i "failed"
```

On systems that store authentication logs in files:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

Review successful login information:

```bash
last
```

Inspect failed login records where supported:

```bash
sudo lastb
```

The availability of `lastb` depends on the system's login accounting configuration and permissions.

#### Disabling Unnecessary SSH Features

OpenSSH supports several features that may not be required on every server.

For example, if TCP forwarding is unnecessary:

```text
AllowTcpForwarding no
```

To disable X11 forwarding:

```text
X11Forwarding no
```

To disable agent forwarding:

```text
AllowAgentForwarding no
```

These options can reduce the capabilities available through SSH sessions.

However, disable features only after checking application and administrative requirements.

#### Keeping OpenSSH Updated

Security vulnerabilities may be discovered in SSH implementations over time.

Keep the OpenSSH client and server updated through the distribution's package manager.

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt upgrade openssh-client openssh-server
```

On Fedora and RHEL-based systems:

```bash
sudo dnf upgrade openssh
```

On Arch Linux:

```bash
sudo pacman -Syu openssh
```

Review distribution security advisories and apply security updates regularly.

#### Understanding SSH Security Best Practices

A secure SSH deployment should follow these principles:

1. Use SSH protocol version 2.
2. Prefer modern key-based authentication.
3. Use strong passphrases to protect private keys.
4. Disable direct root login when possible.
5. Disable password authentication after verifying key-based access.
6. Restrict access to trusted users and networks.
7. Protect SSH private keys with appropriate permissions.
8. Verify server host keys before trusting them.
9. Monitor authentication logs for suspicious activity.
10. Keep OpenSSH updated.
11. Disable unnecessary forwarding and authentication features.
12. Maintain an alternative recovery method before changing remote access settings.

#### Summary

| Command or File | Purpose |
|---|---|
| `ssh` | Connects to remote systems. |
| `sshd` | SSH server daemon. |
| `ssh-keygen` | Generates SSH key pairs. |
| `ssh-copy-id` | Installs a public key on a remote account. |
| `ssh-agent` | Holds decrypted private keys temporarily. |
| `ssh-add` | Adds or removes keys from an SSH agent. |
| `ssh-keyscan` | Collects public host keys from servers. |
| `~/.ssh/config` | Stores user-specific SSH client settings. |
| `~/.ssh/known_hosts` | Stores previously trusted server host keys. |
| `~/.ssh/authorized_keys` | Stores public keys authorized for an account. |
| `/etc/ssh/sshd_config` | Main SSH server configuration file. |
| `sshd -t` | Validates SSH server configuration syntax. |
| `sshd -T` | Displays effective SSH server configuration. |
| `journalctl -u sshd` | Displays SSH server logs on systemd systems. |
| `Fail2ban` | Helps block repeated suspicious authentication attempts. |

#### Additional Resources

- [OpenSSH Official Website](https://www.openssh.com/)
- [OpenSSH Manual Pages](https://man.openbsd.org/ssh)
- [OpenSSH Server Configuration Manual](https://man.openbsd.org/sshd_config)
- [OpenSSH Client Configuration Manual](https://man.openbsd.org/ssh_config)
- [OpenSSH Key Generation Manual](https://man.openbsd.org/ssh-keygen)
- [Ubuntu OpenSSH Server Documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Fail2ban Documentation](https://www.fail2ban.org/)

---


## Network File Transfer

Network file transfer is an essential part of Linux system administration. It allows administrators and users to move files between local and remote systems, synchronize directories, distribute backups, and manage remote storage.

Linux provides several tools and protocols for transferring files over a network.

Some tools use SSH to provide encrypted communication, while others use separate protocols with different security characteristics.

The most commonly used tools include:

- `scp` — Copies files securely over SSH.
- `sftp` — Provides interactive file transfer over SSH.
- `rsync` — Synchronizes files and directories efficiently.
- `ftp` — Transfers files using the File Transfer Protocol.
- `tftp` — Provides a lightweight file transfer mechanism using UDP.

Understanding their differences helps administrators choose the appropriate tool for different environments.

### Transferring Files with SCP

**SCP (Secure Copy Protocol)** is a command-line utility used to transfer files between local and remote systems.

It uses SSH for authentication and encrypted communication.

SCP is commonly used to:

- Upload files to remote Linux servers.
- Download files from remote systems.
- Copy directories recursively.
- Transfer configuration files.
- Distribute scripts and application files.
- Move files between remote machines.

Modern OpenSSH `scp` uses SFTP over SSH by default. The legacy SCP protocol can still be selected with the `-O` option for compatibility with older servers.

#### Understanding SCP Architecture

SCP transfers files through an SSH connection.

The general architecture is:

```text
+---------------------+          +---------------------+
|                     |          |                     |
|    Local Machine    |  SSH     |   Remote Machine    |
|                     | =======> |                     |
|                     |          |                     |
|      SCP Client     |          |      SSH Server     |
|                     |          |                     |
+---------------------+          +---------------------+
```

The client establishes an SSH connection, authenticates the remote account, and transfers the requested files.

The transfer is encrypted during transmission.

#### Understanding SCP Command Syntax

The general syntax is:

```bash
scp [options] source destination
```

The source and destination can be local paths or remote paths.

A remote path normally follows this format:

```text
username@hostname:/path/to/file
```

For example:

```text
admin@192.168.1.100:/home/admin/file.txt
```

The command can transfer files in either direction.

#### Copying a Local File to a Remote Server

To upload a local file to a remote server:

```bash
scp file.txt username@192.168.1.100:/home/username/
```

This command transfers `file.txt` into the remote user's home directory.

To specify a different destination filename:

```bash
scp file.txt username@192.168.1.100:/home/username/backup.txt
```

The remote file will be saved as `backup.txt`.

#### Copying a Remote File to the Local System

To download a file from a remote server:

```bash
scp username@192.168.1.100:/home/username/file.txt .
```

The dot (`.`) represents the current working directory.

To save the downloaded file under a different name:

```bash
scp username@192.168.1.100:/home/username/file.txt ./downloaded.txt
```

#### Copying Directories with SCP

By default, SCP transfers individual files.

To copy an entire directory and its contents, use the recursive option `-r`.

Example:

```bash
scp -r project/ username@192.168.1.100:/home/username/
```

This copies the local `project` directory to the remote system.

To download a remote directory:

```bash
scp -r username@192.168.1.100:/home/username/project/ .
```

Recursive copying is useful for transferring application directories, configuration collections, and project files.

#### Specifying a Different SSH Port

If the remote SSH server listens on a non-default port, use `-P`.

Example:

```bash
scp -P 2222 file.txt username@192.168.1.100:/home/username/
```

Note that SCP uses uppercase `-P` for the port option, while the SSH command uses lowercase `-p`.

#### Using a Specific SSH Private Key

To authenticate using a specific private key:

```bash
scp -i ~/.ssh/id_ed25519 file.txt username@192.168.1.100:/home/username/
```

This is useful when different remote systems require different SSH keys.

#### Preserving File Attributes

The `-p` option preserves file modification times, access times, and file mode bits where possible.

Example:

```bash
scp -p file.txt username@192.168.1.100:/home/username/
```

This can be useful when transferring files where timestamps and permissions matter.

However, ownership and other metadata are not necessarily preserved.

#### Limiting Transfer Bandwidth

The `-l` option limits the transfer bandwidth.

The value is specified in Kbit/s.

Example:

```bash
scp -l 1000 large-file.iso username@192.168.1.100:/home/username/
```

This limits the transfer rate to approximately 1000 Kbit/s.

Bandwidth limiting is useful when file transfers should not consume all available network capacity.

#### Displaying Transfer Progress

SCP normally displays transfer progress automatically when connected to a terminal.

Example:

```bash
scp large-file.iso username@192.168.1.100:/home/username/
```

The output includes information such as:

- Transferred data.
- Transfer percentage.
- Transfer speed.
- Estimated remaining time.

The `-q` option suppresses progress and diagnostic messages:

```bash
scp -q file.txt username@192.168.1.100:/home/username/
```

#### Copying Files Between Two Remote Systems

SCP can also transfer files between two remote systems.

Example:

```bash
scp user1@192.168.1.100:/home/user1/file.txt \
    user2@192.168.1.200:/home/user2/
```

Depending on the OpenSSH version and configuration, this may use the local machine as a data relay or use a direct connection between the remote systems.

When remote-to-remote transfer behavior matters, review the `-3` and `-R` options in the local `scp` manual.

#### Understanding Important SCP Options

| Option | Description |
|---|---|
| `-r` | Copies directories recursively. |
| `-P` | Specifies the remote SSH port. |
| `-i` | Specifies a private key file. |
| `-p` | Preserves modification times, access times, and mode bits. |
| `-q` | Suppresses progress and diagnostic messages. |
| `-v` | Enables verbose debugging output. |
| `-C` | Enables compression during transfer. |
| `-l` | Limits transfer bandwidth in Kbit/s. |
| `-3` | Uses the local machine as a relay for remote-to-remote transfers. |
| `-O` | Uses the legacy SCP protocol instead of SFTP. |

#### Understanding SCP Limitations

Although SCP is convenient, it has some limitations:

- It does not provide an interactive remote file browser.
- It does not perform directory synchronization.
- It does not efficiently identify and transfer only changed file portions in the same way as rsync.
- It does not provide built-in resume functionality for interrupted transfers.
- It is less suitable for complex file management operations.

For interactive transfers, SFTP is often more convenient.

For repeated synchronization and backups, rsync is generally more suitable.

### Transferring Files with SFTP

**SFTP (SSH File Transfer Protocol)** is a secure file transfer protocol that operates over SSH.

It provides an interactive interface for managing files on remote systems.

Unlike traditional FTP, SFTP encrypts authentication credentials and file transfers through the SSH connection.

SFTP is commonly used for:

- Uploading and downloading files.
- Browsing remote directories.
- Creating and removing directories.
- Renaming files.
- Changing file permissions.
- Managing remote files interactively.
- Automating file transfers through batch commands.

#### Understanding SFTP Architecture

SFTP uses an SSH connection between the client and server.

```text
+---------------------+          +---------------------+
|                     |          |                     |
|    Local Machine    |  SSH     |   Remote Machine    |
|                     | =======> |                     |
|                     |          |                     |
|     SFTP Client     |          |    SFTP Subsystem   |
|                     |          |                     |
+---------------------+          +---------------------+
```

The client requests file operations through the SFTP subsystem provided by the SSH server.

SFTP is not simply FTP running over an encrypted connection. It is a separate protocol with its own commands and request-response model.

#### Understanding SFTP Command Syntax

The general syntax is:

```bash
sftp [options] [user@]hostname
```

Connect to a remote server:

```bash
sftp username@192.168.1.100
```

Specify a different SSH port:

```bash
sftp -P 2222 username@192.168.1.100
```

Specify a private key:

```bash
sftp -i ~/.ssh/id_ed25519 username@192.168.1.100
```

After successful authentication, an interactive SFTP prompt appears:

```text
sftp>
```

Commands can now be executed to manage remote files.

#### Navigating Remote Directories

SFTP provides commands similar to common Linux filesystem commands.

Display the remote working directory:

```bash
pwd
```

Display the local working directory:

```bash
lpwd
```

List remote directory contents:

```bash
ls
```

List local directory contents:

```bash
lls
```

Change the remote working directory:

```bash
cd /home/username/documents
```

Change the local working directory:

```bash
lcd /home/localuser/files
```

Display detailed remote file information:

```bash
ls -l
```

These commands make it possible to work with local and remote directories in the same session.

#### Uploading Files with SFTP

The `put` command uploads a local file to the remote system.

Example:

```bash
put file.txt
```

Upload a file to a specific remote directory:

```bash
put file.txt /home/username/documents/
```

Upload a file using a different remote filename:

```bash
put report.txt /home/username/documents/backup.txt
```

#### Downloading Files with SFTP

The `get` command downloads a remote file to the local system.

Example:

```bash
get file.txt
```

Download a file to a specific local directory:

```bash
get /home/username/documents/report.txt /home/localuser/downloads/
```

Rename the local copy during download:

```bash
get /home/username/report.txt downloaded-report.txt
```

#### Transferring Multiple Files

SFTP supports wildcard patterns for transferring multiple files.

Upload all text files:

```bash
mput *.txt
```

Download all log files:

```bash
mget *.log
```

Depending on the client, wildcard expansion and interactive confirmation behavior may vary.

Use `-r` with `get` or `put` to transfer directories recursively:

```bash
put -r project/
```

```bash
get -r /home/username/project/
```

Recursive transfer support depends on the SFTP client implementation.

#### Managing Remote Directories

SFTP provides commands for creating and removing directories.

Create a remote directory:

```bash
mkdir backups
```

Remove an empty remote directory:

```bash
rmdir old-backups
```

Change the remote working directory:

```bash
cd backups
```

List its contents:

```bash
ls -la
```

#### Managing Remote Files

SFTP also supports basic file management operations.

Rename a remote file:

```bash
rename old.txt new.txt
```

Remove a remote file:

```bash
rm unwanted.txt
```

Display remote file information:

```bash
ls -l file.txt
```

Change remote file permissions:

```bash
chmod 644 file.txt
```

Change the remote file modification time:

```bash
touch file.txt
```

The exact set of supported operations depends on the server's SFTP implementation and permissions.

#### Understanding SFTP Local and Remote Commands

SFTP distinguishes between commands that operate on remote files and commands that operate on local files.

| Command | Description |
|---|---|
| `pwd` | Displays the remote working directory. |
| `lpwd` | Displays the local working directory. |
| `ls` | Lists remote files. |
| `lls` | Lists local files. |
| `cd` | Changes the remote directory. |
| `lcd` | Changes the local directory. |
| `put` | Uploads files. |
| `get` | Downloads files. |
| `mkdir` | Creates a remote directory. |
| `rmdir` | Removes a remote directory. |
| `rename` | Renames a remote file. |
| `rm` | Removes a remote file. |
| `chmod` | Changes remote file permissions. |
| `help` | Displays available commands. |
| `exit` | Closes the SFTP session. |

#### Using SFTP in Batch Mode

SFTP supports batch mode, which allows multiple operations to be executed automatically.

Create a batch file:

```bash
nano sftp-commands.txt
```

Example contents:

```text
cd /home/username
lcd /home/localuser/files
put report.txt
get backup.tar.gz
ls -l
bye
```

Execute the batch file:

```bash
sftp -b sftp-commands.txt username@192.168.1.100
```

Batch mode is useful for scheduled transfers and simple automation.

For sensitive environments, protect batch files and avoid embedding passwords or private credentials in them.

#### Understanding SFTP Security

SFTP inherits SSH security features.

Important security characteristics include:

- Encrypted authentication.
- Encrypted file transfers.
- Server host key verification.
- Public-key authentication support.
- Access controlled by remote user permissions.
- Optional restrictions through SSH server configuration.

An SFTP user does not automatically receive access to every directory on the remote server.

Access depends on the user's filesystem permissions and the server's configuration.

#### Restricting Users to SFTP Access

Administrators can configure accounts that are allowed to transfer files without receiving a normal interactive shell.

For example, OpenSSH supports the `internal-sftp` subsystem.

A restricted group can be created:

```bash
sudo groupadd sftpusers
```

Add a user to the group:

```bash
sudo usermod -aG sftpusers username
```

An administrator can configure a matching rule in `/etc/ssh/sshd_config`:

```text
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    DisableForwarding yes
    PermitTTY no
```

For chroot-based SFTP access, the chroot directory must satisfy OpenSSH ownership and permission requirements.

A typical structure is:

```text
/srv/sftp/
└── username/
    └── uploads/
```

The chroot directory and its parent directories must be owned by root and must not be writable by the restricted user.

The user should receive write access only to an appropriate subdirectory such as `uploads`.

Example:

```bash
sudo mkdir -p /srv/sftp/username/uploads
sudo chown root:root /srv/sftp/username
sudo chmod 755 /srv/sftp/username
sudo chown username:sftpusers /srv/sftp/username/uploads
sudo chmod 750 /srv/sftp/username/uploads
```

Validate the SSH configuration before applying changes:

```bash
sudo sshd -t
```

Test the restricted account using a separate connection.

#### Understanding SFTP Limitations

SFTP provides secure and flexible file management, but it is not always the best choice for every transfer scenario.

Its limitations include:

- It does not automatically synchronize directories.
- It does not provide the same delta-transfer capabilities as rsync.
- Large batch workflows can become difficult to maintain.
- Transfer resumption and advanced synchronization features depend on the client implementation.

For advanced synchronization, rsync is often a better choice.

### Synchronizing Files with rsync

**Rsync** is a powerful utility used to synchronize files and directories between local and remote systems.

It is widely used for backups, replication, file distribution, and server synchronization.

Unlike simple file-copying tools, rsync can detect differences between source and destination files and transfer only the necessary data.

Its efficient transfer algorithm can reduce network traffic, especially when synchronizing large files that have changed only partially.

Rsync supports local transfers as well as remote transfers over SSH or compatible remote shells and daemons.

#### Understanding How Rsync Works

Rsync compares source and destination files to determine what needs to be transferred.

Its main capabilities include:

- Efficient file synchronization.
- Recursive directory copying.
- Preservation of file attributes.
- Partial and interrupted transfer handling.
- Deletion of destination files when explicitly requested.
- Exclusion and inclusion rules.
- Compression during transfer.
- Remote synchronization through SSH.
- Dry-run operations for previewing changes.

A simplified architecture looks like this:

```text
+----------------------+          +----------------------+
|                      |          |                      |
|    Source System     |  SSH     |  Destination System  |
|                      | =======> |                      |
|                      |          |                      |
|       rsync          |          |       rsync          |
|                      |          |                      |
+----------------------+          +----------------------+
```

For remote transfers, rsync normally needs to be installed on both systems.

#### Understanding Rsync Command Syntax

The general syntax is:

```bash
rsync [options] source destination
```

Both source and destination can be local paths or remote paths.

A remote destination generally follows this format:

```text
username@hostname:/path/to/directory/
```

For example:

```text
admin@192.168.1.100:/home/admin/backups/
```

#### Synchronizing Local Directories

Rsync can synchronize two directories on the same machine.

Example:

```bash
rsync -av source/ destination/
```

This copies the contents of `source` into `destination`.

The commonly used options are:

- `-a`: Archive mode.
- `-v`: Verbose output.

Archive mode is equivalent to a collection of options that preserve common file attributes, including recursion, symbolic links, permissions, modification times, group and owner information where permitted, and device or special files where supported.

It does not preserve every possible filesystem attribute by default.

#### Understanding Trailing Slashes

The trailing slash in an rsync source path is important.

Compare:

```bash
rsync -av source destination/
```

And:

```bash
rsync -av source/ destination/
```

The first command copies the `source` directory itself into `destination`.

The second command copies the contents of `source` directly into `destination`.

For example:

```text
source/
├── file1.txt
└── file2.txt
```

Using:

```bash
rsync -av source/ destination/
```

Produces:

```text
destination/
├── file1.txt
└── file2.txt
```

Using:

```bash
rsync -av source destination/
```

Produces:

```text
destination/
└── source/
    ├── file1.txt
    └── file2.txt
```

Understanding this difference prevents accidental directory nesting.

#### Synchronizing Files to a Remote Server

To synchronize a local directory with a remote server:

```bash
rsync -av project/ username@192.168.1.100:/home/username/project/
```

This transfers the contents of the local `project` directory to the remote destination.

Rsync uses SSH for the remote connection when a remote shell is specified.

#### Synchronizing Files from a Remote Server

To download files from a remote system:

```bash
rsync -av username@192.168.1.100:/home/username/backups/ ./backups/
```

This synchronizes the remote directory contents into the local `backups` directory.

#### Using Rsync with a Different SSH Port

If the remote SSH server uses a non-default port, specify the SSH command through `-e`.

Example:

```bash
rsync -av -e "ssh -p 2222" project/ username@192.168.1.100:/home/username/project/
```

To use a specific private key:

```bash
rsync -av -e "ssh -i ~/.ssh/id_ed25519" \
    project/ username@192.168.1.100:/home/username/project/
```

#### Understanding Rsync Archive Mode

The `-a` option enables archive mode.

It is equivalent to:

```text
-rlptgoD
```

These options represent:

| Option | Description |
|---|---|
| `-r` | Recursively copies directories. |
| `-l` | Preserves symbolic links as links. |
| `-p` | Preserves permissions. |
| `-t` | Preserves modification times. |
| `-g` | Preserves group information where permitted. |
| `-o` | Preserves owner information where permitted. |
| `-D` | Preserves device and special files where permitted. |

Archive mode does not automatically preserve hard links, access control lists, or extended attributes.

Additional options can be used when those attributes are required.

For example:

```bash
rsync -aHAX source/ destination/
```

Where:

- `-H` preserves hard links.
- `-A` preserves ACLs.
- `-X` preserves extended attributes.

These options may require additional privileges and filesystem support.

#### Understanding Rsync Dry Run

The `--dry-run` option previews what rsync would do without performing the actual transfer.

Example:

```bash
rsync -av --dry-run source/ destination/
```

This is particularly useful before executing synchronization commands that modify or delete destination files.

It allows administrators to inspect the planned changes.

#### Deleting Files from the Destination

The `--delete` option removes destination files that do not exist in the source.

Example:

```bash
rsync -av --delete source/ destination/
```

This makes the destination directory more closely match the source.

However, this option can permanently remove important files.

Always inspect the planned changes first:

```bash
rsync -av --delete --dry-run source/ destination/
```

Only execute the real synchronization after verifying the output.

Be especially careful with incorrect source and destination paths, empty source directories, and trailing slashes.

#### Excluding Files and Directories

The `--exclude` option prevents selected files or directories from being transferred.

Example:

```bash
rsync -av --exclude='*.log' source/ destination/
```

This excludes files ending in `.log`.

Exclude a specific directory:

```bash
rsync -av --exclude='cache/' source/ destination/
```

Multiple exclusions can be specified:

```bash
rsync -av \
    --exclude='*.log' \
    --exclude='cache/' \
    --exclude='tmp/' \
    source/ destination/
```

This is useful when synchronizing application directories without transferring temporary files or unnecessary logs.

#### Using Include and Exclude Rules

Rsync supports both inclusion and exclusion patterns.

Example:

```bash
rsync -av \
    --include='*/' \
    --include='*.conf' \
    --exclude='*' \
    source/ destination/
```

This example includes directories and configuration files while excluding other files.

Rule ordering matters because rsync evaluates filter rules in sequence.

Complex filter patterns should be tested using `--dry-run`.

#### Compressing Data During Transfer

The `-z` option enables compression during transfer.

Example:

```bash
rsync -avz project/ username@192.168.1.100:/home/username/project/
```

Compression can reduce network traffic when transferring compressible data over slower connections.

However, it consumes CPU resources and may provide little benefit for already-compressed files such as:

- ZIP archives.
- JPEG images.
- MP4 videos.
- Compressed backups.

#### Displaying Transfer Progress

Use `--progress` to display information about transferred files.

Example:

```bash
rsync -av --progress large-files/ username@192.168.1.100:/home/username/large-files/
```

For an overall transfer summary:

```bash
rsync -av --info=progress2 source/ destination/
```

The `--info=progress2` option is supported by modern rsync versions.

#### Resuming Interrupted Transfers

Rsync can avoid retransmitting unchanged data when a synchronization is repeated.

For partially transferred large files, `--partial` keeps incomplete destination files rather than deleting them.

Example:

```bash
rsync -av --partial large-file.iso username@192.168.1.100:/home/username/
```

To use a temporary partial-file directory:

```bash
rsync -av --partial-dir=.rsync-partial \
    large-file.iso username@192.168.1.100:/home/username/
```

Rerunning the command can reuse existing partial data where applicable.

The `--append-verify` option is another specialized option for continuing files that are being appended to, but it should be used only when the source and destination semantics are understood.

#### Limiting Rsync Bandwidth

The `--bwlimit` option limits transfer bandwidth.

Example:

```bash
rsync -av --bwlimit=1000 source/ destination/
```

The value is specified in KiB/s in modern rsync versions.

This can help prevent large synchronization tasks from consuming all available network bandwidth.

#### Using Rsync in Backup Operations

Rsync is frequently used to create backups of important directories.

Example:

```bash
rsync -av /home/username/ /mnt/backup/username/
```

To synchronize a directory with a remote backup server:

```bash
rsync -av /home/username/ \
    backupuser@192.168.1.100:/backups/username/
```

For backups that need to preserve ownership and system metadata, consider running rsync with appropriate privileges and using additional options where required.

A backup strategy should also account for:

- File permissions.
- Ownership.
- Symbolic links.
- ACLs and extended attributes.
- Deleted or modified files.
- Backup retention.
- Restoration testing.

Rsync synchronization alone is not necessarily a complete backup strategy. A mirror can reproduce accidental deletions or corrupted files.

#### Understanding Rsync Daemon Mode

Rsync can operate through SSH or through its own daemon protocol.

In daemon mode, the rsync server listens for incoming connections, commonly on TCP port `873`.

A daemon can expose named modules that define accessible directories and permissions.

Example connection:

```bash
rsync -av /local/data/ rsync://backup.example.com/module/
```

A daemon module can also be addressed using:

```text
rsync://server/module/
```

The server configuration is commonly stored in:

```text
/etc/rsyncd.conf
```

Example configuration:

```ini
uid = nobody
gid = nogroup
use chroot = yes
read only = yes

[backups]
    path = /srv/backups
    comment = Backup Storage
    list = yes
```

The `uid` and `gid` values vary by distribution.

Rsync daemon mode can be useful for dedicated synchronization servers, but it requires careful network access control and authentication configuration.

For sensitive transfers, rsync over SSH is generally easier to secure.

#### Understanding Important Rsync Options

| Option | Description |
|---|---|
| `-a` | Enables archive mode. |
| `-v` | Displays detailed output. |
| `-r` | Copies directories recursively. |
| `-z` | Compresses data during transfer. |
| `-h` | Displays human-readable numbers. |
| `-n` | Performs a dry run. |
| `--delete` | Removes destination files missing from the source. |
| `--exclude` | Excludes matching files or directories. |
| `--include` | Includes matching files or directories. |
| `--progress` | Displays per-file transfer progress. |
| `--info=progress2` | Displays overall transfer progress. |
| `--partial` | Keeps partially transferred files. |
| `--partial-dir` | Stores partial files in a specified directory. |
| `--bwlimit` | Limits transfer bandwidth. |
| `-e` | Specifies the remote shell command. |
| `-H` | Preserves hard links. |
| `-A` | Preserves ACLs. |
| `-X` | Preserves extended attributes. |
| `--checksum` | Uses checksums to determine whether files differ. |

#### Understanding Rsync Limitations

Rsync is powerful, but it has some important considerations:

- It is not a real-time synchronization service by default.
- It does not automatically provide versioned backups.
- `--delete` can remove destination data.
- Preserving ownership and special metadata may require root privileges.
- File synchronization over a network depends on compatible rsync versions and remote access.
- Synchronization does not automatically protect against ransomware or accidental source deletion.

For reliable backups, combine rsync with versioning, snapshots, retention policies, and regular restore tests.

### Understanding FTP and TFTP

FTP and TFTP are older file transfer protocols that are still encountered in certain Linux environments.

Although both protocols transfer files over networks, they have different designs, capabilities, and security characteristics.

FTP provides a more complete file management protocol, while TFTP is a lightweight protocol commonly used in specialized network environments.

Neither protocol provides encryption by default.

#### Understanding FTP

**FTP (File Transfer Protocol)** is a network protocol designed to transfer files between a client and a server.

It operates over TCP and uses separate connections for control and data communication.

FTP is commonly associated with:

- Uploading files to remote servers.
- Downloading files from remote servers.
- Managing remote directories.
- Listing remote files.
- Publishing website content.
- Transferring files in older network environments.

FTP normally uses TCP port `21` for the control connection.

The data connection behavior depends on whether active or passive mode is used.

#### Understanding FTP Architecture

FTP uses two separate communication channels:

1. Control connection.
2. Data connection.

The control connection carries commands and responses.

The data connection carries file contents and directory listings.

```text
+------------------+             +------------------+
|                  |  TCP 21     |                  |
|   FTP Client     | ----------> |   FTP Server     |
|                  |  Control    |                  |
|                  |             |                  |
|                  |  Data       |                  |
|                  | <---------> |                  |
+------------------+             +------------------+
```

The separation of control and data connections is an important characteristic of FTP.

#### Understanding Active FTP

In active FTP, the client opens a control connection to the server.

The server then initiates the data connection back to the client.

The typical sequence is:

1. The client connects to the server's TCP port 21.
2. The client sends a `PORT` command containing its data endpoint.
3. The server initiates a data connection from its TCP port 20 to the client.

Active FTP can cause problems when the client is behind a firewall or NAT because the server needs to establish an inbound connection to the client.

#### Understanding Passive FTP

In passive FTP, the client initiates both the control and data connections.

The typical sequence is:

1. The client connects to TCP port 21.
2. The client sends a `PASV` or `EPSV` command.
3. The server provides a data endpoint.
4. The client opens a second connection to that endpoint.

Passive mode is generally easier to use through client-side NAT and firewalls because the client initiates both connections.

However, the server firewall must allow the configured passive data port range.

#### Understanding FTP Commands

FTP uses a set of commands to manage files and sessions.

| Command | Description |
|---|---|
| `USER` | Specifies the username. |
| `PASS` | Supplies the password. |
| `LIST` | Lists directory contents. |
| `RETR` | Downloads a file. |
| `STOR` | Uploads a file. |
| `CWD` | Changes the working directory. |
| `PWD` | Displays the current directory. |
| `MKD` | Creates a directory. |
| `RMD` | Removes a directory. |
| `DELE` | Deletes a file. |
| `RNFR` | Specifies a file to rename. |
| `RNTO` | Completes a rename operation. |
| `QUIT` | Closes the FTP session. |

These commands represent common FTP protocol operations.

#### Connecting to an FTP Server

A command-line FTP client may be installed separately.

On Debian and Ubuntu:

```bash
sudo apt install ftp
```

On Fedora:

```bash
sudo dnf install ftp
```

Package availability and client implementations vary by distribution.

Connect to a server:

```bash
ftp ftp.example.com
```

Alternatively, some clients accept:

```bash
ftp 192.168.1.100
```

After connecting, the client may request a username and password.

#### Working with FTP Commands

Display the remote working directory:

```text
pwd
```

List remote files:

```text
ls
```

Change the remote directory:

```text
cd uploads
```

Download a file:

```text
get report.txt
```

Upload a file:

```text
put report.txt
```

Download multiple files:

```text
mget *.txt
```

Upload multiple files:

```text
mput *.txt
```

Create a remote directory:

```text
mkdir backups
```

Delete a remote file:

```text
delete old-file.txt
```

Close the FTP session:

```text
quit
```

Exact command availability and behavior depend on the FTP client.

#### Understanding FTP Transfer Modes

FTP supports two common data transfer modes:

**1. ASCII Mode**

ASCII mode is intended for text files.

It may convert line endings between different operating systems.

Example:

```text
ascii
```

**2. Binary Mode**

Binary mode transfers file contents without text conversion.

Example:

```text
binary
```

Binary mode should be used for files such as:

- Images.
- Executable programs.
- Compressed archives.
- Videos.
- Documents with binary content.

Many modern FTP clients automatically select an appropriate transfer mode.

#### Understanding FTP Security Risks

Traditional FTP does not encrypt its control or data connections.

This means that:

- Usernames may be transmitted in plain text.
- Passwords may be transmitted in plain text.
- File contents may be visible to network observers.
- Commands and transferred information may be intercepted or modified.

Traditional FTP should not be used for sensitive data over untrusted networks.

Safer alternatives include:

- SFTP over SSH.
- FTPS, which adds TLS encryption to FTP.
- Rsync over SSH.
- HTTPS-based file transfer services.

#### Understanding FTPS

**FTPS (FTP Secure)** extends FTP with TLS encryption.

It provides encrypted authentication and data transfer when correctly configured.

There are two common FTPS modes:

| Mode | Description |
|---|---|
| Explicit FTPS | The client connects to the normal FTP control port and requests TLS. |
| Implicit FTPS | TLS is expected immediately when the connection is established, commonly on TCP port 990. |

Explicit FTPS commonly starts on TCP port 21.

FTPS still uses FTP's separate control and data connections, so firewall configuration can be more complicated than SFTP.

FTPS and SFTP are different protocols and should not be confused.

#### Understanding TFTP

**TFTP (Trivial File Transfer Protocol)** is a lightweight file transfer protocol designed for simple operations.

Unlike FTP, TFTP does not provide a full interactive file management environment.

It is commonly used in:

- Network device boot processes.
- PXE network boot environments.
- Firmware distribution.
- Router and switch configuration environments.
- Embedded systems.
- Specialized provisioning workflows.

TFTP normally uses UDP port `69` for its initial request.

After the initial request, the client and server exchange data using transfer identifiers and dynamically selected UDP ports.

#### Understanding TFTP Architecture

TFTP uses a simple request-response mechanism.

The client sends a request to the server, and the server responds using a transfer-specific UDP endpoint.

```text
+------------------+             +------------------+
|                  |  UDP 69     |                  |
|   TFTP Client    | ----------> |   TFTP Server    |
|                  |             |                  |
|                  |  UDP Data   |                  |
|                  | <---------> |                  |
+------------------+             +------------------+
```

Unlike FTP, TFTP does not establish a persistent TCP control connection.

It uses UDP and a relatively small set of operations.

#### Understanding TFTP Operations

TFTP provides five basic operation types:

| Operation | Description |
|---|---|
| RRQ | Read Request, used to download a file. |
| WRQ | Write Request, used to upload a file. |
| DATA | Transfers file data blocks. |
| ACK | Acknowledges received data blocks. |
| ERROR | Reports transfer errors. |

A simplified file transfer process works as follows:

1. The client sends an RRQ or WRQ request.
2. The server responds with the requested operation.
3. Data is transferred in blocks.
4. The receiving side acknowledges each block.
5. The transfer completes after the final data block is acknowledged.

TFTP includes retransmission behavior when acknowledgments are not received.

#### Understanding TFTP Limitations

TFTP is intentionally simple and has significant limitations:

- No built-in user authentication.
- No encryption.
- No directory listing operation.
- No general-purpose remote file management.
- Limited error handling compared with more advanced protocols.
- UDP-based transfer behavior.
- No built-in protection against unauthorized file access.

TFTP should generally be restricted to trusted, isolated, or tightly controlled networks.

It should not be exposed unnecessarily to the public Internet.

#### Installing a TFTP Client

On Debian and Ubuntu:

```bash
sudo apt install tftp-hpa
```

On Fedora-based systems, the package name and availability may differ.

Check the installed client:

```bash
tftp --help
```

Some TFTP clients provide an interactive prompt.

Connect to a server:

```bash
tftp 192.168.1.100
```

Download a file:

```text
get firmware.bin
```

Upload a file:

```text
put firmware.bin
```

Exit the client:

```text
quit
```

The exact syntax depends on the installed TFTP implementation.

#### Understanding FTP and TFTP Ports

| Protocol | Transport | Default Port | Purpose |
|---|---|---|---|
| FTP Control | TCP | 21 | Commands and session management. |
| FTP Active Data | TCP | 20 | Common active-mode data connection. |
| FTPS Explicit | TCP | 21 | FTP control connection upgraded to TLS. |
| FTPS Implicit | TCP | 990 | Common implicit TLS control port. |
| SFTP | TCP | 22 | File transfer over SSH by default. |
| TFTP | UDP | 69 | Initial TFTP request port. |
| Rsync Daemon | TCP | 873 | Native rsync daemon connections. |

FTP passive data connections use a configured range of TCP ports rather than a single universal port.

TFTP also uses dynamically selected UDP transfer ports after the initial request.

#### Comparing File Transfer Protocols

| Feature | SCP | SFTP | Rsync | FTP | TFTP |
|---|---|---|---|---|---|
| Encryption | Yes, through SSH | Yes, through SSH | Through SSH when configured | No, traditional FTP | No |
| Authentication | SSH authentication | SSH authentication | SSH or daemon authentication | FTP authentication | No built-in authentication |
| Transport | SSH | SSH | SSH or TCP daemon protocol | TCP | UDP |
| Directory Operations | Basic copying | Interactive management | Synchronization | Full file management | Very limited |
| Synchronization | No | No built-in synchronization | Yes | No built-in synchronization | No |
| Compression | Optional | Implementation-dependent | Yes | Client/server-dependent | No |
| Typical Use | Simple secure copying | Interactive secure transfer | Backups and synchronization | Legacy file transfer | Network boot and embedded systems |

#### Choosing the Right File Transfer Tool

The appropriate tool depends on the task.

**Use SCP when:**

- You need to copy a file quickly.
- You want a simple command-line transfer.
- You need to upload or download a directory.
- You already have SSH access to the remote server.

**Use SFTP when:**

- You need to browse remote directories.
- You need to upload and download multiple files interactively.
- You want to manage remote files through an encrypted connection.
- You need restricted file-transfer-only accounts.

**Use Rsync when:**

- You need to synchronize directories.
- You want to transfer only changed data.
- You are creating backups.
- You need exclusion rules and detailed transfer options.
- You need repeated transfers between systems.

**Use FTP or FTPS when:**

- You must interact with an existing FTP-based service.
- A legacy application requires FTP.
- You need compatibility with an established file transfer infrastructure.

Prefer FTPS over unencrypted FTP when FTP compatibility is required and secure transport is available.

**Use TFTP when:**

- You are working with network boot infrastructure.
- A network device requires TFTP.
- You are transferring files in a controlled embedded or provisioning environment.

Avoid using TFTP for general-purpose sensitive file transfers.

#### Best Practices for Network File Transfers

1. Prefer SSH-based transfer tools for secure file operations.
2. Verify remote host identities before trusting new SSH connections.
3. Protect private keys with strong permissions and passphrases.
4. Use rsync dry runs before destructive synchronization operations.
5. Be careful with `rsync --delete`.
6. Verify file integrity when transferring important data.
7. Avoid traditional FTP and TFTP over untrusted networks.
8. Restrict file transfer services to authorized users and networks.
9. Monitor transfer logs and investigate unexpected access.
10. Test backup restoration rather than assuming synchronization guarantees recoverability.

#### Summary

Linux provides several tools for transferring and synchronizing files across networks.

`scp` is useful for simple secure file copying, `sftp` provides interactive remote file management, and `rsync` offers efficient synchronization and backup capabilities.

FTP and TFTP remain relevant in legacy and specialized environments, but their security limitations must be understood before using them.

Choosing the correct tool helps improve security, performance, and reliability in Linux network administration.

#### Additional Resources

- [OpenSSH Documentation](https://www.openssh.com/manual.html)
- [SCP Manual](https://man.openbsd.org/scp)
- [SFTP Manual](https://man.openbsd.org/sftp)
- [Rsync Official Website](https://rsync.samba.org/)
- [Rsync Manual](https://download.samba.org/pub/rsync/rsync.1)
- [RFC 959 - File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- [RFC 1350 - TFTP](https://www.rfc-editor.org/rfc/rfc1350)
- [RFC 4217 - Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217)

---


## Network Troubleshooting and Monitoring

Network troubleshooting and monitoring are essential skills for Linux system administrators and network engineers.

They help identify connectivity problems, investigate network failures, analyze traffic, monitor active connections, and detect unusual network behavior.

Linux provides several command-line utilities that allow administrators to inspect network interfaces, test connectivity, trace packet routes, analyze network traffic, and monitor bandwidth usage.

The most commonly used tools include:

- `ping` — Tests network connectivity and measures response time.
- `traceroute` — Identifies the network path to a destination.
- `ss` — Displays socket statistics and active network connections.
- `tcpdump` — Captures and analyzes network packets.
- `iftop` — Monitors bandwidth usage by connection.
- `nload` — Displays real-time network traffic.
- `vnstat` — Tracks network traffic over time.
- `ip` — Inspects network interfaces, addresses, and routes.

Understanding these tools makes it easier to diagnose network problems and maintain reliable Linux systems.

### Testing Connectivity with ping

The `ping` command is one of the simplest and most widely used network troubleshooting tools in Linux.

It tests whether a destination can be reached over an IP network by sending ICMP Echo Request messages and waiting for ICMP Echo Reply messages.

`ping` is commonly used to:

- Test connectivity between two systems.
- Check whether a remote host responds.
- Measure network round-trip time.
- Identify packet loss.
- Compare network latency.
- Investigate basic connectivity problems.
- Test connectivity to routers, gateways, and DNS servers.

#### Understanding ICMP

**ICMP (Internet Control Message Protocol)** is a network-layer protocol used by devices to exchange control and diagnostic information.

It is commonly used for reporting network errors and testing connectivity.

ICMP is different from TCP and UDP because it does not use transport-layer port numbers.

Common ICMP message types include:

| Message | Type | Description |
|---|---:|---|
| Echo Reply | 0 | Responds to an Echo Request. |
| Destination Unreachable | 3 | Indicates that a destination or network cannot be reached. |
| Redirect | 5 | Informs a host about a potentially better route. |
| Echo Request | 8 | Requests a response from a destination. |
| Time Exceeded | 11 | Indicates that a packet's TTL or hop limit expired. |

IPv6 uses ICMPv6, which provides similar diagnostic functions along with essential IPv6 operations such as Neighbor Discovery.

#### Understanding How ping Works

The `ping` command sends ICMP Echo Request packets to a destination.

If the destination receives the request and is configured to respond, it sends an ICMP Echo Reply.

The process looks like this:

```text
+------------------+                   +------------------+
|                  |                   |                  |
|   Local System   |                   |  Remote System   |
|                  |                   |                  |
|                  |  ICMP Echo Request|                  |
|                  | ----------------> |                  |
|                  |                   |                  |
|                  |  ICMP Echo Reply  |                  |
|                  | <---------------- |                  |
|                  |                   |                  |
+------------------+                   +------------------+
```

The time between sending the request and receiving the reply is called **Round-Trip Time (RTT)**.

RTT is commonly measured in milliseconds.

#### Testing Connectivity to an IP Address

To test connectivity to a remote IP address:

```bash
ping 8.8.8.8
```

This sends ICMP Echo Request packets to the destination.

On many Linux distributions, `ping` continues sending packets until interrupted.

Press:

```text
Ctrl + C
```

to stop the command.

The output usually contains:

- The destination address.
- The ICMP sequence number.
- The TTL value.
- The response time.
- Packet statistics.

Example output:

```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=24.5 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=23.8 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=117 time=24.1 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max/mdev = 23.8/24.1/24.5/0.3 ms
```

This indicates that all three packets received responses.

#### Testing Connectivity to a Hostname

`ping` can also test connectivity using a hostname.

Example:

```bash
ping google.com
```

Before sending packets, the system normally resolves the hostname into an IP address.

This makes `ping` useful for checking both basic network reachability and name resolution.

However, a failed hostname test does not necessarily mean that the destination is unreachable. DNS resolution itself may be the problem.

To distinguish DNS problems from IP connectivity problems, test both an IP address and a hostname.

#### Limiting the Number of Packets

Use `-c` to specify the number of packets to send.

Example:

```bash
ping -c 5 8.8.8.8
```

This sends five Echo Request packets and then exits.

This option is useful for automated scripts and quick connectivity checks.

#### Controlling the Packet Interval

By default, Linux `ping` commonly sends one packet per second.

Use `-i` to specify a different interval.

Example:

```bash
ping -i 2 8.8.8.8
```

This sends a packet every two seconds.

A shorter interval can generate more traffic.

Very small intervals may require root privileges and should be used carefully, especially on shared or production networks.

#### Setting Packet Size

The `-s` option specifies the number of data bytes in the ICMP Echo Request payload.

Example:

```bash
ping -s 1000 8.8.8.8
```

This sends packets containing 1000 bytes of ICMP payload.

The actual IP packet size is larger because it also includes IP and ICMP headers.

Changing packet size can help investigate fragmentation and Maximum Transmission Unit (MTU) problems.

#### Understanding TTL

TTL stands for **Time To Live** in IPv4.

It limits how many router hops a packet can traverse before being discarded.

Each router normally decreases the TTL by one.

When TTL reaches zero, the router discards the packet and may send an ICMP Time Exceeded message.

In IPv6, the equivalent field is called **Hop Limit**.

Example:

```bash
ping -t 64 8.8.8.8
```

This sets the IPv4 TTL value to 64.

The TTL value displayed in a ping reply is the remaining TTL in the response packet, not necessarily the original TTL selected by the remote host.

#### Testing IPv4 and IPv6 Connectivity

Use `-4` to force IPv4:

```bash
ping -4 google.com
```

Use `-6` to force IPv6:

```bash
ping -6 google.com
```

These commands help determine whether connectivity problems affect one IP version or both.

#### Understanding Packet Loss

Packet loss occurs when transmitted packets fail to reach their destination or their responses fail to return.

For example:

```text
5 packets transmitted, 4 received, 20% packet loss
```

This indicates that one out of five packets did not receive a response.

Possible causes include:

- Network congestion.
- Unstable wireless connections.
- Faulty network hardware.
- Routing problems.
- Firewall rules.
- Packet filtering.
- Overloaded network devices.
- ICMP rate limiting.

Packet loss observed by `ping` does not always mean that application traffic is being lost at the same rate. Some devices prioritize or limit ICMP responses.

#### Understanding Network Latency

Latency measures the time required for data to travel through a network.

The `ping` command reports round-trip time.

Important latency measurements include:

| Metric | Description |
|---|---|
| Minimum | Lowest observed round-trip time. |
| Average | Average round-trip time. |
| Maximum | Highest observed round-trip time. |
| Mdev | Mean deviation of the observed RTT values. |

High latency may result from:

- Long physical distances.
- Network congestion.
- Poor routing.
- Wireless interference.
- Overloaded routers.
- Slow network links.

#### Testing MTU and Fragmentation

The `-M` option can control IPv4 Path MTU Discovery behavior in Linux `ping`.

For example:

```bash
ping -M do -s 1472 8.8.8.8
```

This requests that the IPv4 packet not be fragmented.

With a 1472-byte ICMP payload and a 28-byte IPv4 and ICMP header combination, the total packet size is 1500 bytes.

If the path cannot carry that packet without fragmentation, the test may fail or report that fragmentation is needed.

You can test smaller sizes:

```bash
ping -M do -s 1400 8.8.8.8
```

This can help investigate Path MTU problems.

Some networks filter ICMP or handle fragmentation-related messages differently, so failed tests should be interpreted carefully.

#### Using ping in Scripts

`ping` can be used in shell scripts to check whether a host responds.

Example:

```bash
#!/bin/bash

HOST="8.8.8.8"

if ping -c 1 -W 2 "$HOST" > /dev/null 2>&1; then
    echo "$HOST is reachable."
else
    echo "$HOST is unreachable."
fi
```

Here:

- `-c 1` sends one packet.
- `-W 2` specifies a response timeout of two seconds.
- Output is redirected to `/dev/null`.
- The exit status determines whether the command succeeded.

This is useful for basic automated connectivity checks.

#### Understanding ping Limitations

A successful ping does not guarantee that every service on a remote system is available.

For example:

- A server may respond to ICMP but have its SSH service stopped.
- A firewall may allow TCP traffic but block ICMP.
- A server may intentionally ignore Echo Requests.
- ICMP may be rate-limited.

Use `ping` as one diagnostic tool rather than the only measure of network availability.

### Tracing Routes with traceroute

The `traceroute` command is used to identify the network path that packets take to reach a destination.

It helps administrators understand how traffic travels through routers and network devices.

`traceroute` is useful for:

- Identifying routing problems.
- Discovering intermediate routers.
- Investigating high network latency.
- Finding where packets stop progressing.
- Comparing different network paths.
- Diagnosing connectivity problems between networks.

#### Understanding How traceroute Works

Traceroute uses the TTL field in IPv4 packets or the Hop Limit field in IPv6 packets to identify intermediate network devices.

It starts by sending packets with a small TTL value.

When a router receives a packet whose TTL reaches zero, it discards the packet and may return an ICMP Time Exceeded message.

Traceroute increases the TTL and repeats the process until the destination is reached or the maximum hop count is exceeded.

The process looks like this:

```text
Source
  |
  | TTL = 1
  v
Router 1
  |
  | TTL = 2
  v
Router 2
  |
  | TTL = 3
  v
Router 3
  |
  | TTL = 4
  v
Destination
```

Each discovered router represents a network hop.

#### Running traceroute

The general syntax is:

```bash
traceroute [options] destination
```

To trace the route to a destination:

```bash
traceroute google.com
```

The output may look like:

```text
traceroute to google.com (142.250.72.14)
 1  192.168.1.1       1.2 ms   1.0 ms   1.1 ms
 2  10.10.0.1         8.5 ms   8.1 ms   8.3 ms
 3  203.0.113.1      15.2 ms  14.8 ms  15.0 ms
 4  142.250.72.14    24.1 ms  23.9 ms  24.0 ms
```

Each line represents a hop.

The output normally includes:

- Hop number.
- Router hostname or IP address.
- Response time for each probe.

Actual routes and response times vary depending on network conditions.

#### Understanding Traceroute Probes

Traditional Linux `traceroute` commonly uses UDP probes by default.

It sends multiple probes for each TTL value.

For example:

```bash
traceroute -q 3 google.com
```

The `-q` option specifies the number of probes per hop.

The default is commonly three.

The response times help identify latency changes along the route.

#### Understanding Different Traceroute Methods

Different network environments may filter specific packet types.

Linux traceroute supports several probe methods.

**1. UDP Traceroute**

UDP is the traditional default method on many Linux implementations.

```bash
traceroute google.com
```

The destination may respond with an ICMP Port Unreachable message when the probe reaches an unused destination port.

**2. ICMP Traceroute**

ICMP Echo Request probes can be used with `-I`.

```bash
traceroute -I google.com
```

This method is useful when UDP probes are filtered.

**3. TCP Traceroute**

TCP probes can be used with `-T`.

```bash
traceroute -T -p 443 google.com
```

This sends TCP probes toward port 443.

TCP traceroute can be useful when diagnosing routes to services that permit TCP but filter other probe types.

The exact response depends on firewalls and the destination service.

#### Understanding Traceroute Options

| Option | Description |
|---|---|
| `-n` | Disables hostname resolution and displays numeric addresses. |
| `-I` | Uses ICMP Echo Request probes. |
| `-T` | Uses TCP SYN probes. |
| `-p` | Specifies the destination port or probe port. |
| `-m` | Sets the maximum number of hops. |
| `-q` | Sets the number of probes per hop. |
| `-w` | Sets the response wait time. |
| `-f` | Sets the initial TTL value. |
| `-4` | Forces IPv4. |
| `-6` | Forces IPv6. |

Example:

```bash
traceroute -n -m 20 -q 2 google.com
```

This command:

- Displays numeric IP addresses.
- Limits the trace to 20 hops.
- Sends two probes per hop.

#### Understanding Asterisks in Traceroute Output

Traceroute may display asterisks:

```text
 1  192.168.1.1      1.1 ms   1.0 ms   1.2 ms
 2  *                *        *
 3  203.0.113.1     15.2 ms  14.9 ms  15.0 ms
```

An asterisk means that a probe did not receive a response within the configured timeout.

Possible reasons include:

- A router does not send ICMP Time Exceeded messages.
- A firewall filters traceroute probes.
- A router rate-limits diagnostic messages.
- The network has asymmetric routing.
- The device is configured not to respond to these probes.

An asterisk does not necessarily indicate a broken network.

If later hops respond, traffic may still be passing through the unresponsive device.

#### Understanding Hop Latency

Traceroute reports round-trip times for probes reaching each hop.

A sudden increase in latency may indicate:

- A slower network link.
- Congestion.
- A long-distance route.
- Router processing delays.
- ICMP response rate limiting.

However, an intermediate router may respond slowly to diagnostic packets while forwarding normal traffic quickly.

Therefore, high latency at one hop does not automatically mean that the router is delaying all forwarded traffic.

Compare multiple hops and test the final destination before identifying a problem.

#### Understanding traceroute and Routing Problems

Traceroute can help identify where a network path becomes unavailable.

For example:

```text
 1  192.168.1.1       1.0 ms
 2  10.10.0.1         5.0 ms
 3  *                 * 
 4  *                 *
 5  *                 *
```

This output suggests that probes are not receiving responses after the second hop.

Possible explanations include:

- A filtering device.
- A routing problem.
- A network device that does not respond to probes.
- A downstream connectivity issue.

Additional tests are required before determining the actual cause.

#### Using tracepath

`tracepath` is another Linux utility for investigating network routes.

It can also help discover Path MTU information.

Example:

```bash
tracepath google.com
```

Unlike some traceroute implementations, `tracepath` can often run without root privileges.

It is useful when investigating MTU-related problems.

#### Understanding mtr

`mtr` combines the functionality of `ping` and `traceroute`.

It continuously sends probes and displays information about each hop.

Install it on Debian and Ubuntu:

```bash
sudo apt install mtr
```

On Fedora:

```bash
sudo dnf install mtr
```

Run an interactive trace:

```bash
mtr google.com
```

Use report mode:

```bash
mtr -r -c 10 google.com
```

This sends ten probe cycles and displays a report.

Common information includes:

- Loss percentage.
- Sent packets.
- Received packets.
- Average latency.
- Best latency.
- Worst latency.
- Standard deviation.

MTR is particularly useful for observing network behavior over time.

### Inspecting Connections with ss

The `ss` command is a powerful Linux utility used to inspect network sockets.

It provides information about listening ports, established connections, socket states, and network statistics.

`ss` is commonly used for:

- Identifying listening TCP and UDP ports.
- Inspecting active network connections.
- Finding services listening on specific ports.
- Investigating connection failures.
- Checking socket states.
- Identifying processes associated with sockets.
- Diagnosing server networking problems.

It is generally preferred over the older `netstat` command on modern Linux systems.

#### Understanding Network Sockets

A socket is an endpoint used by applications to communicate over a network.

A network socket is commonly identified by:

- Address family.
- Transport protocol.
- Local IP address.
- Local port.
- Remote IP address.
- Remote port.

For example:

```text
192.168.1.10:22
```

This represents a local address and port used by an application.

A TCP connection is typically identified by a combination of source and destination addresses and ports, along with the transport protocol.

#### Understanding TCP Socket States

TCP connections move through different states during their lifecycle.

Common TCP states include:

| State | Description |
|---|---|
| `LISTEN` | Waiting for incoming connections. |
| `ESTABLISHED` | Connection is active. |
| `SYN-SENT` | Connection request has been sent. |
| `SYN-RECV` | Connection request has been received. |
| `FIN-WAIT-1` | Waiting for connection termination acknowledgment. |
| `FIN-WAIT-2` | Waiting for the peer to close its side. |
| `TIME-WAIT` | Waiting before fully releasing a closed connection. |
| `CLOSE-WAIT` | Waiting for the local application to close its socket. |
| `LAST-ACK` | Waiting for acknowledgment of the final close request. |
| `CLOSING` | Both sides are closing simultaneously. |
| `CLOSED` | Connection is closed. |

Understanding these states helps diagnose connection lifecycle problems.

For example, a large number of `CLOSE-WAIT` connections may indicate that an application is not properly closing sockets.

A large number of `TIME-WAIT` connections is not automatically a problem; it can be normal for busy servers.

#### Understanding ss Command Syntax

The general syntax is:

```bash
ss [options] [filter]
```

The command can display different types of sockets depending on the selected options.

#### Displaying All Listening TCP and UDP Ports

Use:

```bash
ss -tuln
```

Where:

- `-t` displays TCP sockets.
- `-u` displays UDP sockets.
- `-l` displays listening sockets.
- `-n` displays numeric addresses and ports.

Example output:

```text
Netid  State   Recv-Q  Send-Q  Local Address:Port
tcp    LISTEN  0       128     0.0.0.0:22
tcp    LISTEN  0       128     127.0.0.1:631
udp    UNCONN  0       0       0.0.0.0:5353
```

For UDP, Linux commonly displays `UNCONN` rather than `LISTEN` because UDP is connectionless.

#### Displaying All TCP Connections

Use:

```bash
ss -t
```

To display all TCP sockets, including listening and non-listening sockets:

```bash
ss -ta
```

#### Displaying All UDP Sockets

Use:

```bash
ss -u
```

To display all UDP sockets:

```bash
ss -ua
```

#### Displaying Established Connections

To display established TCP connections:

```bash
ss -t state established
```

This is useful for identifying active client-server communication.

#### Displaying Process Information

Use `-p` to display processes associated with sockets.

Example:

```bash
sudo ss -tulnp
```

The output may include:

- Process name.
- Process ID.
- File descriptor.
- Listening address.
- Port number.

Root privileges may be required to see complete process information for sockets owned by other users.

#### Displaying Socket Statistics

Use:

```bash
ss -s
```

This displays a summary of socket statistics.

The output may include:

- Total sockets.
- TCP socket counts.
- UDP socket counts.
- UNIX sockets.
- Listening sockets.
- Connection states.

This provides a quick overview of network socket activity.

#### Filtering by Port Number

To inspect a specific local port:

```bash
ss -tuln 'sport = :22'
```

This displays sockets using local port 22.

To inspect connections involving remote port 443:

```bash
ss -tn 'dport = :443'
```

To inspect connections involving either local or remote port 80:

```bash
ss -tn '( sport = :80 or dport = :80 )'
```

These filters are useful for investigating specific services.

#### Filtering by IP Address

To inspect connections involving a particular destination address:

```bash
ss -tn dst 192.168.1.100
```

To inspect connections involving a specific source address:

```bash
ss -tn src 192.168.1.50
```

This helps identify communication with specific systems.

#### Displaying IPv4 and IPv6 Connections

Display IPv4 sockets:

```bash
ss -4 -tuln
```

Display IPv6 sockets:

```bash
ss -6 -tuln
```

This is useful when investigating services that behave differently across IP versions.

#### Understanding Receive and Send Queues

The `ss` output includes `Recv-Q` and `Send-Q`.

Their meanings depend on the socket state.

For a listening TCP socket:

- `Recv-Q` represents the current number of connections waiting to be accepted.
- `Send-Q` represents the configured maximum backlog for pending connections.

For established sockets:

- `Recv-Q` represents data received by the kernel but not yet consumed by the application.
- `Send-Q` represents data queued for transmission but not yet acknowledged.

Large queues may indicate an overloaded application, network congestion, or a slow receiver, depending on the situation.

#### Understanding Important ss Options

| Option | Description |
|---|---|
| `-t` | Displays TCP sockets. |
| `-u` | Displays UDP sockets. |
| `-l` | Displays listening sockets. |
| `-a` | Displays all sockets. |
| `-n` | Displays numeric addresses and ports. |
| `-p` | Displays associated processes. |
| `-s` | Displays socket statistics. |
| `-4` | Displays IPv4 sockets. |
| `-6` | Displays IPv6 sockets. |
| `-e` | Displays extended socket information. |
| `-o` | Displays timer information. |
| `-i` | Displays internal TCP information. |
| `-m` | Displays socket memory information. |

#### Comparing ss and netstat

`netstat` is an older utility traditionally used to inspect network connections and routing information.

Modern Linux systems generally recommend `ss` for socket inspection.

| Feature | ss | netstat |
|---|---|---|
| Active TCP connections | Yes | Yes |
| Listening ports | Yes | Yes |
| UDP sockets | Yes | Yes |
| Process information | Yes | Yes |
| Socket statistics | Yes | Yes |
| Advanced socket filtering | Yes | More limited |
| Modern Linux preference | Yes | Legacy utility |

The `netstat` command is usually provided by the `net-tools` package.

### Inspecting Network Traffic

Network traffic inspection is the process of capturing and analyzing packets transmitted across a network.

It helps administrators understand communication between systems, identify unexpected traffic, troubleshoot protocol problems, and investigate network performance.

Linux provides several tools for inspecting network traffic.

The most important command-line tool is `tcpdump`.

Other tools include:

- `tshark` — Command-line packet analysis based on Wireshark.
- `Wireshark` — Graphical packet analysis.
- `ngrep` — Searches network traffic using patterns.
- `ip` — Displays interface and traffic statistics.

#### Understanding Packet Capture

Network communication is divided into packets.

Each packet contains information such as:

- Source IP address.
- Destination IP address.
- Source and destination ports, when applicable.
- Transport protocol.
- Packet length.
- Protocol-specific headers.
- Payload data.

A packet capture tool records network packets so they can be analyzed.

The general process looks like this:

```text
+---------------------+
|                     |
|   Network Traffic   |
|                     |
+----------+----------+
           |
           v
+---------------------+
|                     |
|   Network Interface |
|                     |
+----------+----------+
           |
           v
+---------------------+
|                     |
|    Packet Capture   |
|       tcpdump       |
|                     |
+----------+----------+
           |
           v
+---------------------+
|                     |
|   Packet Analysis   |
|                     |
+---------------------+
```

Packet capture may require elevated privileges because it accesses network interfaces directly.

#### Understanding tcpdump

`tcpdump` is a command-line packet analyzer that captures and displays network packets.

It is widely used for:

- Troubleshooting connectivity.
- Inspecting DNS queries.
- Monitoring HTTP and HTTPS connections.
- Investigating TCP handshakes.
- Identifying packet loss and retransmissions.
- Analyzing network protocols.
- Capturing traffic for later analysis.

#### Installing tcpdump

On Debian and Ubuntu:

```bash
sudo apt install tcpdump
```

On Fedora:

```bash
sudo dnf install tcpdump
```

On Arch Linux:

```bash
sudo pacman -S tcpdump
```

Check the installed version:

```bash
tcpdump --version
```

#### Listing Available Network Interfaces

Before capturing traffic, identify the available interfaces.

Use:

```bash
ip link show
```

Or:

```bash
tcpdump -D
```

The output lists interfaces that can be used for packet capture.

Example:

```text
1.eth0
2.wlan0
3.lo
```

Interface names depend on the system.

#### Capturing Packets on an Interface

The basic syntax is:

```bash
sudo tcpdump -i interface
```

For example:

```bash
sudo tcpdump -i eth0
```

This captures packets observed on `eth0`.

To capture traffic on any supported interface:

```bash
sudo tcpdump -i any
```

The `any` interface is useful for general troubleshooting, although the capture may use Linux cooked packet formats rather than ordinary Ethernet headers.

#### Limiting the Number of Captured Packets

Use `-c` to specify the number of packets to capture.

Example:

```bash
sudo tcpdump -i eth0 -c 10
```

This captures ten packets and exits.

This is useful when performing short diagnostic captures.

#### Displaying Numeric Addresses

By default, tcpdump may attempt to resolve addresses and service names.

Use `-n` to disable hostname resolution:

```bash
sudo tcpdump -i eth0 -n
```

Use `-nn` to disable both hostname and port-name resolution:

```bash
sudo tcpdump -i eth0 -nn
```

This often makes output faster and easier to interpret.

#### Capturing Specific Protocols

Capture TCP traffic:

```bash
sudo tcpdump -i eth0 tcp
```

Capture UDP traffic:

```bash
sudo tcpdump -i eth0 udp
```

Capture ICMP traffic:

```bash
sudo tcpdump -i eth0 icmp
```

Capture ARP traffic:

```bash
sudo tcpdump -i eth0 arp
```

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 port 53
```

Capture SSH traffic:

```bash
sudo tcpdump -i eth0 port 22
```

These filters help narrow the capture to relevant traffic.

#### Filtering by IP Address

Capture packets involving a specific host:

```bash
sudo tcpdump -i eth0 host 192.168.1.100
```

Capture packets from a specific source:

```bash
sudo tcpdump -i eth0 src host 192.168.1.100
```

Capture packets destined for a specific address:

```bash
sudo tcpdump -i eth0 dst host 192.168.1.100
```

These filters help investigate communication with a particular system.

#### Filtering by Port

Capture traffic involving port 80:

```bash
sudo tcpdump -i eth0 port 80
```

Capture traffic using source port 443:

```bash
sudo tcpdump -i eth0 src port 443
```

Capture traffic destined for port 22:

```bash
sudo tcpdump -i eth0 dst port 22
```

#### Combining Packet Filters

tcpdump supports logical operators.

Common operators include:

| Operator | Meaning |
|---|---|
| `and` | Both conditions must match. |
| `or` | At least one condition must match. |
| `not` | Excludes matching traffic. |

Example:

```bash
sudo tcpdump -i eth0 'tcp and port 443'
```

Capture traffic to or from two different hosts:

```bash
sudo tcpdump -i eth0 \
    'host 192.168.1.100 or host 192.168.1.200'
```

Exclude SSH traffic:

```bash
sudo tcpdump -i eth0 'not port 22'
```

Parentheses and logical operators should be quoted so the shell does not interpret them.

#### Inspecting TCP Connections

Capture TCP traffic and display packet details:

```bash
sudo tcpdump -i eth0 -nn tcp
```

To inspect the TCP handshake:

```bash
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-ack) != 0'
```

The TCP handshake normally involves:

1. SYN.
2. SYN-ACK.
3. ACK.

These packets establish a TCP connection.

#### Capturing DNS Traffic

DNS commonly uses UDP port 53, but it can also use TCP port 53.

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 -nn port 53
```

This can help identify:

- DNS queries.
- DNS responses.
- Query destinations.
- DNS timeouts.
- Unexpected DNS servers.

For more detailed DNS analysis, use `dig` alongside packet capture.

#### Displaying Packet Contents

Use `-v`, `-vv`, or `-vvv` for increasingly detailed protocol information.

Example:

```bash
sudo tcpdump -i eth0 -vv
```

Use `-A` to display packet payload as ASCII:

```bash
sudo tcpdump -i eth0 -A
```

Use `-X` to display packet contents in hexadecimal and ASCII:

```bash
sudo tcpdump -i eth0 -X
```

Payload inspection can expose sensitive information, so packet captures must be handled carefully.

Encrypted HTTPS and SSH payloads cannot normally be interpreted as readable application data without appropriate decryption material and analysis.

#### Saving Packet Captures

Use `-w` to save captured packets to a file.

Example:

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

Stop the capture with `Ctrl + C`.

The resulting file can be opened using Wireshark or analyzed with tshark.

To read a saved capture:

```bash
tcpdump -r capture.pcap
```

Display a saved capture without resolving names:

```bash
tcpdump -nn -r capture.pcap
```

#### Capturing Traffic with a Time Limit

The `timeout` command can limit the capture duration.

Example:

```bash
sudo timeout 30 tcpdump -i eth0 -w capture.pcap
```

This runs the capture for approximately 30 seconds.

It is useful when collecting short diagnostic traces.

#### Understanding tshark

`tshark` is the command-line packet analyzer included with Wireshark.

It can read packet capture files and inspect live network traffic.

Install it on Debian and Ubuntu:

```bash
sudo apt install tshark
```

Read a capture file:

```bash
tshark -r capture.pcap
```

Capture live traffic:

```bash
sudo tshark -i eth0
```

Filter DNS packets:

```bash
tshark -r capture.pcap -Y dns
```

Filter TCP traffic:

```bash
tshark -r capture.pcap -Y tcp
```

Display selected fields:

```bash
tshark -r capture.pcap \
    -T fields \
    -e frame.number \
    -e ip.src \
    -e ip.dst \
    -e frame.protocols
```

TShark display filters use Wireshark's display filter syntax, which is different from tcpdump's capture filter syntax.

#### Understanding Wireshark

Wireshark is a graphical network protocol analyzer.

It provides detailed packet inspection and protocol dissection.

Its features include:

- Packet capture.
- Protocol decoding.
- Conversation analysis.
- Stream reconstruction.
- Display filters.
- Network troubleshooting.
- Exporting packet data.
- Following TCP and other protocol streams.

Install Wireshark on Debian and Ubuntu:

```bash
sudo apt install wireshark
```

Start the application:

```bash
wireshark
```

Common display filters include:

```text
ip.addr == 192.168.1.100
```

```text
tcp.port == 443
```

```text
dns
```

```text
icmp
```

```text
tcp.flags.syn == 1
```

Wireshark is especially useful when command-line packet output is not sufficient.

#### Understanding Packet Capture Permissions

Packet capture usually requires elevated privileges.

For example:

```bash
sudo tcpdump -i eth0
```

Some distributions support non-root packet capture through capabilities or a dedicated Wireshark capture group.

Avoid granting broad privileges unnecessarily.

Capture files can contain sensitive information such as:

- Internal IP addresses.
- Hostnames.
- DNS queries.
- Authentication metadata.
- Application data.
- Session information.

Store packet captures securely and delete them when they are no longer required.

#### Understanding Network Traffic Inspection Limitations

Packet captures provide valuable information, but they do not reveal everything.

Some limitations include:

- Encrypted application data cannot normally be read directly.
- Hardware offloading may affect packet capture appearance.
- Traffic on other devices may not be visible without appropriate capture placement.
- Switches normally forward unicast traffic only to relevant ports.
- VLANs and network namespaces may require separate capture points.
- Packet loss in a capture can result from capture-system limitations rather than actual network loss.

For accurate analysis, understand where packets are captured and which traffic is visible at that location.

### Monitoring Network Usage

Network monitoring involves measuring traffic volume, bandwidth consumption, connection activity, and network interface performance over time.

It helps administrators understand how network resources are being used and identify performance problems.

Network usage monitoring is useful for:

- Measuring incoming and outgoing traffic.
- Identifying bandwidth-heavy applications.
- Detecting unusual network activity.
- Monitoring interface performance.
- Investigating network congestion.
- Tracking data usage over time.
- Planning network capacity.

Linux provides several tools for monitoring network usage.

Common tools include:

- `ip -s link`
- `sar`
- `nload`
- `iftop`
- `nethogs`
- `vnstat`
- `bmon`
- `iptraf-ng`

#### Understanding Network Bandwidth

Bandwidth represents the maximum theoretical data transfer capacity of a network connection.

It is commonly measured in bits per second.

Examples include:

| Unit | Description |
|---|---|
| Kbit/s | Kilobits per second. |
| Mbit/s | Megabits per second. |
| Gbit/s | Gigabits per second. |
| KByte/s | Kilobytes per second. |
| MByte/s | Megabytes per second. |

Remember:

```text
1 Byte = 8 bits
```

For example:

```text
100 Mbit/s = 12.5 MB/s
```

This is a theoretical conversion. Actual transfer speeds are usually lower because of protocol overhead, network conditions, and other limitations.

#### Understanding Incoming and Outgoing Traffic

Network interfaces transmit and receive data.

Two important measurements are:

**RX (Receive):**

Data received by the local network interface.

**TX (Transmit):**

Data sent by the local network interface.

For example:

```text
RX: 150 MB
TX: 45 MB
```

This indicates that the interface has received 150 MB and transmitted 45 MB during the measurement period.

The counters are generally cumulative since the interface or system counters were initialized, not instantaneous bandwidth measurements.

#### Monitoring Interface Statistics with ip

The `ip` command provides interface traffic statistics.

Display interface counters:

```bash
ip -s link
```

Display statistics for a specific interface:

```bash
ip -s link show eth0
```

Example output:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    RX: bytes  packets  errors  dropped
    150000000  120000   0       10
    TX: bytes  packets  errors  dropped
    45000000   90000    0       0
```

Important fields include:

| Field | Description |
|---|---|
| RX bytes | Total received bytes. |
| RX packets | Total received packets. |
| RX errors | Receive errors. |
| RX dropped | Received packets dropped. |
| TX bytes | Total transmitted bytes. |
| TX packets | Total transmitted packets. |
| TX errors | Transmission errors. |
| TX dropped | Transmitted packets dropped. |

Nonzero error or drop counters deserve investigation, especially if they continue increasing.

However, some drops can occur for reasons that are normal for a particular interface or driver.

#### Monitoring Network Usage with nload

`nload` is a terminal-based tool that displays incoming and outgoing network traffic in real time.

Install it on Debian and Ubuntu:

```bash
sudo apt install nload
```

On Fedora:

```bash
sudo dnf install nload
```

Start monitoring:

```bash
nload
```

Monitor a specific interface:

```bash
nload eth0
```

Monitor multiple interfaces:

```bash
nload eth0 wlan0
```

The interface displays:

- Incoming traffic.
- Outgoing traffic.
- Current transfer rate.
- Average traffic rate.
- Maximum observed rate.
- Total transferred data.

`nload` is useful for quickly observing network activity.

#### Monitoring Connections with iftop

`iftop` displays network bandwidth usage by connection.

It helps identify which remote systems are consuming network bandwidth.

Install it on Debian and Ubuntu:

```bash
sudo apt install iftop
```

On Fedora:

```bash
sudo dnf install iftop
```

Run:

```bash
sudo iftop
```

Monitor a specific interface:

```bash
sudo iftop -i eth0
```

Common options include:

| Option | Description |
|---|---|
| `-i` | Selects a network interface. |
| `-n` | Disables hostname resolution. |
| `-N` | Disables service name resolution. |
| `-P` | Displays port numbers. |
| `-B` | Displays bandwidth in bytes per second. |
| `-f` | Applies a packet filter. |

Example:

```bash
sudo iftop -i eth0 -nNP
```

This displays numeric addresses and ports without resolving names.

`iftop` is useful for identifying active bandwidth consumers.

#### Monitoring Per-Process Network Usage with nethogs

`nethogs` groups network traffic by process.

Unlike `iftop`, which focuses on network connections, `nethogs` helps identify which local processes are generating traffic.

Install it on Debian and Ubuntu:

```bash
sudo apt install nethogs
```

On Fedora:

```bash
sudo dnf install nethogs
```

Run:

```bash
sudo nethogs
```

Monitor a specific interface:

```bash
sudo nethogs eth0
```

The output commonly includes:

- Process ID.
- Program name.
- User.
- Sent traffic rate.
- Received traffic rate.

This is useful when investigating unexpected bandwidth usage caused by local applications.

Process attribution may be incomplete in some situations, such as traffic generated by kernel services or processes that cannot be identified.

#### Monitoring Network Traffic with vnstat

`vnstat` is a network traffic monitoring utility that collects interface traffic statistics over time.

Unlike tools that primarily show real-time traffic, vnstat maintains a database of historical traffic information.

It can report:

- Hourly traffic.
- Daily traffic.
- Monthly traffic.
- Total transferred data.
- Estimated traffic usage.
- Interface-specific statistics.

Install it on Debian and Ubuntu:

```bash
sudo apt install vnstat
```

On Fedora:

```bash
sudo dnf install vnstat
```

Enable its service:

```bash
sudo systemctl enable --now vnstat
```

Display traffic statistics:

```bash
vnstat
```

Display daily statistics:

```bash
vnstat -d
```

Display hourly statistics:

```bash
vnstat -h
```

Display monthly statistics:

```bash
vnstat -m
```

Display statistics for a specific interface:

```bash
vnstat -i eth0
```

Display a summary:

```bash
vnstat --summary
```

The database is updated by the vnstat service or daemon, depending on the installed version and distribution.

Historical statistics become useful after the tool has had time to collect data.

#### Monitoring Network Usage with sar

`sar` is part of the `sysstat` package.

It collects and reports system performance statistics, including network interface activity.

Install it on Debian and Ubuntu:

```bash
sudo apt install sysstat
```

On Fedora:

```bash
sudo dnf install sysstat
```

Display current network interface statistics:

```bash
sar -n DEV 1 5
```

This reports network device activity every second for five intervals.

Display network error statistics:

```bash
sar -n EDEV 1 5
```

Display TCP statistics:

```bash
sar -n TCP 1 5
```

Display socket statistics:

```bash
sar -n SOCK 1 5
```

The exact statistics depend on the installed sysstat version and kernel support.

For historical reports, data collection must be enabled and configured.

#### Monitoring Network Usage with bmon

`bmon` is a bandwidth monitoring and rate estimation tool.

Install it on Debian and Ubuntu:

```bash
sudo apt install bmon
```

On Fedora:

```bash
sudo dnf install bmon
```

Run:

```bash
bmon
```

It displays traffic statistics for available network interfaces.

The interface typically shows:

- Received traffic.
- Transmitted traffic.
- Current traffic rates.
- Historical rate information.
- Interface counters.

`bmon` is useful for monitoring several network interfaces in a terminal.

#### Monitoring Network Usage with iptraf-ng

`iptraf-ng` provides interactive network traffic monitoring.

Install it on Debian and Ubuntu:

```bash
sudo apt install iptraf-ng
```

On Fedora, package availability may depend on enabled repositories.

Run:

```bash
sudo iptraf-ng
```

It can provide information about:

- IP traffic.
- TCP and UDP connections.
- Network interface statistics.
- Packet and byte counts.
- Traffic distribution.

It is useful for more detailed interactive traffic monitoring.

#### Monitoring Interface Performance with ethtool

`ethtool` provides information about Ethernet devices and driver settings.

Install it if necessary:

```bash
sudo apt install ethtool
```

Display interface information:

```bash
sudo ethtool eth0
```

The output may include:

- Link status.
- Supported link modes.
- Advertised link modes.
- Negotiated speed.
- Duplex mode.
- Auto-negotiation status.

Display driver information:

```bash
sudo ethtool -i eth0
```

Display interface statistics:

```bash
sudo ethtool -S eth0
```

These statistics are driver-dependent.

They can help identify hardware-level problems such as:

- Receive errors.
- Transmit errors.
- Dropped packets.
- Link issues.
- Driver-specific failures.

#### Monitoring Network Traffic Over Time

Real-time monitoring tools show what is happening now, while historical monitoring helps identify longer-term trends.

For example, `vnstat` can help answer questions such as:

- How much data was transferred today?
- Which day had the highest traffic?
- How much bandwidth was consumed this month?
- Is network usage increasing over time?

Historical data is especially useful for capacity planning and investigating recurring network problems.

#### Understanding Network Monitoring Metrics

Important network monitoring metrics include:

| Metric | Description |
|---|---|
| Bandwidth | Maximum or configured data transfer capacity. |
| Throughput | Actual amount of data transferred per unit of time. |
| Latency | Time required for data to travel between endpoints. |
| Packet Loss | Percentage of packets that fail to reach their destination. |
| Jitter | Variation in packet delay. |
| RX Traffic | Data received by an interface. |
| TX Traffic | Data transmitted by an interface. |
| Errors | Packets affected by transmission or reception errors. |
| Drops | Packets discarded by the networking subsystem or device. |
| Connections | Active or established communication sessions. |

Monitoring several metrics together provides a more accurate picture of network health.

#### Understanding Network Troubleshooting Workflow

Network problems should be investigated systematically rather than by randomly changing configuration settings.

A useful troubleshooting workflow is:

**Step 1 — Check the Network Interface**

Inspect interface state:

```bash
ip link show
```

Check IP addresses:

```bash
ip addr show
```

Confirm that the interface is enabled and has the expected address.

**Step 2 — Check the Local Network**

Test the loopback interface:

```bash
ping -c 3 127.0.0.1
```

Test the local gateway:

```bash
ping -c 3 192.168.1.1
```

Replace the gateway address with the actual address used by your network.

**Step 3 — Test External IP Connectivity**

Test a known external IP address:

```bash
ping -c 3 8.8.8.8
```

If the gateway responds but the external address does not, investigate routing, upstream connectivity, and firewall rules.

**Step 4 — Check DNS Resolution**

Test hostname resolution:

```bash
getent hosts google.com
```

You can also use:

```bash
dig google.com
```

If IP connectivity works but hostname resolution fails, investigate DNS configuration.

**Step 5 — Inspect the Routing Table**

Display routes:

```bash
ip route
```

Inspect the route selected for a destination:

```bash
ip route get 8.8.8.8
```

Check whether a valid default route exists when external connectivity is required.

**Step 6 — Inspect Active Connections**

Display listening services:

```bash
sudo ss -tulnp
```

Check whether the required service is listening on the expected address and port.

**Step 7 — Trace the Network Path**

Use:

```bash
traceroute 8.8.8.8
```

Or:

```bash
mtr -r -c 10 8.8.8.8
```

This can help identify routing and path-related problems.

**Step 8 — Capture Network Traffic**

Use tcpdump to inspect packets:

```bash
sudo tcpdump -i any -nn
```

Apply filters to focus on the relevant protocol, host, or port.

**Step 9 — Monitor Network Usage**

Use:

```bash
ip -s link
```

Or:

```bash
sudo iftop
```

Check whether unusual traffic, congestion, or interface errors are contributing to the problem.

#### Common Network Problems and Diagnostic Commands

| Problem | Useful Commands |
|---|---|
| Interface is down | `ip link show` |
| Missing IP address | `ip addr show` |
| Missing default route | `ip route` |
| Gateway unreachable | `ping`, `ip neigh` |
| DNS resolution failure | `getent`, `dig`, `resolvectl` |
| Service not listening | `ss -tulnp` |
| Connection timeout | `ping`, `traceroute`, `tcpdump` |
| High latency | `ping`, `mtr` |
| Packet loss | `ping`, `mtr`, `tcpdump` |
| Unexpected traffic | `iftop`, `nethogs`, `tcpdump` |
| High bandwidth usage | `nload`, `iftop`, `vnstat` |
| Interface errors | `ip -s link`, `ethtool -S` |

#### Best Practices for Network Troubleshooting and Monitoring

1. Check interface status and IP configuration before investigating higher network layers.
2. Test connectivity at multiple points instead of relying on a single ping result.
3. Use traceroute or MTR to investigate network paths.
4. Inspect listening sockets before assuming that a service is available.
5. Use tcpdump to verify what packets are actually transmitted and received.
6. Monitor incoming and outgoing traffic to identify unusual usage.
7. Compare current traffic with historical network statistics.
8. Investigate increasing packet error and drop counters.
9. Avoid assuming that missing ICMP responses indicate complete network failure.
10. Protect packet captures because they may contain sensitive information.
11. Avoid changing firewall or interface settings on remote systems without recovery access.
12. Record diagnostic results before making configuration changes.

#### Summary

| Command | Purpose |
|---|---|
| `ping` | Tests connectivity and measures round-trip time. |
| `traceroute` | Identifies intermediate network hops. |
| `tracepath` | Traces network paths and helps discover Path MTU. |
| `mtr` | Combines continuous connectivity testing and route tracing. |
| `ss` | Displays sockets and network connections. |
| `tcpdump` | Captures and analyzes network packets. |
| `tshark` | Provides command-line packet analysis. |
| `wireshark` | Provides graphical packet analysis. |
| `ip -s link` | Displays network interface counters. |
| `iftop` | Monitors bandwidth by network connection. |
| `nload` | Displays real-time interface traffic. |
| `nethogs` | Monitors network usage by process. |
| `vnstat` | Tracks historical network traffic. |
| `sar` | Reports network and system performance statistics. |
| `bmon` | Monitors interface bandwidth. |
| `iptraf-ng` | Provides interactive network traffic monitoring. |
| `ethtool` | Inspects Ethernet link and driver information. |

#### Additional Resources

- [Linux iputils Documentation](https://github.com/iputils/iputils)
- [Traceroute Manual](https://man7.org/linux/man-pages/man8/traceroute.8.html)
- [MTR Official Website](https://www.bitwizard.nl/mtr/)
- [ss Manual](https://man7.org/linux/man-pages/man8/ss.8.html)
- [tcpdump Official Website](https://www.tcpdump.org/)
- [Wireshark Official Website](https://www.wireshark.org/)
- [RHEL Network Monitoring Documentation](https://docs.redhat.com/)
- [vnstat Official Website](https://humdi.net/vnstat/)

---


## Practical Exercises

The following exercises are designed to reinforce the networking concepts and command-line tools introduced throughout Day 12.

These exercises cover network fundamentals, IP addressing, subnetting, network interfaces, Ethernet, ARP, network configuration, DHCP, routing, DNS, firewall management, SSH, file transfer, and network troubleshooting.

Complete the exercises in order, document your results, and use the commands introduced throughout this day to investigate and solve practical networking problems.

**Important:** Some exercises require administrative privileges or modify network configuration. Perform these tasks in a virtual machine or an isolated test environment whenever possible. Avoid changing firewall rules, network interfaces, routing tables, or SSH settings on production systems or remote servers without a recovery method.

### Exercise 1 — Understanding Network Fundamentals

**Objective:** Understand basic networking concepts, network models, protocols, ports, and sockets.

1. Explain what a computer network is and why systems communicate over networks.
2. Identify the differences between LAN, WAN, MAN, and PAN.
3. Compare client-server and peer-to-peer network architectures.
4. Describe the seven layers of the OSI model.
5. Explain the four layers of the TCP/IP model.
6. Compare the OSI and TCP/IP models.
7. Explain the purpose of the following protocols:
   - Ethernet
   - ARP
   - IP
   - ICMP
   - TCP
   - UDP
   - DHCP
   - DNS
   - HTTP
   - HTTPS
   - SSH
8. Explain the difference between TCP and UDP.
9. Describe the purpose of network ports and sockets.
10. Identify the default ports of the following services:

| Service | Port | Protocol |
|---|---:|---|
| SSH | 22 | TCP |
| DNS | 53 | UDP/TCP |
| DHCP Server | 67 | UDP |
| DHCP Client | 68 | UDP |
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| FTP | 21 | TCP |
| SMTP | 25 | TCP |
| NTP | 123 | UDP |
| MySQL | 3306 | TCP |
| PostgreSQL | 5432 | TCP |

11. Explain the differences between bandwidth, throughput, latency, jitter, and packet loss.
12. Describe the process of encapsulation and decapsulation in network communication.

### Exercise 2 — Understanding TCP/IP and IP Addressing

**Objective:** Identify IP addresses, understand IPv4 and IPv6, and practice subnetting.

1. Explain the differences between IPv4 and IPv6.
2. Identify the following IPv4 address components:
   - Network portion
   - Host portion
   - Subnet mask
   - Network address
   - Broadcast address
3. Classify the following addresses:

| IP Address | Expected Classification |
|---|---|
| `192.168.1.10` | Private IPv4 |
| `10.0.0.5` | Private IPv4 |
| `172.16.5.20` | Private IPv4 |
| `8.8.8.8` | Public IPv4 |
| `127.0.0.1` | Loopback |
| `169.254.10.5` | Link-local |
| `224.0.0.1` | Multicast |
| `::1` | IPv6 loopback |
| `fe80::1` | IPv6 link-local |
| `2001:db8::1` | Documentation address |

4. Explain the differences between public, private, loopback, link-local, and multicast addresses.
5. Identify the subnet mask and number of conventional usable host addresses for each prefix:

| CIDR | Subnet Mask | Usable IPv4 Hosts |
|---|---|---:|
| `/24` | `255.255.255.0` | 254 |
| `/25` | `255.255.255.128` | 126 |
| `/26` | `255.255.255.192` | 62 |
| `/27` | `255.255.255.224` | 30 |
| `/28` | `255.255.255.240` | 14 |
| `/29` | `255.255.255.248` | 6 |
| `/30` | `255.255.255.252` | 2 |

6. Calculate the network address, broadcast address, and usable host range for:

```text
192.168.10.45/24
```

7. Repeat the calculation for:

```text
192.168.10.130/26
```

8. Divide the following network into four equal-sized IPv4 subnets:

```text
192.168.20.0/24
```

9. Explain CIDR notation and why classless addressing replaced traditional classful addressing.
10. Explain the purpose of NAT and PAT.
11. Inspect your current IPv4 and IPv6 configuration:

```bash
ip -4 addr show
ip -6 addr show
```

12. Display all network interfaces:

```bash
ip link show
```

13. Identify your primary network interface and record its:
    - Interface name
    - IPv4 address
    - IPv6 address, if available
    - MAC address
    - MTU
    - Operational state

14. Display the routing table:

```bash
ip route
ip -6 route
```

15. Identify which interface is used for external IPv4 traffic:

```bash
ip route get 8.8.8.8
```

### Exercise 3 — Working with Network Interfaces and Ethernet

**Objective:** Inspect network interfaces, understand MAC addresses, and investigate Ethernet and ARP behavior.

1. List all available network interfaces:

```bash
ip link show
```

2. Display detailed interface information:

```bash
ip addr show
```

3. Identify your loopback, Ethernet, wireless, and virtual interfaces, if available.
4. Display statistics for all interfaces:

```bash
ip -s link
```

5. Inspect the MAC address of your primary interface:

```bash
ip link show
```

6. Explain the differences between globally administered and locally administered MAC addresses.
7. Identify the purpose of the following Ethernet frame fields:
   - Destination MAC address
   - Source MAC address
   - EtherType
   - Payload
   - Frame Check Sequence (FCS)
8. Explain how an Ethernet switch learns MAC addresses.
9. Inspect the neighbor table:

```bash
ip neigh show
```

10. Display the ARP cache, if the `arp` utility is installed:

```bash
arp -n
```

11. Clear the ARP or neighbor cache for a test entry only when necessary and safe.
12. Generate some local network traffic:

```bash
ping -c 4 192.168.1.1
```

Replace the address with your actual gateway.

13. Inspect the neighbor table again:

```bash
ip neigh show
```

14. Identify the MAC address associated with your gateway.
15. Capture ARP packets on your active interface:

```bash
sudo tcpdump -i eth0 -nn arp
```

Replace `eth0` with your actual interface.

16. Explain the ARP request and ARP reply process.
17. Explain why ARP requests are not forwarded by routers.
18. Describe the purpose of RARP and explain why DHCP replaced it.
19. Explain why IPv6 uses Neighbor Discovery Protocol instead of ARP.
20. Describe how ARP spoofing can affect network security.

### Exercise 4 — Configuring Network Interfaces and IP Addresses

**Objective:** Practice inspecting and configuring network interfaces and IP addresses.

1. Identify your active network interface:

```bash
ip link show
```

2. Display its current IP configuration:

```bash
ip addr show eth0
```

3. Inspect the current network configuration using:

```bash
ip route
```

4. In an isolated test environment, add a temporary IPv4 address to a test interface:

```bash
sudo ip addr add 192.168.50.10/24 dev eth0
```

Use an unused address and an appropriate test interface.

5. Verify the new address:

```bash
ip addr show eth0
```

6. Remove the temporary address:

```bash
sudo ip addr del 192.168.50.10/24 dev eth0
```

7. Explain the difference between temporary and persistent network configuration.
8. Inspect available NetworkManager connections:

```bash
nmcli connection show
```

9. Display the status of network devices:

```bash
nmcli device status
```

10. Inspect detailed information about your network interface:

```bash
nmcli device show eth0
```

11. Open the NetworkManager text interface:

```bash
nmtui
```

12. Explain the purpose of the following NetworkManager commands:

```bash
nmcli connection show
nmcli device status
nmcli connection up
nmcli connection down
nmcli connection modify
```

13. Describe how a static IPv4 configuration differs from DHCP-based configuration.
14. Explain the purpose of:
    - IP address
    - Subnet prefix
    - Default gateway
    - DNS server
    - Network interface
15. In a disposable VM, create or modify a NetworkManager connection using a static IPv4 configuration.
16. Verify the resulting configuration using:

```bash
ip addr show
ip route
resolvectl status
```

17. Restore the original configuration after completing the exercise.

**Important:** Changing an active interface or restarting its connection can disconnect your SSH session. Perform configuration exercises from the VM console or with another recovery connection available.

### Exercise 5 — Understanding DHCP

**Objective:** Understand DHCP allocation, lease management, and address reservations.

1. Explain the purpose of DHCP.
2. Identify the roles of:
   - DHCP client
   - DHCP server
   - DHCP relay agent
   - Address pool
   - Lease
3. Explain the DHCP DORA process:
   - Discover
   - Offer
   - Request
   - Acknowledgment
4. Identify the UDP ports used by DHCPv4 and DHCPv6.
5. Explain the differences between dynamic, automatic, and manual DHCP allocation.
6. Identify the purpose of the following DHCP options:

| Option | Purpose |
|---:|---|
| 1 | Subnet Mask |
| 3 | Router |
| 6 | DNS Servers |
| 12 | Hostname |
| 15 | Domain Name |
| 51 | IP Address Lease Time |
| 53 | DHCP Message Type |
| 54 | DHCP Server Identifier |
| 58 | Renewal Time |
| 59 | Rebinding Time |

7. Inspect your current IP configuration:

```bash
ip addr show
```

8. Inspect your active NetworkManager connection:

```bash
nmcli connection show --active
```

9. Identify whether your interface receives its IPv4 address through DHCP or a static configuration.
10. Inspect DHCP-related logs:

```bash
journalctl -b | grep -i dhcp
```

11. If available, inspect the DHCP lease information stored by your network manager.
12. Explain the purpose of DHCP lease renewal.
13. Describe the differences between T1 and T2 lease timers.
14. Explain what happens when a DHCP client cannot contact its original DHCP server during renewal.
15. Explain the difference between a DHCP reservation and a manually configured static IP address.
16. Describe how DHCP reservations identify clients using MAC addresses or client identifiers.
17. Capture DHCP traffic in an isolated test network:

```bash
sudo tcpdump -i eth0 -nn 'udp port 67 or udp port 68'
```

18. Explain the purpose of DHCP relay agents and why they are needed across different IP subnets.
19. Describe at least three security risks associated with unauthorized DHCP servers.
20. Explain why DHCPv6 does not normally provide the IPv6 default gateway.

### Exercise 6 — Understanding IP Routing

**Objective:** Inspect routing tables, understand gateways, and practice static routing.

1. Display the IPv4 routing table:

```bash
ip route
```

2. Display the IPv6 routing table:

```bash
ip -6 route
```

3. Identify the default route.
4. Explain the difference between a directly connected route and a default route.
5. Identify the gateway and interface used for external traffic.
6. Inspect the route selected for a destination:

```bash
ip route get 8.8.8.8
```

7. Explain the longest-prefix-match routing principle.
8. Describe how route metrics influence route selection.
9. Explain the differences between a router, gateway, and default gateway.
10. In an isolated virtual network, create a temporary static route:

```bash
sudo ip route add 192.168.60.0/24 via 192.168.1.1
```

11. Verify the route:

```bash
ip route show
```

12. Inspect the route selected for a host in the new subnet:

```bash
ip route get 192.168.60.10
```

13. Remove the temporary route:

```bash
sudo ip route del 192.168.60.0/24
```

14. Explain why routes created using `ip route` normally disappear after reboot.
15. Identify how NetworkManager or another network configuration manager can make routes persistent.
16. Explain the purpose of IP forwarding.
17. Inspect the IPv4 forwarding setting:

```bash
sysctl net.ipv4.ip_forward
```

18. Explain the difference between packet forwarding and NAT.
19. Describe how TTL and IPv6 Hop Limit prevent packets from circulating indefinitely.
20. Explain the role of the routing table in deciding the next hop for an outgoing packet.

### Exercise 7 — Understanding DNS

**Objective:** Investigate DNS resolution, inspect DNS records, and troubleshoot name resolution.

1. Explain the purpose of DNS.
2. Describe the DNS hierarchy:
   - Root servers
   - Top-level domain servers
   - Authoritative name servers
   - Recursive resolvers
3. Explain the difference between recursive and iterative DNS queries.
4. Identify the purpose of the following DNS records:

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address. |
| AAAA | Maps a hostname to an IPv6 address. |
| CNAME | Creates a canonical name alias. |
| MX | Identifies mail servers. |
| NS | Identifies authoritative name servers. |
| SOA | Provides zone authority information. |
| PTR | Supports reverse DNS lookup. |
| TXT | Stores arbitrary text information. |
| SRV | Identifies service locations. |
| CAA | Specifies permitted certificate authorities. |

5. Display the configured DNS resolver information:

```bash
resolvectl status
```

6. Inspect the resolver configuration:

```bash
cat /etc/resolv.conf
```

7. Inspect the hosts file:

```bash
cat /etc/hosts
```

8. Explain the role of `/etc/hosts` in name resolution.
9. Inspect the hosts lookup configuration:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

10. Resolve a hostname using:

```bash
getent hosts google.com
```

11. Query DNS records using `dig`:

```bash
dig google.com
```

12. Query IPv4 records:

```bash
dig A google.com
```

13. Query IPv6 records:

```bash
dig AAAA google.com
```

14. Query mail exchange records:

```bash
dig MX google.com
```

15. Query authoritative name servers:

```bash
dig NS google.com
```

16. Perform a reverse DNS lookup:

```bash
dig -x 8.8.8.8
```

17. Query a specific DNS server:

```bash
dig @8.8.8.8 google.com
```

18. Inspect DNS resolution using:

```bash
resolvectl query google.com
```

19. Clear the systemd-resolved DNS cache, if that service is in use:

```bash
sudo resolvectl flush-caches
```

20. Explain the differences between DNS resolution failure, routing failure, and general network connectivity failure.

21. Describe the purposes of DNS over TLS and DNS over HTTPS.
22. Explain why DNS can use both UDP and TCP port 53.

### Exercise 8 — Netfilter and Firewall Management

**Objective:** Understand Linux firewall architecture and practice managing firewall rules safely.

1. Explain the purpose of Netfilter.
2. Describe the differences between packet filtering, connection tracking, NAT, and packet modification.
3. Identify the five major Netfilter hooks:
   - PREROUTING
   - INPUT
   - FORWARD
   - OUTPUT
   - POSTROUTING
4. Explain the purpose of the following iptables tables:
   - filter
   - nat
   - mangle
   - raw
   - security
5. Inspect the current iptables rules:

```bash
sudo iptables -L -n -v
```

6. Inspect the NAT table:

```bash
sudo iptables -t nat -L -n -v
```

7. Explain the difference between ACCEPT, DROP, and REJECT.
8. Identify the purpose of connection tracking states:
   - NEW
   - ESTABLISHED
   - RELATED
   - INVALID
9. Explain how iptables rules are processed.
10. Describe the differences between iptables and nftables.
11. Inspect the current nftables ruleset:

```bash
sudo nft list ruleset
```

12. Explain the purpose of the `inet` family in nftables.
13. Identify the differences between runtime and permanent firewall configuration in firewalld.
14. Check whether UFW is installed and active:

```bash
sudo ufw status verbose
```

15. Inspect the firewalld status, if installed:

```bash
sudo firewall-cmd --state
```

16. Display available firewalld zones:

```bash
sudo firewall-cmd --get-zones
```

17. Explain the purpose of firewall zones.
18. Describe why IPv4 and IPv6 firewall rules must both be considered.
19. Explain why indiscriminately blocking ICMPv6 can break important IPv6 functionality.
20. Describe the risks of flushing an entire firewall ruleset.

21. In an isolated test VM, configure UFW to allow SSH before enabling the firewall:

```bash
sudo ufw allow OpenSSH
```

22. Inspect the resulting rules:

```bash
sudo ufw status numbered
```

23. If you are using a disposable test VM, practice adding and removing a test port rule:

```bash
sudo ufw allow 8080/tcp
sudo ufw delete allow 8080/tcp
```

24. Restore the original firewall configuration after the exercise.

**Important:** Never enable a firewall with a default DROP policy or modify remote firewall rules without first confirming that your SSH access is allowed and that you have console or recovery access.

### Exercise 9 — SSH and Remote Access

**Objective:** Establish secure remote connections and understand SSH authentication.

1. Explain what SSH is and why it is used.
2. Identify the differences between SSH and Telnet.
3. Identify the default SSH server port.
4. Check whether the SSH client is installed:

```bash
ssh -V
```

5. Check whether the SSH service is installed and active:

```bash
systemctl status ssh
```

On some distributions, the service is named `sshd`.

6. Connect to a remote Linux system:

```bash
ssh username@192.168.1.100
```

7. Explain the purpose of the SSH host key verification prompt.
8. Inspect the SSH client configuration:

```bash
cat ~/.ssh/config
```

9. Inspect the SSH server configuration:

```bash
sudo less /etc/ssh/sshd_config
```

10. Generate an Ed25519 SSH key pair:

```bash
ssh-keygen -t ed25519 -C "rootbound-key"
```

11. Identify the purpose of the following files:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
~/.ssh/known_hosts
~/.ssh/authorized_keys
```

12. Display your public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

13. Copy your public key to a test remote system:

```bash
ssh-copy-id username@192.168.1.100
```

14. Test key-based authentication:

```bash
ssh username@192.168.1.100
```

15. Explain the differences between password authentication and public-key authentication.
16. Describe the purpose of SSH agent forwarding and why it should be used carefully.
17. Explain the purpose of SSH port forwarding.
18. Create a local port-forwarding example using a test service:

```bash
ssh -L 8080:127.0.0.1:80 username@192.168.1.100
```

19. Explain the purpose of the following SSH security settings:

```text
PermitRootLogin
PasswordAuthentication
PubkeyAuthentication
PermitEmptyPasswords
MaxAuthTries
AllowUsers
AllowGroups
```

20. Explain why the SSH server configuration should be validated before restarting the service:

```bash
sudo sshd -t
```

21. Describe the security benefits of disabling direct root SSH login and using a non-root administrative account.
22. Explain why SSH host key verification should not be disabled casually.
23. Identify methods for monitoring SSH authentication attempts:

```bash
sudo journalctl -u ssh
```

On some distributions, use:

```bash
sudo journalctl -u sshd
```

24. Describe how fail2ban can help protect SSH services against repeated authentication attempts.

**Important:** Do not disable password authentication until public-key login has been tested successfully in a separate session. Always preserve a recovery connection when modifying SSH settings.

### Exercise 10 — Network File Transfer

**Objective:** Transfer files securely between Linux systems and synchronize directories.

1. Explain the differences between SCP, SFTP, FTP, TFTP, and rsync.
2. Identify which of these protocols use SSH for transport.
3. Identify the default ports:

| Protocol | Default Port | Transport |
|---|---:|---|
| SSH | 22 | TCP |
| SCP | 22 | TCP |
| SFTP | 22 | TCP |
| FTP Control | 21 | TCP |
| TFTP | 69 | UDP |
| rsync Daemon | 873 | TCP |

4. Create a test directory:

```bash
mkdir -p ~/network-transfer/source
```

5. Create a test file:

```bash
echo "RootBound Network Transfer" > ~/network-transfer/source/test.txt
```

6. Copy a file to a remote Linux system using SCP:

```bash
scp ~/network-transfer/source/test.txt \
username@192.168.1.100:/tmp/
```

7. Copy a remote file to your local machine:

```bash
scp username@192.168.1.100:/tmp/test.txt \
~/network-transfer/
```

8. Copy an entire directory recursively:

```bash
scp -r ~/network-transfer/source \
username@192.168.1.100:/tmp/
```

9. Connect to a remote server using SFTP:

```bash
sftp username@192.168.1.100
```

10. Practice the following SFTP commands:

```text
pwd
lpwd
ls
lls
cd
lcd
get
put
mkdir
rename
rm
bye
```

11. Upload and download a test file using SFTP.
12. Synchronize a local directory with a remote directory using rsync:

```bash
rsync -av ~/network-transfer/source/ \
username@192.168.1.100:/tmp/rootbound-backup/
```

13. Explain the difference between these two paths:

```text
source/
source
```

14. Perform a dry run before synchronization:

```bash
rsync -av --dry-run ~/network-transfer/source/ \
username@192.168.1.100:/tmp/rootbound-backup/
```

15. Display transfer progress:

```bash
rsync -av --progress ~/network-transfer/source/ \
username@192.168.1.100:/tmp/rootbound-backup/
```

16. Explain the purpose of `--delete` and why it must be used carefully.
17. Synchronize files over SSH using a non-default SSH port.
18. Explain why FTP sends credentials and data without encryption by default.
19. Describe the differences between active and passive FTP.
20. Explain why TFTP is not suitable for general secure file transfer.
21. Compare the use cases of SCP, SFTP, and rsync.
22. Verify the transferred files using:

```bash
ls -l
diff
sha256sum
```

### Exercise 11 — Testing Connectivity with ping

**Objective:** Use ICMP diagnostics to investigate network reachability and latency.

1. Test connectivity to the local loopback address:

```bash
ping -c 4 127.0.0.1
```

2. Identify your default gateway:

```bash
ip route
```

3. Test connectivity to your default gateway:

```bash
ping -c 4 192.168.1.1
```

Replace the address with your actual gateway.

4. Test connectivity to an external IP address:

```bash
ping -c 4 8.8.8.8
```

5. Test connectivity to a hostname:

```bash
ping -c 4 google.com
```

6. Compare the results of IP-based and hostname-based tests.
7. Send a specific number of packets:

```bash
ping -c 10 8.8.8.8
```

8. Change the packet interval:

```bash
ping -i 2 -c 5 8.8.8.8
```

9. Set a different ICMP payload size:

```bash
ping -s 1000 -c 5 8.8.8.8
```

10. Force IPv4:

```bash
ping -4 -c 4 google.com
```

11. Force IPv6:

```bash
ping -6 -c 4 google.com
```

12. Record the following statistics:

   - Packets transmitted.
   - Packets received.
   - Packet loss percentage.
   - Minimum RTT.
   - Average RTT.
   - Maximum RTT.

13. Explain the differences between latency, packet loss, and jitter.
14. Describe at least five reasons why a ping request might fail.
15. Explain why a successful ping does not guarantee that an application service is available.
16. Use ping results to distinguish a local network problem from a possible external connectivity problem.

### Exercise 12 — Tracing Routes with traceroute

**Objective:** Analyze network paths and investigate routing behavior.

1. Install traceroute if it is not available.
2. Trace the route to an external hostname:

```bash
traceroute google.com
```

3. Trace the route to an external IP address:

```bash
traceroute 8.8.8.8
```

4. Display numeric IP addresses without hostname resolution:

```bash
traceroute -n google.com
```

5. Limit the maximum number of hops:

```bash
traceroute -m 15 google.com
```

6. Change the number of probes per hop:

```bash
traceroute -q 2 google.com
```

7. Perform an ICMP-based trace:

```bash
traceroute -I google.com
```

8. Perform a TCP-based trace toward HTTPS:

```bash
traceroute -T -p 443 google.com
```

9. Use tracepath to investigate the route and Path MTU:

```bash
tracepath google.com
```

10. Install and run MTR:

```bash
mtr google.com
```

11. Generate a report:

```bash
mtr -r -c 10 google.com
```

12. Record the number of hops and the response times.
13. Identify where the largest latency changes occur.
14. Explain why some routers display asterisks.
15. Explain why an intermediate router with high response time does not necessarily indicate slow packet forwarding.
16. Compare traceroute and MTR.

### Exercise 13 — Inspecting Connections with ss

**Objective:** Inspect listening ports, active connections, and socket states.

1. Display all listening TCP and UDP sockets:

```bash
sudo ss -tuln
```

2. Display all TCP connections:

```bash
ss -ta
```

3. Display all UDP sockets:

```bash
ss -ua
```

4. Display established TCP connections:

```bash
ss -t state established
```

5. Display socket statistics:

```bash
ss -s
```

6. Display process information associated with sockets:

```bash
sudo ss -tulnp
```

7. Inspect the SSH listening port:

```bash
sudo ss -tulnp 'sport = :22'
```

8. Inspect connections involving HTTPS:

```bash
ss -tn '( sport = :443 or dport = :443 )'
```

9. Display IPv4 sockets:

```bash
ss -4 -tuln
```

10. Display IPv6 sockets:

```bash
ss -6 -tuln
```

11. Identify the services listening on your system.
12. Identify the process and PID associated with each listening service.
13. Explain the differences between LISTEN and ESTABLISHED states.
14. Explain the meaning of SYN-SENT, TIME-WAIT, and CLOSE-WAIT.
15. Describe what unusually large socket queues may indicate.
16. Explain why a listening port does not necessarily mean that the service is accessible from other systems.

### Exercise 14 — Inspecting Network Traffic with tcpdump

**Objective:** Capture, filter, and analyze network packets.

1. Install tcpdump if it is not available.
2. List available capture interfaces:

```bash
sudo tcpdump -D
```

3. Capture traffic on your primary interface:

```bash
sudo tcpdump -i eth0
```

4. Capture a limited number of packets:

```bash
sudo tcpdump -i eth0 -c 20
```

5. Disable hostname and service name resolution:

```bash
sudo tcpdump -i eth0 -nn
```

6. Capture only ICMP traffic:

```bash
sudo tcpdump -i eth0 icmp
```

7. Capture DNS traffic:

```bash
sudo tcpdump -i eth0 port 53
```

8. Capture SSH traffic:

```bash
sudo tcpdump -i eth0 port 22
```

9. Capture packets involving a specific IP address:

```bash
sudo tcpdump -i eth0 host 192.168.1.100
```

10. Capture only TCP traffic:

```bash
sudo tcpdump -i eth0 tcp
```

11. Capture ARP requests and replies:

```bash
sudo tcpdump -i eth0 arp
```

12. Combine filters using logical operators:

```bash
sudo tcpdump -i eth0 'tcp and port 443'
```

13. Save packets to a capture file:

```bash
sudo tcpdump -i eth0 -w network-capture.pcap
```

14. Read the saved capture:

```bash
tcpdump -nn -r network-capture.pcap
```

15. Display packet contents in hexadecimal and ASCII:

```bash
sudo tcpdump -i eth0 -X -c 5
```

16. Generate DNS traffic in another terminal and inspect the corresponding packets.
17. Generate a TCP connection and inspect its handshake.
18. Explain the differences between capture filters and display filters.
19. Open a capture file with Wireshark or TShark, if available.
20. Identify the source address, destination address, protocol, and packet length of selected packets.

**Important:** Only capture traffic on systems and networks where you have permission. Packet captures can contain sensitive information.

### Exercise 15 — Monitoring Network Usage

**Objective:** Monitor bandwidth, interface statistics, and network traffic over time.

1. Display interface traffic counters:

```bash
ip -s link
```

2. Identify received and transmitted byte counters.
3. Inspect interface errors and dropped packets.
4. Install nload and monitor your primary interface:

```bash
nload
```

5. Monitor a specific interface:

```bash
nload eth0
```

6. Install iftop and inspect network connections:

```bash
sudo iftop -i eth0
```

7. Identify the remote hosts consuming the most bandwidth.
8. Install nethogs and identify processes generating network traffic:

```bash
sudo nethogs
```

9. Install vnstat and inspect historical network usage:

```bash
vnstat
```

10. Display daily traffic statistics:

```bash
vnstat -d
```

11. Display monthly traffic statistics:

```bash
vnstat -m
```

12. Install sysstat and inspect network device statistics:

```bash
sar -n DEV 1 5
```

13. Inspect network error statistics:

```bash
sar -n EDEV 1 5
```

14. Inspect Ethernet link information:

```bash
sudo ethtool eth0
```

15. Inspect driver-specific interface statistics:

```bash
sudo ethtool -S eth0
```

16. Compare the purposes of:
    - nload
    - iftop
    - nethogs
    - vnstat
    - sar
    - bmon

17. Explain the differences between real-time monitoring and historical monitoring.
18. Identify at least three possible causes of high network utilization.
19. Explain why interface counters may reset after a reboot or interface reinitialization.
20. Create a short report containing:
    - Interface name.
    - Total received data.
    - Total transmitted data.
    - Current traffic rate.
    - Interface errors.
    - Interface drops.
    - Highest observed traffic usage.

### Exercise 16 — Network Troubleshooting with Command Pipelines

**Objective:** Combine Linux networking commands to investigate real-world connectivity problems.

1. Display the active network interfaces:

```bash
ip -br link
```

2. Display IP addresses in a compact format:

```bash
ip -br addr
```

3. Display the routing table:

```bash
ip route
```

4. Display listening ports:

```bash
sudo ss -tulnp
```

5. Identify DNS resolver information:

```bash
resolvectl status
```

6. Display the current neighbor table:

```bash
ip neigh show
```

7. Find listening TCP ports:

```bash
sudo ss -tlnp
```

8. Count listening TCP sockets:

```bash
sudo ss -tlnH | wc -l
```

9. Find SSH-related connections:

```bash
sudo ss -tnp | grep ':22'
```

10. Identify the default gateway:

```bash
ip route | grep '^default'
```

11. Inspect network interface counters:

```bash
ip -s link
```

12. Find DNS-related log entries:

```bash
journalctl -b | grep -i dns
```

13. Identify the route used to reach a specific destination:

```bash
ip route get 8.8.8.8
```

14. Capture DNS and SSH traffic:

```bash
sudo tcpdump -i any -nn 'port 53 or port 22'
```

15. Explain how pipes and text-processing commands can help automate network investigations.

16. Create a short command sequence that collects:
    - Network interface information.
    - IP addresses.
    - Routing table.
    - DNS configuration.
    - Listening ports.
    - Interface statistics.

17. Save the output into a file:

```bash
{
    echo "===== Network Interfaces ====="
    ip -br link

    echo "===== IP Addresses ====="
    ip -br addr

    echo "===== Routing Table ====="
    ip route

    echo "===== DNS Configuration ====="
    resolvectl status

    echo "===== Listening Ports ====="
    sudo ss -tulnp

    echo "===== Interface Statistics ====="
    ip -s link
} > network-report.txt 2>&1
```

18. Review the generated report and identify any unexpected configuration.

### Exercise 17 — Network Troubleshooting Scenarios

**Objective:** Apply networking knowledge to diagnose realistic problems.

For each scenario:

1. Identify the possible cause.
2. Select appropriate diagnostic commands.
3. Collect evidence.
4. Explain your findings.
5. Suggest a solution without making unnecessary configuration changes.

**Scenario 1 — No Network Connectivity**

A Linux system cannot access any external network resources.

Investigate:

- Interface state.
- IP address configuration.
- Default gateway.
- Routing table.
- Local network connectivity.
- External connectivity.

Useful commands:

```bash
ip link show
ip addr show
ip route
ping -c 4 127.0.0.1
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
```

**Scenario 2 — DNS Resolution Failure**

A system can reach external IP addresses but cannot access websites using hostnames.

Investigate:

- DNS resolver configuration.
- `/etc/resolv.conf`.
- `/etc/hosts`.
- Name service switch configuration.
- DNS server availability.
- DNS query responses.

Useful commands:

```bash
cat /etc/resolv.conf
cat /etc/hosts
getent hosts google.com
resolvectl status
dig google.com
```

**Scenario 3 — SSH Connection Failure**

A remote Linux server is reachable, but SSH connections fail.

Investigate:

- SSH service status.
- Listening port.
- Firewall rules.
- SSH configuration.
- Authentication logs.
- Network connectivity.

Useful commands:

```bash
ping -c 4 192.168.1.100
sudo ss -tulnp
sudo systemctl status ssh
sudo journalctl -u ssh
```

Use `sshd` instead of `ssh` where appropriate.

**Scenario 4 — High Network Latency**

Users report that applications respond slowly.

Investigate:

- Round-trip time.
- Packet loss.
- Network path.
- Interface errors.
- Traffic utilization.
- Congestion.

Useful commands:

```bash
ping -c 10 8.8.8.8
mtr -r -c 10 8.8.8.8
ip -s link
sudo iftop
```

**Scenario 5 — Unexpected Open Port**

A Linux server is listening on an unexpected network port.

Investigate:

- Listening sockets.
- Associated process.
- Process owner.
- Service configuration.
- Firewall exposure.

Useful commands:

```bash
sudo ss -tulnp
ps aux
systemctl --type=service --state=running
```

**Scenario 6 — DHCP Address Assignment Failure**

A Linux system does not receive an IP address automatically.

Investigate:

- Interface state.
- DHCP client configuration.
- DHCP server availability.
- DHCP lease information.
- DHCP-related logs.
- VLAN or relay configuration.

Useful commands:

```bash
ip link show
ip addr show
nmcli device status
journalctl -b | grep -i dhcp
```

**Scenario 7 — Network Traffic Is Unusually High**

A server is using more bandwidth than expected.

Investigate:

- Interface traffic counters.
- Active connections.
- Processes generating network traffic.
- Remote destinations.
- Historical traffic usage.

Useful commands:

```bash
ip -s link
sudo ss -tunap
sudo iftop
sudo nethogs
vnstat
```

**Scenario 8 — Website Is Not Accessible**

A Linux system cannot access a specific website.

Investigate:

- DNS resolution.
- Routing.
- TCP connectivity.
- Firewall restrictions.
- TLS or application-level failures.

Useful commands:

```bash
getent hosts example.com
dig example.com
traceroute example.com
ss -tn
curl -I https://example.com
```

Explain why a successful DNS lookup does not guarantee that the website is available.

### Exercise 18 — Final Challenge: Complete Linux Network Administration

**Objective:** Build, configure, inspect, secure, and troubleshoot a complete Linux network environment using the skills developed throughout Day 12.

Create an isolated virtual network containing at least two Linux virtual machines.

Use the following example environment:

| Component | Machine A | Machine B |
|---|---|---|
| Hostname | `rootbound-client` | `rootbound-server` |
| IPv4 Address | `192.168.100.10/24` | `192.168.100.20/24` |
| Role | Client | Server |
| SSH | Client | Server |
| File Transfer | Client | Server |
| Firewall | Enabled | Enabled |

The network should be isolated from production systems.

**Part 1 — Network Configuration**

1. Configure the hostnames.
2. Identify the active network interfaces.
3. Configure the IP addresses.
4. Verify subnet membership.
5. Inspect MAC addresses.
6. Verify connectivity between both machines.
7. Document the routing tables.
8. Identify the default gateway if one exists.

**Part 2 — Network Services**

1. Configure SSH on Machine B.
2. Verify that the SSH server is listening.
3. Connect from Machine A.
4. Configure public-key authentication.
5. Verify key-based login.
6. Inspect authentication logs.
7. Explain the SSH server configuration used.

**Part 3 — DHCP and DNS**

1. Explain how DHCP would assign addresses in this network.
2. If a DHCP server is available in the isolated environment, configure a small address pool.
3. Create or configure DHCP reservations for both machines.
4. Configure hostname resolution using a test DNS server or `/etc/hosts`.
5. Verify hostname resolution from both machines.
6. Inspect DNS queries using `dig` and `tcpdump`.

If no DHCP or DNS server is available, document the required configuration and demonstrate the client-side diagnostic steps without installing unnecessary services.

**Part 4 — Routing and Connectivity**

1. Verify connectivity between both machines.
2. Inspect the routing table.
3. Use `ip route get` to identify the selected route.
4. Run traceroute between the systems.
5. Explain how traffic would be routed if the machines were placed in different subnets.
6. Configure a temporary static route only if a second test subnet and router are available.

**Part 5 — Firewall Configuration**

1. Inspect the current firewall configuration.
2. Allow SSH access from the test network.
3. Configure the firewall to permit only the required test services.
4. Verify that permitted services are accessible.
5. Verify that an intentionally blocked test port is inaccessible.
6. Explain the differences between DROP and REJECT.
7. Document the firewall rules.
8. Restore the original firewall configuration after testing.

**Part 6 — Network File Transfer**

1. Create a test directory on Machine A.
2. Create several test files.
3. Transfer the files to Machine B using SCP.
4. Connect to Machine B using SFTP.
5. Upload and download a test file.
6. Synchronize the directory using rsync.
7. Verify the transferred files using SHA-256 checksums.
8. Document the commands and results.

**Part 7 — Network Monitoring**

1. Inspect the network interfaces on both machines.
2. Display interface statistics.
3. Monitor network usage with nload or bmon.
4. Identify active connections with ss.
5. Capture test traffic using tcpdump.
6. Generate ICMP traffic and inspect it.
7. Generate SSH traffic and inspect the TCP connection.
8. Save a packet capture for analysis.
9. Compare transmitted and received traffic.

**Part 8 — Troubleshooting**

Simulate or investigate the following problems in the isolated environment:

1. A network interface is down.
2. An incorrect IP address is configured.
3. A missing route prevents communication.
4. DNS resolution fails.
5. SSH is not listening.
6. A firewall blocks an expected connection.
7. File transfer fails because of permissions.
8. Network traffic is unexpectedly high.

For each problem:

- Identify the symptoms.
- Collect diagnostic information.
- Determine the likely cause.
- Apply a controlled correction.
- Verify that the problem is resolved.
- Document the final result.

**Part 9 — Final Network Administration Report**

Create a file named:

```text
network-administration-report.md
```

The report should contain:

1. Network topology.
2. Machine hostnames and roles.
3. IP addressing information.
4. MAC addresses.
5. Subnet information.
6. Routing configuration.
7. DNS configuration.
8. DHCP configuration or design.
9. SSH configuration.
10. Firewall rules.
11. File transfer results.
12. Network monitoring results.
13. Packet capture observations.
14. Troubleshooting scenarios and solutions.
15. Lessons learned.

Include relevant command outputs and screenshots where appropriate.

### Exercise 19 — Networking Knowledge Check

**Objective:** Evaluate your understanding of Linux networking concepts and tools.

Answer the following questions without immediately referring to the documentation.

1. What is the difference between LAN and WAN?
2. What are the seven layers of the OSI model?
3. How does the TCP/IP model differ from the OSI model?
4. What is the difference between TCP and UDP?
5. What is the purpose of a network port?
6. What is the difference between IPv4 and IPv6?
7. What does CIDR notation represent?
8. What is the purpose of a subnet mask?
9. What are the private IPv4 address ranges?
10. What is the purpose of a default gateway?
11. What is the difference between a MAC address and an IP address?
12. How does ARP resolve IPv4 addresses into MAC addresses?
13. What is the purpose of Ethernet switches?
14. What is the difference between DHCP and static IP configuration?
15. What are the four stages of the DHCP DORA process?
16. What is a DHCP reservation?
17. What is the purpose of a routing table?
18. What is the longest-prefix-match rule?
19. What is the difference between a default route and a static route?
20. What is the purpose of IP forwarding?
21. What is DNS and how does name resolution work?
22. What are the differences between A, AAAA, CNAME, MX, and PTR records?
23. Why can DNS use both UDP and TCP?
24. What is the purpose of Netfilter?
25. What are the differences between iptables and nftables?
26. What is the difference between ACCEPT, DROP, and REJECT?
27. What is the difference between UFW and firewalld?
28. Why should ICMPv6 not be blocked indiscriminately?
29. What is SSH and why is it preferred over Telnet?
30. What is the difference between private and public SSH keys?
31. What is the purpose of `authorized_keys`?
32. What are the differences between SCP, SFTP, and rsync?
33. What is the difference between FTP and TFTP?
34. How does ping test network connectivity?
35. How does traceroute identify intermediate network hops?
36. What is the difference between latency and packet loss?
37. What is the purpose of the `ss` command?
38. How does tcpdump capture network traffic?
39. What is the difference between iftop and nethogs?
40. What is the difference between real-time and historical network monitoring?

---

**Goal:** Develop practical Linux networking skills by configuring network interfaces and IP addressing, understanding TCP/IP and subnetting, managing DHCP, routing, and DNS, securing systems with firewalls and SSH, transferring files across networks, and troubleshooting connectivity and performance issues using essential Linux networking tools.

<p align="right">
  <a href="../Day-11/README.md">← Day 11</a>
  &nbsp; | &nbsp;
  <a href="../Day-13/README.md">Day 13 →</a>
  &nbsp; | &nbsp;
  <a href="#day-12--networking">Back to top ↑</a>
</p>
