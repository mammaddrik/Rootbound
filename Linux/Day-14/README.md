<p align="center">
  <img src="../../media/images/Linux/Day-14/image_01.png" alt="RootBound-Day-14">
</p>

# Day 14 — Network Troubleshooting

## Table of Contents

- [Day 14 — Network Troubleshooting](#day-14--network-troubleshooting)
  - [Table of Contents](#table-of-contents)
  - [Network Troubleshooting Fundamentals](#network-troubleshooting-fundamentals)
    - [Understanding Network Troubleshooting](#understanding-network-troubleshooting)
      - [Why Network Troubleshooting Is Important](#why-network-troubleshooting-is-important)
      - [Network Troubleshooting Layers](#network-troubleshooting-layers)
      - [Understanding the Difference Between Connectivity and Availability](#understanding-the-difference-between-connectivity-and-availability)
      - [Understanding Diagnostic Tools](#understanding-diagnostic-tools)
      - [Understanding Symptoms, Causes, and Root Causes](#understanding-symptoms-causes-and-root-causes)
      - [Understanding Network Troubleshooting Environments](#understanding-network-troubleshooting-environments)
    - [Understanding Common Network Problems](#understanding-common-network-problems)
      - [Physical Connectivity Problems](#physical-connectivity-problems)
      - [Network Interface Problems](#network-interface-problems)
      - [IP Addressing Problems](#ip-addressing-problems)
      - [Default Gateway and Routing Problems](#default-gateway-and-routing-problems)
      - [DNS Resolution Problems](#dns-resolution-problems)
      - [Firewall and Port Problems](#firewall-and-port-problems)
      - [TCP and UDP Connection Problems](#tcp-and-udp-connection-problems)
      - [Network Performance Problems](#network-performance-problems)
      - [MTU and Packet Fragmentation Problems](#mtu-and-packet-fragmentation-problems)
      - [Intermittent Network Problems](#intermittent-network-problems)
    - [Following a Network Troubleshooting Methodology](#following-a-network-troubleshooting-methodology)
      - [Step 1 — Identify and Define the Problem](#step-1--identify-and-define-the-problem)
      - [Step 2 — Collect Initial Network Information](#step-2--collect-initial-network-information)
      - [Step 3 — Check Physical and Link Connectivity](#step-3--check-physical-and-link-connectivity)
      - [Step 4 — Verify IP Address Configuration](#step-4--verify-ip-address-configuration)
      - [Step 5 — Test Local Network Connectivity](#step-5--test-local-network-connectivity)
      - [Step 6 — Verify Routing](#step-6--verify-routing)
      - [Step 7 — Test External IP Connectivity](#step-7--test-external-ip-connectivity)
      - [Step 8 — Test DNS Resolution](#step-8--test-dns-resolution)
      - [Step 9 — Inspect Network Services and Ports](#step-9--inspect-network-services-and-ports)
      - [Step 10 — Inspect Firewall Rules](#step-10--inspect-firewall-rules)
      - [Step 11 — Trace the Network Path](#step-11--trace-the-network-path)
      - [Step 12 — Capture and Analyze Network Traffic](#step-12--capture-and-analyze-network-traffic)
      - [Step 13 — Apply the Corrective Action](#step-13--apply-the-corrective-action)
      - [Step 14 — Verify the Resolution](#step-14--verify-the-resolution)
      - [Step 15 — Document the Findings](#step-15--document-the-findings)
      - [Practical Troubleshooting Example](#practical-troubleshooting-example)
      - [Network Troubleshooting Best Practices](#network-troubleshooting-best-practices)
  - [ICMP and Network Diagnostics](#icmp-and-network-diagnostics)
    - [Understanding ICMP](#understanding-icmp)
      - [Why ICMP Is Important](#why-icmp-is-important)
      - [ICMP and the IP Protocol](#icmp-and-the-ip-protocol)
      - [ICMPv4 and ICMPv6](#icmpv4-and-icmpv6)
      - [ICMP Packet Structure](#icmp-packet-structure)
      - [ICMP and Network Communication](#icmp-and-network-communication)
      - [ICMP Does Not Guarantee Delivery](#icmp-does-not-guarantee-delivery)
      - [Inspecting ICMP Traffic in Linux](#inspecting-icmp-traffic-in-linux)
    - [Understanding ICMP Message Types](#understanding-icmp-message-types)
      - [Echo Request and Echo Reply](#echo-request-and-echo-reply)
      - [Destination Unreachable](#destination-unreachable)
      - [Time Exceeded](#time-exceeded)
      - [Redirect](#redirect)
      - [Parameter Problem](#parameter-problem)
      - [Fragmentation Needed and Packet Too Big](#fragmentation-needed-and-packet-too-big)
      - [Important ICMPv4 Message Types](#important-icmpv4-message-types)
      - [Important ICMPv6 Message Types](#important-icmpv6-message-types)
      - [ICMP Error Message Behavior](#icmp-error-message-behavior)
      - [Inspecting ICMP Message Types](#inspecting-icmp-message-types)
    - [Using ICMP for Network Troubleshooting](#using-icmp-for-network-troubleshooting)
      - [Testing Connectivity with ICMP](#testing-connectivity-with-icmp)
      - [Understanding Ping Output](#understanding-ping-output)
      - [Understanding Packet Loss](#understanding-packet-loss)
      - [Understanding Latency](#understanding-latency)
      - [Understanding TTL and Hop Limit](#understanding-ttl-and-hop-limit)
      - [Using ICMP to Diagnose Routing Problems](#using-icmp-to-diagnose-routing-problems)
      - [Using ICMP with Traceroute](#using-icmp-with-traceroute)
      - [Using ICMP for Path MTU Discovery](#using-icmp-for-path-mtu-discovery)
      - [Using ICMP with Firewall Diagnostics](#using-icmp-with-firewall-diagnostics)
      - [Understanding ICMP Security Considerations](#understanding-icmp-security-considerations)
      - [Practical ICMP Diagnostic Workflow](#practical-icmp-diagnostic-workflow)
      - [ICMP Best Practices](#icmp-best-practices)
  - [Testing Network Connectivity](#testing-network-connectivity)
    - [Working with ping](#working-with-ping)
      - [Understanding How ping Works](#understanding-how-ping-works)
      - [Basic ping Syntax](#basic-ping-syntax)
      - [Sending a Specific Number of Packets](#sending-a-specific-number-of-packets)
      - [Setting the Interval Between Packets](#setting-the-interval-between-packets)
      - [Setting the Packet Size](#setting-the-packet-size)
      - [Setting the Time to Live](#setting-the-time-to-live)
      - [Using IPv4 and IPv6](#using-ipv4-and-ipv6)
      - [Specifying the Source Interface or Address](#specifying-the-source-interface-or-address)
      - [Setting a Timeout](#setting-a-timeout)
      - [Displaying Timestamps](#displaying-timestamps)
      - [Quiet and Summary Output](#quiet-and-summary-output)
      - [Understanding ping Output](#understanding-ping-output-1)
      - [Understanding ping Exit Status](#understanding-ping-exit-status)
      - [Working with ping in Shell Scripts](#working-with-ping-in-shell-scripts)
      - [Limitations of ping](#limitations-of-ping)
    - [Understanding Packet Loss and Latency](#understanding-packet-loss-and-latency)
      - [Understanding Packet Loss](#understanding-packet-loss-1)
      - [Calculating Packet Loss](#calculating-packet-loss)
      - [Understanding the Effects of Packet Loss](#understanding-the-effects-of-packet-loss)
      - [Identifying Packet Loss with ping](#identifying-packet-loss-with-ping)
      - [Understanding Latency](#understanding-latency-1)
      - [Understanding Round-Trip Time Measurements](#understanding-round-trip-time-measurements)
      - [Understanding Jitter](#understanding-jitter)
      - [Understanding the Relationship Between Packet Loss, Latency, and Jitter](#understanding-the-relationship-between-packet-loss-latency-and-jitter)
      - [Understanding Network Congestion](#understanding-network-congestion)
      - [Monitoring Packet Loss and Latency Over Time](#monitoring-packet-loss-and-latency-over-time)
      - [Investigating Packet Loss with Additional Tools](#investigating-packet-loss-with-additional-tools)
      - [Understanding ICMP Rate Limiting](#understanding-icmp-rate-limiting)
      - [Understanding Bandwidth and Throughput](#understanding-bandwidth-and-throughput)
    - [Testing Network Reachability](#testing-network-reachability)
      - [Understanding Different Types of Reachability](#understanding-different-types-of-reachability)
      - [Testing Local Connectivity](#testing-local-connectivity)
      - [Testing Local Network Reachability](#testing-local-network-reachability)
      - [Testing Remote IP Reachability](#testing-remote-ip-reachability)
      - [Testing Reachability Through Hostnames](#testing-reachability-through-hostnames)
      - [Testing TCP Service Reachability](#testing-tcp-service-reachability)
      - [Understanding Connection Results](#understanding-connection-results)
      - [Using Multiple Tests to Verify Reachability](#using-multiple-tests-to-verify-reachability)
      - [Understanding Reachability in Multi-Homed Systems](#understanding-reachability-in-multi-homed-systems)
      - [Understanding Asymmetric Routing](#understanding-asymmetric-routing)
      - [Reachability and Firewall Behavior](#reachability-and-firewall-behavior)
      - [Reachability Testing Best Practices](#reachability-testing-best-practices)
  - [Tracing Network Routes](#tracing-network-routes)
    - [Understanding Traceroute](#understanding-traceroute)
      - [Understanding the Purpose of Traceroute](#understanding-the-purpose-of-traceroute)
      - [Understanding TTL and Hop Limits](#understanding-ttl-and-hop-limits)
      - [How Traceroute Works](#how-traceroute-works)
      - [Understanding Network Hops](#understanding-network-hops)
      - [Understanding Traceroute Probe Methods](#understanding-traceroute-probe-methods)
      - [Understanding Traceroute Limitations](#understanding-traceroute-limitations)
    - [Working with traceroute](#working-with-traceroute)
      - [Installing traceroute](#installing-traceroute)
      - [Basic traceroute Syntax](#basic-traceroute-syntax)
      - [Reading Basic Traceroute Output](#reading-basic-traceroute-output)
      - [Setting the Maximum Number of Hops](#setting-the-maximum-number-of-hops)
      - [Setting the Number of Probes Per Hop](#setting-the-number-of-probes-per-hop)
      - [Setting the Maximum Wait Time](#setting-the-maximum-wait-time)
      - [Disabling Hostname Resolution](#disabling-hostname-resolution)
      - [Using IPv4 and IPv6](#using-ipv4-and-ipv6-1)
      - [Using ICMP Probes](#using-icmp-probes)
      - [Using TCP Probes](#using-tcp-probes)
      - [Specifying the Source Address](#specifying-the-source-address)
      - [Specifying the Source Interface](#specifying-the-source-interface)
      - [Setting the Initial and Maximum TTL](#setting-the-initial-and-maximum-ttl)
      - [Understanding Asterisks in Traceroute](#understanding-asterisks-in-traceroute)
      - [Saving Traceroute Results](#saving-traceroute-results)
      - [Practical Traceroute Examples](#practical-traceroute-examples)
      - [Understanding the Difference Between Traceroute and Ping](#understanding-the-difference-between-traceroute-and-ping)
    - [Understanding Tracepath and MTR](#understanding-tracepath-and-mtr)
      - [Understanding tracepath](#understanding-tracepath)
      - [Installing tracepath](#installing-tracepath)
      - [Basic tracepath Syntax](#basic-tracepath-syntax)
      - [Reading tracepath Output](#reading-tracepath-output)
      - [Understanding Path MTU Discovery](#understanding-path-mtu-discovery)
      - [Understanding MTU-Related Problems](#understanding-mtu-related-problems)
      - [Understanding MTR](#understanding-mtr)
      - [Installing MTR](#installing-mtr)
      - [Running MTR Interactively](#running-mtr-interactively)
      - [Understanding MTR Output](#understanding-mtr-output)
      - [Running MTR in Report Mode](#running-mtr-in-report-mode)
      - [Disabling Reverse DNS Resolution](#disabling-reverse-dns-resolution)
      - [Using TCP and UDP Modes](#using-tcp-and-udp-modes)
      - [Using IPv4 and IPv6 with MTR](#using-ipv4-and-ipv6-with-mtr)
      - [Saving MTR Reports](#saving-mtr-reports)
      - [Comparing traceroute, tracepath, and MTR](#comparing-traceroute-tracepath-and-mtr)
    - [Analyzing Network Hops](#analyzing-network-hops)
      - [Understanding the Structure of a Network Path](#understanding-the-structure-of-a-network-path)
      - [Understanding Hop Numbers](#understanding-hop-numbers)
      - [Analyzing Hop Response Times](#analyzing-hop-response-times)
      - [Identifying Possible Latency Problems](#identifying-possible-latency-problems)
      - [Understanding Packet Loss at Individual Hops](#understanding-packet-loss-at-individual-hops)
      - [Understanding Missing Hops](#understanding-missing-hops)
      - [Understanding Private and Public IP Addresses in Traces](#understanding-private-and-public-ip-addresses-in-traces)
      - [Understanding Routing Changes](#understanding-routing-changes)
      - [Understanding Load Balancing](#understanding-load-balancing)
      - [Investigating a Routing Problem Step by Step](#investigating-a-routing-problem-step-by-step)
      - [Common Traceroute Analysis Scenarios](#common-traceroute-analysis-scenarios)
      - [Best Practices for Analyzing Network Hops](#best-practices-for-analyzing-network-hops)
  - [Inspecting Network Connections](#inspecting-network-connections)
    - [Understanding Network Sockets](#understanding-network-sockets)
      - [Understanding the Purpose of Network Sockets](#understanding-the-purpose-of-network-sockets)
      - [Understanding Socket Components](#understanding-socket-components)
      - [Understanding Socket Address Families](#understanding-socket-address-families)
      - [Understanding Socket Types](#understanding-socket-types)
      - [Understanding TCP and UDP Sockets](#understanding-tcp-and-udp-sockets)
      - [Understanding TCP Socket States](#understanding-tcp-socket-states)
      - [Understanding Listening Sockets](#understanding-listening-sockets)
      - [Understanding Local and Remote Endpoints](#understanding-local-and-remote-endpoints)
      - [Understanding Unix Domain Sockets](#understanding-unix-domain-sockets)
      - [Understanding Socket Buffers](#understanding-socket-buffers)
      - [Understanding Socket Backlogs](#understanding-socket-backlogs)
      - [Inspecting Socket Information with ss](#inspecting-socket-information-with-ss)
    - [Working with netstat](#working-with-netstat)
      - [Installing netstat](#installing-netstat)
      - [Basic netstat Syntax](#basic-netstat-syntax)
      - [Displaying All Network Connections](#displaying-all-network-connections)
      - [Displaying TCP Connections](#displaying-tcp-connections)
      - [Displaying UDP Connections](#displaying-udp-connections)
      - [Displaying Listening Ports](#displaying-listening-ports)
      - [Displaying Numeric Addresses and Ports](#displaying-numeric-addresses-and-ports)
      - [Displaying Process Information](#displaying-process-information)
      - [Understanding netstat Output](#understanding-netstat-output)
      - [Displaying Established Connections](#displaying-established-connections)
      - [Displaying Network Routing Information](#displaying-network-routing-information)
      - [Displaying Interface Statistics](#displaying-interface-statistics)
      - [Displaying Protocol Statistics](#displaying-protocol-statistics)
      - [Displaying IPv4 and IPv6 Connections](#displaying-ipv4-and-ipv6-connections)
      - [Filtering netstat Output](#filtering-netstat-output)
      - [Comparing netstat and ss](#comparing-netstat-and-ss)
      - [Important Limitations of netstat](#important-limitations-of-netstat)
    - [Inspecting Listening Ports and Connections](#inspecting-listening-ports-and-connections)
      - [Understanding Listening Ports](#understanding-listening-ports)
      - [Understanding Listening Addresses](#understanding-listening-addresses)
      - [Listing All Listening TCP and UDP Ports](#listing-all-listening-tcp-and-udp-ports)
      - [Inspecting a Specific Port](#inspecting-a-specific-port)
      - [Finding Which Process Uses a Port](#finding-which-process-uses-a-port)
      - [Understanding Port Conflicts](#understanding-port-conflicts)
      - [Inspecting Established TCP Connections](#inspecting-established-tcp-connections)
      - [Inspecting Connections to a Specific Remote Address](#inspecting-connections-to-a-specific-remote-address)
      - [Understanding Connection States During Troubleshooting](#understanding-connection-states-during-troubleshooting)
      - [Inspecting Connection Information with ss](#inspecting-connection-information-with-ss)
      - [Inspecting Established SSH Connections](#inspecting-established-ssh-connections)
      - [Inspecting Network Connections with lsof](#inspecting-network-connections-with-lsof)
      - [Inspecting Connections with fuser](#inspecting-connections-with-fuser)
      - [Investigating Unexpected Listening Ports](#investigating-unexpected-listening-ports)
    - [Analyzing Network Statistics](#analyzing-network-statistics)
      - [Understanding Network Statistics](#understanding-network-statistics)
      - [Monitoring Interface Statistics with ip](#monitoring-interface-statistics-with-ip)
      - [Monitoring Interface Statistics with netstat](#monitoring-interface-statistics-with-netstat)
      - [Monitoring Socket Statistics with ss](#monitoring-socket-statistics-with-ss)
      - [Monitoring Protocol Statistics with netstat](#monitoring-protocol-statistics-with-netstat)
      - [Monitoring Protocol Statistics with nstat](#monitoring-protocol-statistics-with-nstat)
      - [Understanding TCP Retransmissions](#understanding-tcp-retransmissions)
      - [Understanding UDP Errors](#understanding-udp-errors)
      - [Monitoring Network Statistics with /proc](#monitoring-network-statistics-with-proc)
      - [Monitoring Network Activity Over Time](#monitoring-network-activity-over-time)
      - [Calculating Network Throughput from Interface Counters](#calculating-network-throughput-from-interface-counters)
      - [Monitoring Network Traffic with sar](#monitoring-network-traffic-with-sar)
      - [Understanding Network Statistics with ethtool](#understanding-network-statistics-with-ethtool)
      - [Identifying Common Network Problems from Statistics](#identifying-common-network-problems-from-statistics)
      - [Building a Simple Network Statistics Report](#building-a-simple-network-statistics-report)
      - [Best Practices for Analyzing Network Statistics](#best-practices-for-analyzing-network-statistics)
  - [Network Packet Analysis](#network-packet-analysis)
    - [Understanding Packet Analysis](#understanding-packet-analysis)
      - [Understanding Network Packets](#understanding-network-packets)
      - [Understanding Packet Encapsulation](#understanding-packet-encapsulation)
      - [Understanding Packet Capture](#understanding-packet-capture)
      - [Understanding Packet Capture Modes](#understanding-packet-capture-modes)
      - [Understanding Packet Capture Formats](#understanding-packet-capture-formats)
      - [Understanding Packet Capture Filters](#understanding-packet-capture-filters)
      - [Understanding Packet Analysis at Different Network Layers](#understanding-packet-analysis-at-different-network-layers)
      - [Understanding Promiscuous Mode](#understanding-promiscuous-mode)
      - [Understanding Packet Capture Limitations](#understanding-packet-capture-limitations)
    - [Working with tcpdump](#working-with-tcpdump)
      - [Installing tcpdump](#installing-tcpdump)
      - [Understanding tcpdump Syntax](#understanding-tcpdump-syntax)
      - [Listing Available Interfaces](#listing-available-interfaces)
      - [Capturing Traffic on a Specific Interface](#capturing-traffic-on-a-specific-interface)
      - [Controlling the Number of Captured Packets](#controlling-the-number-of-captured-packets)
      - [Displaying Numeric Addresses](#displaying-numeric-addresses)
      - [Increasing Packet Output Details](#increasing-packet-output-details)
      - [Displaying Packet Contents](#displaying-packet-contents)
      - [Saving Packet Captures](#saving-packet-captures)
      - [Reading Packet Capture Files](#reading-packet-capture-files)
      - [Controlling Packet Capture Length](#controlling-packet-capture-length)
      - [Capturing Traffic for a Limited Time](#capturing-traffic-for-a-limited-time)
      - [Capturing Traffic with Timestamps](#capturing-traffic-with-timestamps)
      - [Understanding tcpdump Exit and Capture Statistics](#understanding-tcpdump-exit-and-capture-statistics)
    - [Capturing and Filtering Network Traffic](#capturing-and-filtering-network-traffic)
      - [Understanding BPF Filter Expressions](#understanding-bpf-filter-expressions)
      - [Filtering Traffic by Host](#filtering-traffic-by-host)
      - [Filtering Traffic by Network](#filtering-traffic-by-network)
      - [Filtering Traffic by Port](#filtering-traffic-by-port)
      - [Combining Multiple Filters](#combining-multiple-filters)
      - [Understanding TCP Flags](#understanding-tcp-flags)
      - [Capturing the TCP Three-Way Handshake](#capturing-the-tcp-three-way-handshake)
      - [Capturing TCP Connection Termination](#capturing-tcp-connection-termination)
      - [Capturing DNS Traffic](#capturing-dns-traffic)
      - [Capturing HTTP and HTTPS Traffic](#capturing-http-and-https-traffic)
      - [Capturing ICMP Traffic](#capturing-icmp-traffic)
      - [Capturing ARP Traffic](#capturing-arp-traffic)
      - [Capturing Traffic to a File with Filters](#capturing-traffic-to-a-file-with-filters)
      - [Rotating Capture Files](#rotating-capture-files)
      - [Understanding Common tcpdump Filtering Examples](#understanding-common-tcpdump-filtering-examples)
      - [Best Practices for Packet Capturing](#best-practices-for-packet-capturing)
    - [Analyzing Packet Captures](#analyzing-packet-captures)
      - [Understanding Packet Capture Analysis](#understanding-packet-capture-analysis)
      - [Reading Basic tcpdump Output](#reading-basic-tcpdump-output)
      - [Analyzing a TCP Three-Way Handshake](#analyzing-a-tcp-three-way-handshake)
      - [Analyzing Failed TCP Connections](#analyzing-failed-tcp-connections)
      - [Analyzing TCP Retransmissions](#analyzing-tcp-retransmissions)
      - [Analyzing DNS Queries and Responses](#analyzing-dns-queries-and-responses)
      - [Analyzing HTTP Traffic](#analyzing-http-traffic)
      - [Analyzing HTTPS and TLS Traffic](#analyzing-https-and-tls-traffic)
      - [Analyzing ICMP Errors](#analyzing-icmp-errors)
      - [Analyzing ARP Communication](#analyzing-arp-communication)
      - [Analyzing Packet Timing](#analyzing-packet-timing)
      - [Understanding Packet Lengths and MTU Problems](#understanding-packet-lengths-and-mtu-problems)
      - [Analyzing Packet Captures with tcpdump](#analyzing-packet-captures-with-tcpdump)
      - [Understanding Packet Analysis Indicators](#understanding-packet-analysis-indicators)
      - [Building a Basic Packet Analysis Workflow](#building-a-basic-packet-analysis-workflow)
    - [Understanding Wireshark and tshark](#understanding-wireshark-and-tshark)
      - [Understanding Wireshark](#understanding-wireshark)
      - [Installing Wireshark](#installing-wireshark)
      - [Understanding the Wireshark Interface](#understanding-the-wireshark-interface)
      - [Capturing Traffic with Wireshark](#capturing-traffic-with-wireshark)
      - [Understanding Wireshark Capture Filters](#understanding-wireshark-capture-filters)
      - [Understanding Wireshark Display Filters](#understanding-wireshark-display-filters)
      - [Understanding Capture Filters vs. Display Filters](#understanding-capture-filters-vs-display-filters)
      - [Inspecting Packet Details in Wireshark](#inspecting-packet-details-in-wireshark)
      - [Following TCP Streams](#following-tcp-streams)
      - [Analyzing DNS Traffic in Wireshark](#analyzing-dns-traffic-in-wireshark)
      - [Analyzing TCP Problems in Wireshark](#analyzing-tcp-problems-in-wireshark)
      - [Understanding Wireshark Statistics](#understanding-wireshark-statistics)
      - [Saving and Exporting Wireshark Captures](#saving-and-exporting-wireshark-captures)
      - [Understanding tshark](#understanding-tshark)
      - [Installing tshark](#installing-tshark)
      - [Listing Capture Interfaces with tshark](#listing-capture-interfaces-with-tshark)
      - [Saving Packets with tshark](#saving-packets-with-tshark)
      - [Filtering Packets with tshark](#filtering-packets-with-tshark)
      - [Displaying Selected Packet Fields](#displaying-selected-packet-fields)
      - [Displaying Detailed Packet Information with tshark](#displaying-detailed-packet-information-with-tshark)
      - [Displaying Packet Statistics with tshark](#displaying-packet-statistics-with-tshark)
      - [Understanding tcpdump, Wireshark, and tshark](#understanding-tcpdump-wireshark-and-tshark)
      - [Choosing the Appropriate Tool](#choosing-the-appropriate-tool)
      - [Building a Simple Packet Analysis Report with tshark](#building-a-simple-packet-analysis-report-with-tshark)
      - [Packet Analysis Security and Privacy Considerations](#packet-analysis-security-and-privacy-considerations)
  - [Network Troubleshooting Scenarios](#network-troubleshooting-scenarios)
    - [Troubleshooting Connectivity Issues](#troubleshooting-connectivity-issues)
      - [Understanding Common Connectivity Problems](#understanding-common-connectivity-problems)
      - [Following a Systematic Connectivity Troubleshooting Methodology](#following-a-systematic-connectivity-troubleshooting-methodology)
      - [Inspecting Network Interfaces](#inspecting-network-interfaces)
      - [Understanding Interface States](#understanding-interface-states)
      - [Checking IP Address Configuration](#checking-ip-address-configuration)
      - [Checking the Routing Table](#checking-the-routing-table)
      - [Testing Loopback Connectivity](#testing-loopback-connectivity)
      - [Testing Local Network Connectivity](#testing-local-network-connectivity)
      - [Testing the Default Gateway](#testing-the-default-gateway)
      - [Testing External IP Connectivity](#testing-external-ip-connectivity)
      - [Testing Connectivity with Different Protocols](#testing-connectivity-with-different-protocols)
      - [Checking Network Interface Statistics](#checking-network-interface-statistics)
      - [Inspecting Physical Link Information](#inspecting-physical-link-information)
      - [Troubleshooting with Packet Capture](#troubleshooting-with-packet-capture)
      - [Example: Troubleshooting a System Without Internet Access](#example-troubleshooting-a-system-without-internet-access)
    - [Troubleshooting DNS Problems](#troubleshooting-dns-problems)
      - [Understanding Common DNS Problems](#understanding-common-dns-problems)
      - [Understanding the Linux DNS Resolution Process](#understanding-the-linux-dns-resolution-process)
      - [Inspecting DNS Configuration](#inspecting-dns-configuration)
      - [Checking systemd-resolved](#checking-systemd-resolved)
      - [Testing DNS Resolution with getent](#testing-dns-resolution-with-getent)
      - [Working with dig](#working-with-dig)
      - [Testing a Specific DNS Server](#testing-a-specific-dns-server)
      - [Checking DNS Response Details](#checking-dns-response-details)
      - [Troubleshooting DNS Timeouts](#troubleshooting-dns-timeouts)
      - [Checking DNS over TCP](#checking-dns-over-tcp)
      - [Understanding DNS Caching](#understanding-dns-caching)
      - [Inspecting Local Hostname Resolution](#inspecting-local-hostname-resolution)
      - [Checking DNS Search Domains](#checking-dns-search-domains)
      - [Understanding DNS Troubleshooting Results](#understanding-dns-troubleshooting-results)
      - [Example: Troubleshooting a Website That Cannot Be Resolved](#example-troubleshooting-a-website-that-cannot-be-resolved)
    - [Troubleshooting Routing Problems](#troubleshooting-routing-problems)
      - [Understanding Common Routing Problems](#understanding-common-routing-problems)
      - [Inspecting the Routing Table](#inspecting-the-routing-table)
      - [Understanding Route Selection](#understanding-route-selection)
      - [Checking the Route to a Destination](#checking-the-route-to-a-destination)
      - [Testing Gateway Reachability](#testing-gateway-reachability)
      - [Inspecting Network Routes with traceroute](#inspecting-network-routes-with-traceroute)
      - [Using tracepath](#using-tracepath)
      - [Using mtr for Continuous Route Analysis](#using-mtr-for-continuous-route-analysis)
      - [Adding a Static Route](#adding-a-static-route)
      - [Removing an Incorrect Route](#removing-an-incorrect-route)
      - [Replacing a Route](#replacing-a-route)
      - [Understanding Route Metrics](#understanding-route-metrics)
      - [Inspecting Policy Routing Rules](#inspecting-policy-routing-rules)
      - [Checking IP Forwarding](#checking-ip-forwarding)
      - [Understanding Asymmetric Routing](#understanding-asymmetric-routing-1)
      - [Understanding Common Routing Problems](#understanding-common-routing-problems-1)
      - [Example: Troubleshooting a Remote Network That Is Unreachable](#example-troubleshooting-a-remote-network-that-is-unreachable)
    - [Troubleshooting Port and Firewall Issues](#troubleshooting-port-and-firewall-issues)
      - [Understanding Network Ports](#understanding-network-ports)
      - [Checking Listening Ports with ss](#checking-listening-ports-with-ss)
      - [Checking a Specific Port](#checking-a-specific-port)
      - [Understanding Listening Addresses](#understanding-listening-addresses-1)
      - [Identifying the Process Using a Port](#identifying-the-process-using-a-port)
      - [Testing TCP Port Connectivity with nc](#testing-tcp-port-connectivity-with-nc)
      - [Understanding Connection Refused vs. Connection Timeout](#understanding-connection-refused-vs-connection-timeout)
      - [Inspecting Firewall Configuration with nftables](#inspecting-firewall-configuration-with-nftables)
      - [Inspecting Firewall Configuration with iptables](#inspecting-firewall-configuration-with-iptables)
      - [Troubleshooting with UFW](#troubleshooting-with-ufw)
      - [Troubleshooting with firewalld](#troubleshooting-with-firewalld)
      - [Understanding Stateful Firewall Rules](#understanding-stateful-firewall-rules)
      - [Inspecting Connection Tracking](#inspecting-connection-tracking)
      - [Understanding NAT and Port Forwarding Problems](#understanding-nat-and-port-forwarding-problems)
      - [Capturing Packets to Investigate Port Problems](#capturing-packets-to-investigate-port-problems)
      - [Checking Service Status and Logs](#checking-service-status-and-logs)
      - [Example: Troubleshooting an Unreachable SSH Server](#example-troubleshooting-an-unreachable-ssh-server)
    - [Analyzing Network Performance Problems](#analyzing-network-performance-problems)
      - [Understanding Network Performance Metrics](#understanding-network-performance-metrics)
      - [Understanding Latency](#understanding-latency-2)
      - [Measuring Packet Loss](#measuring-packet-loss)
      - [Understanding Jitter](#understanding-jitter-1)
      - [Measuring Network Throughput with iperf3](#measuring-network-throughput-with-iperf3)
      - [Monitoring Interface Throughput](#monitoring-interface-throughput)
      - [Monitoring Real-Time Network Usage](#monitoring-real-time-network-usage)
      - [Inspecting Network Interface Errors](#inspecting-network-interface-errors)
      - [Inspecting TCP Performance](#inspecting-tcp-performance)
      - [Understanding TCP Window Size](#understanding-tcp-window-size)
      - [Understanding MTU and Fragmentation Problems](#understanding-mtu-and-fragmentation-problems)
      - [Checking Network Congestion](#checking-network-congestion)
      - [Investigating Slow DNS as a Performance Problem](#investigating-slow-dns-as-a-performance-problem)
      - [Investigating Slow HTTP and HTTPS Connections](#investigating-slow-http-and-https-connections)
      - [Monitoring Network Statistics Over Time](#monitoring-network-statistics-over-time)
      - [Understanding Common Network Performance Problems](#understanding-common-network-performance-problems)
      - [Building a Network Performance Monitoring Script](#building-a-network-performance-monitoring-script)
      - [Establishing a Network Troubleshooting Baseline](#establishing-a-network-troubleshooting-baseline)
      - [Best Practices for Network Troubleshooting](#best-practices-for-network-troubleshooting)
      - [A Complete Network Troubleshooting Checklist](#a-complete-network-troubleshooting-checklist)
  - [Practical Exercises](#practical-exercises)
    - [Exercise 1: Inspecting Network Interfaces](#exercise-1-inspecting-network-interfaces)
    - [Exercise 2: Testing Network Connectivity with ping](#exercise-2-testing-network-connectivity-with-ping)
    - [Exercise 3: Analyzing Packet Loss and Latency](#exercise-3-analyzing-packet-loss-and-latency)
    - [Exercise 4: Tracing Network Routes](#exercise-4-tracing-network-routes)
    - [Exercise 5: Inspecting Network Connections with ss](#exercise-5-inspecting-network-connections-with-ss)
    - [Exercise 6: Working with netstat](#exercise-6-working-with-netstat)
    - [Exercise 7: Identifying Listening Ports and Processes](#exercise-7-identifying-listening-ports-and-processes)
    - [Exercise 8: Analyzing Network Statistics](#exercise-8-analyzing-network-statistics)
    - [Exercise 9: Understanding ICMP Messages](#exercise-9-understanding-icmp-messages)
    - [Exercise 10: Capturing Network Traffic with tcpdump](#exercise-10-capturing-network-traffic-with-tcpdump)
    - [Exercise 11: Capturing and Filtering Network Traffic](#exercise-11-capturing-and-filtering-network-traffic)
    - [Exercise 12: Saving and Reading Packet Captures](#exercise-12-saving-and-reading-packet-captures)
    - [Exercise 13: Analyzing DNS Traffic](#exercise-13-analyzing-dns-traffic)
    - [Exercise 14: Inspecting TCP Connections and the Three-Way Handshake](#exercise-14-inspecting-tcp-connections-and-the-three-way-handshake)
    - [Exercise 15: Inspecting Network Traffic with Wireshark](#exercise-15-inspecting-network-traffic-with-wireshark)
    - [Exercise 16: Working with tshark](#exercise-16-working-with-tshark)
    - [Exercise 17: Troubleshooting DNS Problems](#exercise-17-troubleshooting-dns-problems)
    - [Exercise 18: Troubleshooting Routing Problems](#exercise-18-troubleshooting-routing-problems)
    - [Exercise 19: Troubleshooting Port and Firewall Issues](#exercise-19-troubleshooting-port-and-firewall-issues)
    - [Exercise 20: Analyzing Network Performance](#exercise-20-analyzing-network-performance)
    - [Exercise 21: Building a Network Diagnostic Report](#exercise-21-building-a-network-diagnostic-report)
    - [Exercise 22: Comprehensive Network Troubleshooting Challenge](#exercise-22-comprehensive-network-troubleshooting-challenge)
    - [Exercise 23: Knowledge Check](#exercise-23-knowledge-check)

---


## Network Troubleshooting Fundamentals

Network troubleshooting is the systematic process of identifying, analyzing, diagnosing, and resolving problems that affect network connectivity, communication, performance, and reliability.

Linux provides a wide range of networking tools that help administrators investigate network interfaces, IP configurations, routing tables, DNS resolution, active connections, firewall rules, and network traffic.

Effective troubleshooting requires more than executing commands. Administrators must understand how network components interact, identify where communication fails, collect relevant evidence, and apply appropriate solutions without introducing additional problems.

This section introduces the fundamental concepts, common network problems, and systematic methodologies used to troubleshoot Linux networking environments.

### Understanding Network Troubleshooting

Network troubleshooting is the process of identifying the source of a network-related problem and restoring normal communication between systems.

Network problems can occur at different layers of the networking stack, from physical connectivity and Ethernet communication to IP routing, transport protocols, DNS resolution, and application services.

A successful troubleshooting process involves several important activities:

- Identifying the symptoms of a network problem.
- Determining which systems and services are affected.
- Collecting network configuration and diagnostic information.
- Testing connectivity between network devices.
- Identifying the component responsible for the failure.
- Applying corrective actions.
- Verifying that the problem has been resolved.
- Documenting the findings and applied solutions.

#### Why Network Troubleshooting Is Important

Network troubleshooting is essential because network failures can affect nearly every service running on a Linux system.

Common consequences of network problems include:

- Inability to access remote servers.
- Loss of Internet connectivity.
- Failure to resolve domain names.
- Unavailable network services.
- Interrupted file transfers.
- Slow application response times.
- Unexpected connection timeouts.
- Security and firewall-related communication failures.

For example, a Linux server may successfully communicate with another machine using its IP address but fail when accessing the same machine through its hostname.

This behavior suggests that basic IP connectivity may be working while DNS resolution is failing.

Understanding the difference between these symptoms helps administrators narrow down the possible causes instead of making unnecessary configuration changes.

#### Network Troubleshooting Layers

Network troubleshooting often follows the OSI model to identify problems at different communication layers.

| OSI Layer | Common Problems | Diagnostic Tools |
|---|---|---|
| Physical | Disconnected cables, hardware failures | `ethtool`, interface status |
| Data Link | Ethernet problems, incorrect MAC addresses | `ip link`, `ip neigh` |
| Network | Incorrect IP addresses, routing failures | `ip addr`, `ip route`, `ping` |
| Transport | Blocked TCP/UDP ports, connection failures | `ss`, `nc`, `nmap` |
| Session | Interrupted or unexpected sessions | `ss`, application logs |
| Presentation | TLS and certificate problems | `openssl`, `curl` |
| Application | DNS, HTTP, SSH, and service failures | `dig`, `curl`, `ssh`, application logs |

The OSI model is a useful troubleshooting framework, but real network failures do not always belong to only one layer. Multiple layers can contribute to the same problem.

#### Understanding the Difference Between Connectivity and Availability

Connectivity and service availability are related but different concepts.

**Network Connectivity**

Connectivity determines whether two systems can exchange network packets.

For example:

```bash
ping -c 4 192.168.1.10
```

A successful response indicates that ICMP Echo Requests and Replies were exchanged with the destination.

**Service Availability**

Service availability determines whether a specific application or network service is accepting and processing requests.

For example:

```bash
nc -vz 192.168.1.10 22
```

This command checks whether a TCP connection can be established to port 22.

A system may respond to ping while its SSH service is unavailable. Similarly, a system may block ICMP traffic while still accepting SSH connections.

Therefore, a successful ping does not guarantee that every service on the destination is working.

#### Understanding Diagnostic Tools

Linux includes several tools that help administrators investigate different aspects of network communication.

**Connectivity Testing**

- `ping` — Tests IP connectivity using ICMP Echo Requests.
- `tracepath` — Discovers network paths and helps investigate path MTU issues.
- `traceroute` — Identifies intermediate network hops.

**Network Configuration**

- `ip addr` — Displays IP addresses assigned to interfaces.
- `ip link` — Displays network interface information.
- `ip route` — Displays routing information.
- `ip neigh` — Displays neighbor and address-resolution information.

**Connection Inspection**

- `ss` — Inspects sockets and network connections.
- `netstat` — Displays network connections, routing information, and network statistics.

**DNS Diagnostics**

- `dig` — Performs DNS queries.
- `nslookup` — Queries DNS servers.
- `getent` — Retrieves information through the system's configured name-service databases.

**Packet Analysis**

- `tcpdump` — Captures and analyzes network packets.
- `tshark` — Provides command-line packet analysis.
- Wireshark — Provides graphical network packet analysis.

Different tools provide different types of evidence. Using them together helps build a more complete understanding of network behavior.

#### Understanding Symptoms, Causes, and Root Causes

A network troubleshooting investigation should distinguish between symptoms and their underlying causes.

For example:

| Symptom | Possible Cause |
|---|---|
| Cannot access the Internet | Missing default route |
| Cannot access a server by hostname | DNS resolution failure |
| Cannot connect to SSH | SSH service stopped or port blocked |
| High network latency | Congestion or routing problems |
| Frequent packet loss | Unstable connection or overloaded network |
| Connection timeout | Firewall filtering or unreachable destination |
| Connection refused | No service listening or active rejection |
| Intermittent connectivity | Link instability or changing network conditions |

These are possible explanations rather than definitive diagnoses.

The same symptom may have several different causes. Troubleshooting requires collecting evidence before deciding which component needs correction.

#### Understanding Network Troubleshooting Environments

Network troubleshooting may involve different environments:

**Local System Troubleshooting**

Investigating problems affecting the current Linux machine, including:

- Network interface configuration.
- IP address assignment.
- Local routing.
- DNS configuration.
- Local firewall rules.
- Running network services.

**Remote System Troubleshooting**

Investigating communication problems between the local machine and another system.

Examples include:

- SSH connection failures.
- Remote server timeouts.
- File transfer problems.
- Unavailable application ports.

**Network Infrastructure Troubleshooting**

Investigating problems involving network devices and infrastructure, such as:

- Routers.
- Switches.
- Firewalls.
- DHCP servers.
- DNS servers.
- Wireless access points.

Administrators may not have direct access to every network device. In these situations, local diagnostic results and information from network administrators are important.

### Understanding Common Network Problems

Network problems can have different causes and symptoms. Understanding common failure scenarios helps administrators identify possible issues more efficiently.

#### Physical Connectivity Problems

Physical connectivity problems occur when network hardware or transmission media cannot establish a reliable connection.

Common causes include:

- Disconnected Ethernet cables.
- Damaged network cables.
- Faulty network interface cards.
- Disabled network interfaces.
- Incorrect switch port configurations.
- Wireless signal interference.
- Power or hardware failures.

Inspect network interfaces:

```bash
ip link show
```

Display detailed interface information:

```bash
ip -details link show
```

Check Ethernet link information:

```bash
sudo ethtool eth0
```

Replace `eth0` with the actual interface name.

Important information includes:

- Interface state.
- Link detection status.
- Negotiated speed.
- Duplex mode.
- Supported link modes.

A physical link failure may prevent higher-level communication regardless of whether IP addresses and routes are configured correctly.

#### Network Interface Problems

Incorrect network interface configuration can prevent a Linux system from communicating with other devices.

Common problems include:

- Interface administratively disabled.
- Incorrect interface configuration.
- Missing IP addresses.
- Incorrect subnet prefixes.
- Duplicate IP addresses.
- Incorrect MTU configuration.
- Unexpected interface state changes.

Inspect available interfaces:

```bash
ip link show
```

Display assigned IP addresses:

```bash
ip addr show
```

Display interface statistics:

```bash
ip -s link
```

Temporarily enable an interface:

```bash
sudo ip link set eth0 up
```

Temporarily disable an interface:

```bash
sudo ip link set eth0 down
```

**Warning:** Disabling an interface used for SSH or remote administration can immediately disconnect your session.

#### IP Addressing Problems

IP addressing problems occur when a system has an incorrect or unusable IP configuration.

Common causes include:

- Incorrect static IP address.
- Incorrect subnet mask or prefix.
- Duplicate IP addresses.
- Missing DHCP lease.
- Incorrect gateway configuration.
- IPv4 and IPv6 configuration conflicts.

Inspect the current IP configuration:

```bash
ip addr show
```

Inspect the routing table:

```bash
ip route show
```

Display IPv6 addresses:

```bash
ip -6 addr show
```

Check whether a DHCP client has obtained an address:

```bash
nmcli device show
```

A system with an incorrect subnet prefix may incorrectly classify remote destinations as local or attempt to send local traffic through a gateway.

#### Default Gateway and Routing Problems

A default gateway is used when a destination does not match a more specific route in the routing table.

If the default route is missing or incorrect, a Linux system may communicate with local network devices but fail to reach remote networks.

Inspect the routing table:

```bash
ip route
```

Inspect the selected route to a destination:

```bash
ip route get 8.8.8.8
```

Display IPv6 routes:

```bash
ip -6 route
```

Common routing problems include:

- Missing default route.
- Incorrect gateway address.
- Incorrect network prefix.
- Conflicting routing rules.
- Incorrect route metrics.
- Unreachable next-hop routers.
- Missing routes on remote systems.

A route can exist in the local routing table while the next-hop router itself is unavailable. Therefore, routing information should be combined with connectivity tests.

#### DNS Resolution Problems

DNS problems occur when a system cannot correctly translate domain names into IP addresses.

Common causes include:

- Incorrect DNS server configuration.
- Unavailable DNS servers.
- Incorrect DNS records.
- Expired or unexpected DNS cache entries.
- Firewall restrictions on DNS traffic.
- Incorrect `/etc/resolv.conf` configuration.
- Problems with the system's name-service configuration.

Test name resolution:

```bash
getent hosts example.com
```

Query DNS directly:

```bash
dig example.com
```

Query a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

On systems using systemd-resolved:

```bash
resolvectl status
```

A useful diagnostic comparison is to test the destination by IP address and hostname separately.

If the IP address works but the hostname does not, investigate DNS and the system's name-resolution configuration.

However, this observation alone does not prove that DNS is the only problem.

#### Firewall and Port Problems

Firewalls control network traffic based on configured rules.

Incorrect firewall rules can prevent legitimate connections even when IP addressing and routing are correct.

Common causes include:

- Blocked TCP or UDP ports.
- Incorrect firewall policies.
- Missing allow rules.
- Incorrect source or destination restrictions.
- Firewall rules affecting forwarded traffic.
- Differences between IPv4 and IPv6 rules.

Inspect listening TCP and UDP sockets:

```bash
sudo ss -tulnp
```

Inspect UFW status:

```bash
sudo ufw status verbose
```

Inspect firewalld:

```bash
sudo firewall-cmd --list-all
```

Inspect nftables rules:

```bash
sudo nft list ruleset
```

Inspect iptables rules:

```bash
sudo iptables -L -n -v
```

Use the commands appropriate for the firewall system installed on the machine.

A firewall may silently drop packets or actively reject connections. These behaviors can produce different symptoms during troubleshooting.

#### TCP and UDP Connection Problems

Transport-layer problems affect communication between applications using TCP or UDP.

Common TCP problems include:

- Connection refused.
- Connection timeout.
- Connection reset.
- Failed TCP handshakes.
- Unexpected connection termination.
- Retransmissions caused by packet loss.

Common UDP problems include:

- Missing responses.
- Incorrect destination ports.
- Firewall filtering.
- Application-level timeouts.
- Packet loss.

Inspect TCP connections:

```bash
ss -tan
```

Inspect UDP sockets:

```bash
ss -uan
```

Check a specific TCP port:

```bash
nc -vz 192.168.1.10 22
```

The meanings of common connection results are different:

- **Connection refused:** A connection attempt received an explicit rejection, commonly because no service is listening or a firewall actively rejected it.
- **Connection timed out:** No successful connection was established within the timeout period. Filtering, routing problems, or an unavailable destination are possible causes.
- **Connection reset:** An established or attempted connection was terminated unexpectedly.

#### Network Performance Problems

A network may remain operational while providing poor performance.

Common symptoms include:

- High latency.
- Packet loss.
- Low throughput.
- Unstable response times.
- Network congestion.
- Frequent retransmissions.
- MTU and fragmentation-related problems.

Useful diagnostic commands include:

```bash
ping -c 10 8.8.8.8
```

```bash
traceroute 8.8.8.8
```

```bash
ip -s link
```

```bash
ss -s
```

```bash
sar -n DEV 1 5
```

The `sar` command requires the `sysstat` package and appropriate data collection support.

Network performance should be evaluated using multiple measurements rather than relying on a single ping result.

For example, low latency does not necessarily mean that a connection has high bandwidth.

#### MTU and Packet Fragmentation Problems

The Maximum Transmission Unit (MTU) defines the maximum packet size that can be transmitted over a network link without fragmentation at that layer.

Incorrect MTU settings or Path MTU Discovery failures can cause communication problems.

Possible symptoms include:

- Small packets work, but large transfers fail.
- Some websites load while others do not.
- SSH connects but file transfers become unstable.
- Applications experience unexpected timeouts.

Inspect interface MTU:

```bash
ip link show
```

Test IPv4 path MTU behavior with ICMP:

```bash
ping -M do -s 1472 -c 4 8.8.8.8
```

This example assumes a 1500-byte IPv4 path MTU without additional IP options. The payload size must be adjusted for different MTUs and encapsulation overhead.

MTU-related issues can be particularly difficult to identify because basic connectivity tests may still succeed.

#### Intermittent Network Problems

Intermittent problems occur when network communication works temporarily but fails unexpectedly.

Possible causes include:

- Unstable physical connections.
- Wireless interference.
- DHCP lease or address changes.
- Duplicate IP addresses.
- Unstable routing paths.
- Overloaded network devices.
- Intermittent DNS failures.
- Firewall rules that change over time.

Useful commands include:

```bash
ping -D -i 1 192.168.1.1
```

```bash
ip monitor
```

```bash
journalctl -f
```

Continuous monitoring can help identify when a failure occurs and correlate it with interface changes, network events, or service failures.

### Following a Network Troubleshooting Methodology

A systematic troubleshooting methodology prevents random configuration changes and helps identify the actual source of a network problem.

Instead of immediately restarting services or changing firewall rules, administrators should follow a structured investigation.

#### Step 1 — Identify and Define the Problem

Begin by collecting information about the reported issue.

Determine:

- What exactly is failing?
- Which system is affected?
- Which destination or service is unavailable?
- When did the problem begin?
- Is the issue permanent or intermittent?
- Does it affect one user or multiple users?
- Were any network or system changes made recently?

For example:

A user reports that a Linux server cannot access an external website.

Before making changes, determine whether:

- The server has a valid IP address.
- The default gateway is reachable.
- External IP addresses are reachable.
- DNS resolution is working.
- The destination application is available.

A clearly defined problem makes the investigation more focused.

#### Step 2 — Collect Initial Network Information

Inspect the current network configuration.

Display network interfaces:

```bash
ip link show
```

Display assigned IP addresses:

```bash
ip addr show
```

Display routing information:

```bash
ip route show
```

Display neighbor information:

```bash
ip neigh show
```

Inspect DNS resolver configuration:

```bash
cat /etc/resolv.conf
```

Inspect listening sockets:

```bash
ss -tuln
```

These commands provide an initial overview of the system's network configuration.

Do not change any settings until you understand the current configuration.

#### Step 3 — Check Physical and Link Connectivity

Verify that the network interface is operational.

```bash
ip -br link
```

Inspect interface statistics:

```bash
ip -s link
```

For Ethernet interfaces, inspect link information:

```bash
sudo ethtool eth0
```

Check for:

- Administratively disabled interfaces.
- Missing carrier signals.
- Increasing error counters.
- Unexpected packet drops.
- Incorrect speed or duplex negotiation.

For wireless connections, also inspect the wireless interface and access point connection status.

If the physical or link layer is unavailable, investigate it before continuing with higher network layers.

#### Step 4 — Verify IP Address Configuration

Check whether the interface has a valid address.

```bash
ip -br addr
```

Verify:

- The assigned IP address.
- The subnet prefix.
- The interface state.
- Whether the address belongs to the expected network.
- Whether the configuration matches the network design.

If DHCP is used, inspect the connection profile and DHCP lease information through the relevant network management service.

For NetworkManager:

```bash
nmcli device status
```

```bash
nmcli device show
```

Do not assume that an address beginning with `169.254` indicates normal DHCP operation. An IPv4 link-local address may indicate that automatic private addressing was used when ordinary DHCP configuration was unavailable.

#### Step 5 — Test Local Network Connectivity

Test communication with the local loopback address:

```bash
ping -c 4 127.0.0.1
```

Test the system's own IP address:

```bash
ping -c 4 192.168.1.10
```

Test the default gateway:

```bash
ping -c 4 192.168.1.1
```

Replace the example addresses with the actual addresses in your environment.

These tests help distinguish local networking problems from problems involving remote networks.

Remember that some systems and firewalls block ICMP. A failed ping does not always mean that the destination is unavailable.

#### Step 6 — Verify Routing

Inspect the routing table:

```bash
ip route
```

Check which route would be selected for an external destination:

```bash
ip route get 8.8.8.8
```

Verify:

- The expected default route exists.
- The gateway is correct.
- The selected interface is correct.
- More specific routes do not override the expected route.
- Routing rules do not redirect traffic unexpectedly.

Test the gateway separately when possible.

If the gateway is unreachable, investigate local network configuration, VLANs, neighbor resolution, and the gateway itself.

#### Step 7 — Test External IP Connectivity

Test connectivity to a known external IP address:

```bash
ping -c 4 8.8.8.8
```

If local connectivity and gateway communication work but external connectivity fails, possible causes include:

- Missing or incorrect default routes.
- Upstream router problems.
- Firewall restrictions.
- NAT configuration problems.
- ISP or external network failures.

Do not immediately conclude that the Internet connection is unavailable based on one failed ICMP test. Confirm using other permitted protocols and destinations.

#### Step 8 — Test DNS Resolution

If external IP connectivity works, test DNS resolution.

```bash
getent hosts example.com
```

```bash
dig example.com
```

Compare the results with a direct query to a known DNS server:

```bash
dig @8.8.8.8 example.com
```

If direct queries work but normal hostname resolution fails, inspect:

- `/etc/resolv.conf`.
- `/etc/nsswitch.conf`.
- systemd-resolved.
- NetworkManager DNS configuration.
- Local DNS and hosts entries.

This helps determine whether the problem involves the configured resolver, DNS server, or local name-service configuration.

#### Step 9 — Inspect Network Services and Ports

If the destination IP is reachable but a specific service cannot be accessed, investigate the transport and application layers.

On the destination system:

```bash
sudo ss -tulnp
```

Check whether the expected service is listening on the correct address and port.

For example, test SSH connectivity:

```bash
nc -vz 192.168.1.10 22
```

If the connection fails, investigate:

- Whether the service is running.
- Whether the service listens on the expected interface.
- Whether the destination port is correct.
- Whether firewall rules permit the connection.
- Whether the application logs contain errors.

A service listening only on `127.0.0.1` cannot normally accept connections through the machine's external network interface.

#### Step 10 — Inspect Firewall Rules

Review firewall configuration on both the source and destination systems where permitted.

For UFW:

```bash
sudo ufw status verbose
```

For firewalld:

```bash
sudo firewall-cmd --list-all
```

For nftables:

```bash
sudo nft list ruleset
```

For iptables:

```bash
sudo iptables -L -n -v
```

Check whether the required traffic is allowed through the appropriate chains, zones, interfaces, and address ranges.

Remember that both IPv4 and IPv6 traffic may require separate investigation depending on the firewall implementation.

Do not disable the firewall as a first troubleshooting step. Identify the relevant rule and make only necessary changes.

#### Step 11 — Trace the Network Path

If the destination remains unreachable or performance is inconsistent, inspect the route between the source and destination.

Use:

```bash
traceroute 8.8.8.8
```

Or:

```bash
tracepath 8.8.8.8
```

Use MTR for repeated path measurements:

```bash
mtr -rw -c 10 8.8.8.8
```

Analyze:

- The number of intermediate hops.
- Unexpected route changes.
- Response times.
- Packet loss.
- Where responses stop.

Some routers do not respond to traceroute probes. Missing responses do not automatically indicate that traffic cannot pass through those routers.

#### Step 12 — Capture and Analyze Network Traffic

If configuration and basic connectivity checks do not reveal the problem, capture network traffic.

Example:

```bash
sudo tcpdump -i eth0 -nn
```

Capture traffic involving a specific host:

```bash
sudo tcpdump -i eth0 -nn host 192.168.1.10
```

Capture traffic involving a specific port:

```bash
sudo tcpdump -i eth0 -nn port 22
```

Save captured packets:

```bash
sudo tcpdump -i eth0 -nn -w network-debug.pcap
```

Inspect a saved capture:

```bash
tcpdump -nn -r network-debug.pcap
```

Packet analysis can help identify:

- Missing responses.
- Repeated TCP retransmissions.
- Failed connection attempts.
- DNS query failures.
- Unexpected resets.
- Incorrect packet destinations.

Packet captures may contain sensitive information. Only capture traffic on networks and systems you are authorized to inspect.

#### Step 13 — Apply the Corrective Action

After identifying the likely root cause, apply the smallest appropriate correction.

Examples include:

- Enabling a disabled network interface.
- Correcting an IP address or subnet prefix.
- Restoring a missing route.
- Correcting DNS server configuration.
- Allowing a required service port through the firewall.
- Restarting an affected service when necessary.
- Correcting an MTU mismatch.

Before making changes:

- Record the original configuration.
- Understand the possible impact.
- Ensure recovery access is available.
- Avoid changing unrelated network settings.
- Prefer temporary changes when testing a proposed solution.

Changes to network interfaces, routes, and firewall rules can interrupt remote administration sessions.

#### Step 14 — Verify the Resolution

After applying a correction, repeat the relevant diagnostic tests.

For example:

```bash
ip addr show
```

```bash
ip route
```

```bash
ping -c 4 192.168.1.1
```

```bash
getent hosts example.com
```

```bash
nc -vz 192.168.1.10 22
```

Verify that:

- The original problem no longer occurs.
- The affected service is accessible.
- Network performance is acceptable.
- No new connectivity problems have appeared.
- The configuration behaves as expected after the relevant service or system restart, if persistence was part of the correction.

A successful command alone is not sufficient. Confirm that the original application or user-facing operation works correctly.

#### Step 15 — Document the Findings

Record the troubleshooting process for future reference.

A useful troubleshooting report should include:

- Problem description.
- Affected systems and services.
- Date and time of the incident.
- Observed symptoms.
- Diagnostic commands used.
- Important command outputs.
- Identified root cause.
- Corrective actions.
- Verification results.
- Recommendations to prevent recurrence.

Documentation helps other administrators understand what happened and reduces the time required to investigate similar incidents.

#### Practical Troubleshooting Example

Consider a Linux server that cannot access websites using domain names.

The server has an IP address and can reach an external IP address, but hostname resolution fails.

**Step 1: Inspect IP configuration**

```bash
ip addr show
```

**Step 2: Inspect routing**

```bash
ip route
```

**Step 3: Test external connectivity**

```bash
ping -c 4 8.8.8.8
```

**Step 4: Test hostname resolution**

```bash
getent hosts example.com
```

**Step 5: Query DNS directly**

```bash
dig example.com
```

**Step 6: Inspect resolver configuration**

```bash
cat /etc/resolv.conf
```

**Step 7: Inspect systemd-resolved if available**

```bash
resolvectl status
```

**Step 8: Review relevant logs**

```bash
journalctl -u systemd-resolved --since "30 minutes ago"
```

The investigation should determine whether the issue involves the configured DNS server, local resolver, name-service configuration, or another component.

This example demonstrates why troubleshooting should proceed from basic connectivity toward more specific services instead of immediately changing DNS settings.

#### Network Troubleshooting Best Practices

Follow these practices when investigating Linux network problems:

1. Understand the reported symptoms before changing anything.
2. Start with simple diagnostic commands.
3. Follow a structured troubleshooting methodology.
4. Inspect network interfaces and IP configuration first.
5. Verify local connectivity before testing remote destinations.
6. Check routing before assuming DNS is responsible.
7. Distinguish network reachability from service availability.
8. Use multiple diagnostic tools to confirm findings.
9. Collect evidence before applying configuration changes.
10. Avoid restarting network services unnecessarily.
11. Be careful when modifying remote network interfaces and firewall rules.
12. Protect sensitive information during packet captures.
13. Verify that the original problem has been resolved.
14. Document important findings and corrective actions.
15. Use controlled test environments when investigating potentially disruptive changes.

---


## ICMP and Network Diagnostics

The Internet Control Message Protocol (ICMP) is an important network-layer protocol used by devices to exchange diagnostic information and report errors related to IP communication.

ICMP helps network devices identify communication problems, report unreachable destinations, indicate routing issues, and provide information about network conditions.

Unlike TCP and UDP, ICMP does not provide application-to-application communication through port numbers. Instead, it operates alongside IP to support network diagnostics and error reporting.

Linux networking tools such as `ping`, `traceroute`, and `tracepath` rely on ICMP messages or interact with ICMP behavior to investigate network connectivity and routing problems.

This section explains how ICMP works, its message types, and how it can be used to diagnose common network problems in Linux environments.

### Understanding ICMP

ICMP is a network-layer protocol that provides feedback about IP packet delivery and network communication conditions.

It is defined for IPv4 in RFC 792 and is an integral part of IPv6 through ICMPv6, specified in RFC 4443.

ICMP messages are carried inside IP packets:

- ICMPv4 is encapsulated directly inside IPv4 packets.
- ICMPv6 is encapsulated directly inside IPv6 packets.

ICMP does not use TCP or UDP ports. Its messages are identified by fields such as message type and code.

#### Why ICMP Is Important

IP is responsible for delivering packets between network devices, but it does not independently provide all the diagnostic information needed to explain why packet delivery fails.

ICMP provides a mechanism for reporting certain network errors and operational conditions.

Its main purposes include:

- Reporting unreachable network destinations.
- Reporting unreachable hosts.
- Reporting unreachable transport ports.
- Indicating that packet fragmentation is required.
- Reporting time exceeded conditions.
- Supporting network connectivity testing.
- Helping identify routing problems.
- Supporting Path MTU Discovery.
- Providing diagnostic information to network administrators.

For example, when a router cannot forward an IPv4 packet because its Time To Live (TTL) reaches zero, it can send an ICMP Time Exceeded message back to the original sender.

This message helps the sender understand why the packet did not reach its destination.

#### ICMP and the IP Protocol

ICMP operates alongside IP rather than replacing it.

When an ICMP message is generated, it is encapsulated inside an IP packet and transmitted through the network.

The general structure is:

```text
+--------------------------------------+
|              IP Header               |
+--------------------------------------+
|             ICMP Header              |
+--------------------------------------+
|             ICMP Data                |
+--------------------------------------+
```

For IPv4, the IP protocol field identifies ICMP using protocol number `1`.

For IPv6, the Next Header field identifies ICMPv6 using protocol number `58`.

ICMP messages are not identified by TCP or UDP port numbers because they are not transported through those protocols.

#### ICMPv4 and ICMPv6

There are two important versions of ICMP:

**ICMPv4**

ICMPv4 is used with IPv4 networks.

It provides:

- Echo Request and Echo Reply messages.
- Destination Unreachable messages.
- Time Exceeded messages.
- Redirect messages.
- Parameter Problem messages.

**ICMPv6**

ICMPv6 is used with IPv6 networks and provides both diagnostic and essential network-control functionality.

Its responsibilities include:

- Echo Request and Echo Reply.
- Destination Unreachable messages.
- Packet Too Big messages.
- Time Exceeded messages.
- Parameter Problem messages.
- Neighbor Discovery Protocol (NDP).
- Router Discovery.
- Neighbor Address Resolution.

ICMPv6 is particularly important because several functions traditionally associated with other IPv4 mechanisms are integrated into IPv6 through ICMPv6.

For example, IPv6 uses Neighbor Discovery instead of ARP.

Blocking all ICMPv6 traffic can therefore break essential IPv6 functionality, including address resolution and router discovery.

#### ICMP Packet Structure

ICMP messages contain a header followed by optional or message-specific data.

A simplified ICMPv4 header contains:

| Field | Description |
|---|---|
| Type | Identifies the ICMP message type. |
| Code | Provides additional information about the message. |
| Checksum | Detects errors in the ICMP message. |
| Rest of Header | Contains information specific to the message type. |
| Data | Contains additional diagnostic information or the original packet data. |

The exact structure of the remaining header fields depends on the ICMP message type.

For example, Echo Request and Echo Reply messages include an identifier and sequence number that help match requests with their corresponding replies.

#### ICMP and Network Communication

ICMP messages can be generated by different network devices.

Examples include:

- A destination host reporting that a requested port is unavailable.
- A router reporting that a network cannot be reached.
- A router reporting that a packet's TTL has expired.
- A destination reporting that an IPv4 packet requires fragmentation.
- An IPv6 router reporting that a packet exceeds the supported path MTU.

ICMP messages are useful diagnostic signals, but they do not guarantee that every network problem will generate a corresponding response.

Network devices and firewalls may filter, rate-limit, or suppress certain ICMP messages.

Therefore, the absence of an ICMP response does not necessarily mean that the destination is unavailable.

#### ICMP Does Not Guarantee Delivery

ICMP is not a reliable transport protocol.

It does not provide:

- Guaranteed message delivery.
- Connection establishment.
- Data retransmission.
- Flow control.
- Application-level communication.

ICMP messages themselves may be lost, filtered, or rate-limited.

For this reason, ICMP should be treated as a diagnostic mechanism rather than a complete measurement of application availability or network performance.

#### Inspecting ICMP Traffic in Linux

Linux provides several tools for inspecting ICMP traffic.

Display ICMP-related packet statistics:

```bash
cat /proc/net/snmp
```

Filter ICMP traffic with tcpdump:

```bash
sudo tcpdump -i any icmp
```

Capture ICMPv6 traffic:

```bash
sudo tcpdump -i any icmp6
```

Display more detailed packet information:

```bash
sudo tcpdump -nn -vv -i any icmp
```

The `-nn` option prevents hostname and service-name resolution, while `-vv` displays more detailed packet information.

### Understanding ICMP Message Types

ICMP messages are classified using a Type field and, where applicable, a Code field.

The Type identifies the general message category, while the Code provides more specific information about the reported condition.

Different message types are used for connectivity testing, error reporting, routing diagnostics, and network configuration.

#### Echo Request and Echo Reply

Echo Request and Echo Reply are commonly used to test whether a destination responds to ICMP connectivity probes.

**Echo Request**

An Echo Request is sent by a source system to request a response from a destination.

For ICMPv4:

- Type: `8`
- Code: `0`

**Echo Reply**

An Echo Reply is returned by the destination in response to an Echo Request.

For ICMPv4:

- Type: `0`
- Code: `0`

The request and response contain an identifier, sequence number, and optional data.

These fields help the sender match each response to its original request.

The `ping` utility uses Echo Request and Echo Reply messages to test connectivity.

Example:

```bash
ping -c 4 8.8.8.8
```

The command sends four Echo Requests and waits for responses.

ICMPv6 uses different message type numbers:

| Message | ICMPv6 Type |
|---|---:|
| Echo Request | 128 |
| Echo Reply | 129 |

#### Destination Unreachable

Destination Unreachable messages indicate that a packet could not be delivered to its intended destination.

For ICMPv4:

- Type: `3`

Possible reasons include:

- Network unreachable.
- Host unreachable.
- Protocol unreachable.
- Port unreachable.
- Fragmentation required.
- Communication administratively prohibited.

Common ICMPv4 codes include:

| Code | Meaning |
|---|---|
| 0 | Network unreachable |
| 1 | Host unreachable |
| 2 | Protocol unreachable |
| 3 | Port unreachable |
| 4 | Fragmentation required but the Don't Fragment flag is set |
| 9 | Network administratively prohibited |
| 10 | Host administratively prohibited |
| 13 | Communication administratively prohibited |

For example, a UDP packet sent to a closed destination port may cause the destination host to return an ICMP Port Unreachable message.

In IPv6, Destination Unreachable uses Type `1`, with codes describing conditions such as no route, administratively prohibited traffic, or an unreachable destination.

#### Time Exceeded

Time Exceeded messages indicate that a packet could not continue forwarding because its lifetime limit expired.

For ICMPv4:

- Type: `11`

Two important conditions include:

- Code `0`: TTL exceeded in transit.
- Code `1`: Fragment reassembly time exceeded.

For IPv6:

- Type: `3`

The corresponding messages report Hop Limit expiration or fragment reassembly timeout.

Time Exceeded messages are essential to understanding how traceroute works.

Each IP packet contains a lifetime-related field:

- IPv4 uses Time To Live (TTL).
- IPv6 uses Hop Limit.

Routers decrease this value while forwarding packets.

When the value reaches zero, the router discards the packet and normally sends an appropriate ICMP Time Exceeded message to the source.

#### Redirect

ICMP Redirect messages inform a host that a more appropriate next-hop router may exist for a particular destination.

For ICMPv4:

- Type: `5`

Redirect messages can indicate:

- Redirect for a network.
- Redirect for a host.
- Redirect for a specific type of service and network or host in legacy implementations.

For IPv6, a related function is provided by ICMPv6 Redirect messages with Type `137`.

Redirect messages are used to communicate routing information, but they must be handled carefully because accepting incorrect redirects can expose systems to traffic redirection attacks.

Modern network configurations generally rely on properly configured routing and router advertisements rather than depending on redirects for normal operation.

#### Parameter Problem

Parameter Problem messages indicate that a router or destination host encountered an issue while processing an IP packet header.

For ICMPv4:

- Type: `12`

Examples include:

- An invalid IP header field.
- An incorrect header length.
- An unexpected or invalid IP option.

For ICMPv6:

- Type: `4`

These messages help identify malformed or incorrectly constructed IPv6 packets.

#### Fragmentation Needed and Packet Too Big

These messages are important for Path MTU Discovery.

**IPv4 Fragmentation Needed**

An IPv4 router may need to fragment a packet when it exceeds the outgoing interface MTU.

If the packet has the Don't Fragment (DF) flag set, the router cannot fragment it.

In this situation, the router can discard the packet and return:

- ICMPv4 Type: `3`
- ICMPv4 Code: `4`

The message can include the next-hop MTU to help the sender adjust its packet size.

**IPv6 Packet Too Big**

IPv6 routers do not fragment forwarded packets.

If a packet is too large for the outgoing link, the router discards it and sends an ICMPv6 Packet Too Big message:

- Type: `2`
- Code: `0`

The source system can then reduce the packet size and retry transmission.

This behavior is an important part of IPv6 Path MTU Discovery.

#### Important ICMPv4 Message Types

The following table summarizes several important ICMPv4 messages:

| Type | Message | Purpose |
|---:|---|---|
| 0 | Echo Reply | Responds to an Echo Request. |
| 3 | Destination Unreachable | Reports packet delivery failure. |
| 4 | Source Quench | Historical congestion notification; obsolete. |
| 5 | Redirect | Indicates a potentially better gateway. |
| 8 | Echo Request | Requests a diagnostic response. |
| 9 | Router Advertisement | Advertises router information. |
| 10 | Router Solicitation | Requests router advertisements. |
| 11 | Time Exceeded | Reports TTL expiration or reassembly timeout. |
| 12 | Parameter Problem | Reports an invalid IP header condition. |

Source Quench is obsolete and must not be used for modern congestion control.

Router Advertisement and Router Solicitation are historical IPv4 ICMP messages. IPv6 uses ICMPv6 Neighbor Discovery messages for router discovery.

#### Important ICMPv6 Message Types

ICMPv6 provides diagnostic messages and several essential IPv6 network-control functions.

| Type | Message | Purpose |
|---:|---|---|
| 1 | Destination Unreachable | Reports delivery failure. |
| 2 | Packet Too Big | Reports that a packet exceeds the path MTU. |
| 3 | Time Exceeded | Reports Hop Limit expiration or reassembly timeout. |
| 4 | Parameter Problem | Reports an IPv6 packet processing problem. |
| 128 | Echo Request | Requests an ICMPv6 response. |
| 129 | Echo Reply | Responds to an Echo Request. |
| 133 | Router Solicitation | Requests router advertisements. |
| 134 | Router Advertisement | Advertises router and network information. |
| 135 | Neighbor Solicitation | Supports neighbor discovery and address resolution. |
| 136 | Neighbor Advertisement | Provides neighbor discovery responses. |
| 137 | Redirect | Indicates a better next hop. |

ICMPv6 Neighbor Discovery messages are particularly important for IPv6 communication.

They support functions that include:

- Discovering routers.
- Discovering neighboring devices.
- Resolving IPv6 addresses to link-layer addresses.
- Detecting duplicate IPv6 addresses.
- Learning network prefixes.
- Learning certain configuration parameters.

These functions are essential to normal IPv6 operation.

#### ICMP Error Message Behavior

ICMP error messages are not generated for every packet that cannot be delivered.

Several rules limit when error messages should be generated.

For example, ICMP errors are generally not sent in response to:

- Another ICMP error message.
- Packets sent to certain broadcast or multicast destinations.
- Non-initial fragments of fragmented IPv4 packets.
- Packets that cannot be safely associated with an appropriate unicast source.

These restrictions help prevent unnecessary traffic and avoid error-message loops.

ICMP error messages usually include part of the original packet so the source system can identify which communication caused the problem.

#### Inspecting ICMP Message Types

Use tcpdump to capture ICMP traffic:

```bash
sudo tcpdump -nn -i any icmp
```

Capture only Echo Requests:

```bash
sudo tcpdump -nn -i any 'icmp[0] = 8'
```

Capture only Echo Replies:

```bash
sudo tcpdump -nn -i any 'icmp[0] = 0'
```

Capture Destination Unreachable messages:

```bash
sudo tcpdump -nn -i any 'icmp[0] = 3'
```

Capture Time Exceeded messages:

```bash
sudo tcpdump -nn -i any 'icmp[0] = 11'
```

Capture ICMPv6 traffic:

```bash
sudo tcpdump -nn -i any icmp6
```

These IPv4 packet filters use the ICMP Type field at the beginning of the ICMP header.

### Using ICMP for Network Troubleshooting

ICMP provides useful diagnostic information that helps administrators test network reachability, investigate packet delivery failures, and understand routing behavior.

Linux includes several tools that use ICMP directly or interact with ICMP responses.

The most common example is `ping`, which uses Echo Request and Echo Reply messages to test connectivity.

Other tools, such as `traceroute` and `tracepath`, can use ICMP messages to discover network paths and investigate packet forwarding behavior.

#### Testing Connectivity with ICMP

The `ping` command is one of the simplest ways to test whether a remote system responds to network probes.

Basic syntax:

```bash
ping [options] destination
```

Example:

```bash
ping 8.8.8.8
```

By default, Linux `ping` generally continues sending requests until it is interrupted.

Press `Ctrl+C` to stop the command and display its statistics.

Send a specific number of requests:

```bash
ping -c 5 8.8.8.8
```

Set the interval between requests:

```bash
ping -i 2 -c 5 8.8.8.8
```

Specify the packet size:

```bash
ping -s 1000 -c 4 8.8.8.8
```

Set the IPv4 TTL:

```bash
ping -t 5 -c 4 8.8.8.8
```

Use IPv6:

```bash
ping -6 -c 4 2001:4860:4860::8888
```

The exact options available may vary between implementations. In particular, IPv6 Hop Limit options are not identical across all `ping` implementations.

#### Understanding Ping Output

Example output:

```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=11.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=117 time=12.1 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=117 time=12.3 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 11.900/12.175/12.400/0.184 ms
```

Important fields include:

| Field | Description |
|---|---|
| `icmp_seq` | Sequence number of the Echo Request. |
| `ttl` | Remaining IPv4 Time To Live in the received response. |
| `time` | Measured round-trip time. |
| `packets transmitted` | Number of Echo Requests sent. |
| `packets received` | Number of responses received. |
| `packet loss` | Percentage of requests without matching replies. |
| `min` | Minimum measured round-trip time. |
| `avg` | Average measured round-trip time. |
| `max` | Maximum measured round-trip time. |
| `mdev` | Mean deviation of round-trip time measurements. |

A successful response indicates that an ICMP request and its corresponding reply were exchanged.

It does not prove that every application service on the destination is available.

#### Understanding Packet Loss

Packet loss occurs when transmitted packets do not reach their intended destination or their responses do not return successfully.

Common causes include:

- Network congestion.
- Unstable physical connections.
- Faulty network equipment.
- Wireless interference.
- Overloaded routers.
- Firewall filtering.
- Routing problems.
- Network interface errors.

Example:

```text
5 packets transmitted, 3 received, 40% packet loss
```

This indicates that only three of the five requests received matching responses.

Packet loss can affect network performance, especially for TCP applications that rely on retransmissions.

However, ICMP traffic may be rate-limited or deprioritized by network devices. Therefore, packet loss in ping results does not always indicate equivalent packet loss for application traffic.

To investigate further, compare results from multiple destinations and inspect interface statistics and packet captures.

#### Understanding Latency

Latency is the time required for network communication to travel between endpoints.

Ping reports round-trip time (RTT), which measures the time between sending an Echo Request and receiving its corresponding Echo Reply.

Latency is usually measured in milliseconds (ms).

Common factors affecting latency include:

- Physical distance.
- Network routing paths.
- Network congestion.
- Router processing delays.
- Wireless communication conditions.
- Queueing delays.
- Network equipment performance.

Example:

```bash
ping -c 10 8.8.8.8
```

The resulting statistics provide minimum, average, and maximum round-trip times.

High latency can cause:

- Slow interactive SSH sessions.
- Delayed application responses.
- Poor real-time communication.
- Slower request-response operations.

A high ping latency does not automatically mean that bandwidth is low. Latency and bandwidth are different network performance measurements.

#### Understanding TTL and Hop Limit

TTL is an IPv4 header field that limits how long a packet can remain in a network.

Each router that forwards an IPv4 packet decreases its TTL value by at least one.

When the TTL reaches zero, the router discards the packet and normally sends an ICMP Time Exceeded message.

IPv6 uses a similar field called Hop Limit.

These fields prevent packets from circulating indefinitely because of routing loops.

They are also used by traceroute to discover intermediate network devices.

Inspect the TTL value returned by ping:

```bash
ping -c 4 8.8.8.8
```

The displayed TTL belongs to the received response. It is not necessarily the original TTL configured by the remote system because it may have been reduced by routers along the return path.

#### Using ICMP to Diagnose Routing Problems

ICMP can help identify where network communication stops.

For example, send a request to a remote host:

```bash
ping -c 4 192.168.1.100
```

Possible results include:

**Destination Host Unreachable**

This indicates that a system or router reported that the destination host could not be reached.

Possible causes include:

- Missing routes.
- Neighbor resolution failures.
- An unavailable destination.
- Local network configuration problems.

**Destination Network Unreachable**

This indicates that a network route to the destination is unavailable.

Possible causes include:

- Missing routing entries.
- Incorrect gateway configuration.
- Upstream routing problems.

**Request Timeout**

A timeout indicates that no matching response was received before the waiting period expired.

Possible causes include:

- Packet filtering.
- Packet loss.
- An unavailable destination.
- Routing failures.
- ICMP rate limiting.

A timeout does not identify the exact cause by itself.

#### Using ICMP with Traceroute

Traceroute discovers intermediate network hops by sending packets with gradually increasing TTL values.

A common Linux implementation sends UDP probes by default.

When a probe reaches a router with a TTL that has expired, the router can return an ICMP Time Exceeded message.

The source uses this response to identify the router at that hop.

Example:

```bash
traceroute 8.8.8.8
```

Use ICMP Echo Request probes with implementations that support this option:

```bash
traceroute -I 8.8.8.8
```

The `-I` option selects ICMP Echo probes in common Linux traceroute implementations.

Use TCP-based probes when needed:

```bash
traceroute -T -p 443 8.8.8.8
```

These different probe methods can help investigate environments where certain traffic types are filtered.

The exact behavior depends on the traceroute implementation and network configuration.

#### Using ICMP for Path MTU Discovery

Path MTU Discovery determines the largest packet size that can travel along a network path without requiring fragmentation.

For IPv4, routers may return ICMP Destination Unreachable messages with Code 4 when fragmentation is required but the Don't Fragment flag is set.

For IPv6, routers return ICMPv6 Packet Too Big messages.

These messages allow the sending system to adjust packet sizes.

Example IPv4 test:

```bash
ping -M do -s 1472 -c 4 8.8.8.8
```

The `-M do` option requests that the IPv4 packet not be fragmented.

For a typical 1500-byte IPv4 MTU:

- 1472 bytes of ICMP data.
- 8 bytes of ICMP header.
- 20 bytes of IPv4 header.

Total:

```text
1472 + 8 + 20 = 1500 bytes
```

This example assumes no additional IP options or encapsulation overhead.

If the packet is too large for the path, an appropriate ICMP response may indicate that the size must be reduced.

#### Using ICMP with Firewall Diagnostics

Firewall rules may block or restrict ICMP messages.

This can affect:

- Ping connectivity tests.
- Traceroute results.
- Path MTU Discovery.
- IPv6 Neighbor Discovery.
- Router Discovery.
- Other network diagnostic operations.

Inspect firewall rules before concluding that a destination is unreachable.

For nftables:

```bash
sudo nft list ruleset
```

For iptables:

```bash
sudo iptables -L -n -v
```

For UFW:

```bash
sudo ufw status verbose
```

For firewalld:

```bash
sudo firewall-cmd --list-all
```

ICMP should not be blocked indiscriminately.

In particular, essential ICMPv6 messages must be permitted for normal IPv6 operation.

#### Understanding ICMP Security Considerations

Although ICMP is useful for diagnostics, it can also be abused.

Potential security concerns include:

- ICMP flooding.
- Denial-of-Service attacks.
- Network reconnaissance.
- Malformed ICMP packets.
- Redirect-based traffic manipulation.
- Misconfigured firewall rules.
- ICMP-based tunneling.

Security practices include:

- Apply appropriate firewall policies.
- Use rate limiting where appropriate.
- Monitor unusual ICMP traffic.
- Keep network software updated.
- Avoid accepting untrusted redirects.
- Preserve essential ICMPv6 functionality.
- Monitor unexpected traffic patterns.

Disabling all ICMP traffic is not a recommended general security solution because it can interfere with network diagnostics and important network functions.

#### Practical ICMP Diagnostic Workflow

A basic ICMP-based troubleshooting process can follow these steps:

**1. Test the local network stack**

```bash
ping -c 4 127.0.0.1
```

**2. Test the local gateway**

```bash
ping -c 4 192.168.1.1
```

**3. Test an external IP address**

```bash
ping -c 4 8.8.8.8
```

**4. Test hostname resolution**

```bash
ping -c 4 example.com
```

**5. Inspect the route to the destination**

```bash
ip route get 8.8.8.8
```

**6. Trace the network path**

```bash
traceroute 8.8.8.8
```

**7. Capture ICMP traffic**

```bash
sudo tcpdump -nn -i any icmp
```

**8. Inspect relevant firewall rules**

```bash
sudo nft list ruleset
```

These steps help narrow down the problem, but their results should be interpreted together.

A failed ping alone does not prove that a network or destination is unavailable.

#### ICMP Best Practices

Follow these practices when using ICMP for network diagnostics:

1. Understand the difference between ICMPv4 and ICMPv6.
2. Use ping to test basic IP connectivity.
3. Analyze packet loss and round-trip time together.
4. Understand TTL and Hop Limit behavior.
5. Use traceroute to investigate intermediate network hops.
6. Investigate Destination Unreachable messages carefully.
7. Understand how ICMP supports Path MTU Discovery.
8. Remember that firewalls may filter or rate-limit ICMP.
9. Do not assume that successful ping guarantees service availability.
10. Avoid blocking essential ICMPv6 traffic.
11. Use packet captures when command output is insufficient.
12. Treat ICMP results as diagnostic evidence rather than absolute proof.

---


## Testing Network Connectivity

Network connectivity testing is an essential part of Linux network troubleshooting. It helps administrators determine whether a system can communicate with other devices, identify communication failures, measure response times, and investigate network performance problems.

Linux provides several tools for testing network connectivity. One of the most widely used tools is `ping`, which sends ICMP Echo Request messages and waits for ICMP Echo Reply messages.

Connectivity testing involves more than checking whether a destination responds. Administrators must also understand packet loss, latency, routing behavior, network reachability, and the difference between IP connectivity and application availability.

This section explains how to use `ping`, interpret its results, measure network performance, and investigate connectivity problems in Linux environments.

### Working with ping

`ping` is a command-line utility used to test network connectivity between a local system and a remote destination.

It works by sending ICMP Echo Request messages to a destination and waiting for corresponding ICMP Echo Reply messages.

When a response is received, `ping` calculates the round-trip time (RTT), which represents the time required for a request to reach the destination and its response to return.

The `ping` utility is commonly used to:

- Test whether a destination responds to ICMP requests.
- Verify basic IP connectivity.
- Measure round-trip time.
- Identify packet loss.
- Observe changes in network response times.
- Investigate intermittent connectivity.
- Test IPv4 and IPv6 communication.
- Help identify routing and firewall problems.

#### Understanding How ping Works

The basic operation of `ping` follows these steps:

1. The source system creates an ICMP Echo Request.
2. The request is encapsulated inside an IP packet.
3. The packet is transmitted toward the destination.
4. Routers forward the packet toward the destination.
5. The destination receives the request.
6. If permitted and supported, the destination generates an ICMP Echo Reply.
7. The reply travels back to the source.
8. The source calculates the round-trip time and updates its statistics.

The general communication process is:

```text
+------------------+                    +------------------+
|   Source System  |                    | Destination Host |
|                  |                    |                  |
|                  | ---- Echo Request ->|                  |
|                  |                    |                  |
|                  | <- Echo Reply -----|                  |
|                  |                    |                  |
+------------------+                    +------------------+
```

If no matching response is received within the waiting period, `ping` reports a timeout.

A timeout does not necessarily mean that the destination is offline. ICMP traffic may be filtered, rate-limited, or deprioritized by a firewall or network device.

#### Basic ping Syntax

The general syntax is:

```bash
ping [options] destination
```

The destination can be:

- An IPv4 address.
- An IPv6 address.
- A hostname.
- A domain name.

Example using an IPv4 address:

```bash
ping 8.8.8.8
```

Example using a hostname:

```bash
ping example.com
```

By default, the Linux `ping` utility usually continues sending requests until the user interrupts it.

Press `Ctrl+C` to stop the command and display the final statistics.

#### Sending a Specific Number of Packets

Use the `-c` option to specify the number of Echo Requests.

```bash
ping -c 4 8.8.8.8
```

This command sends four requests and exits after the requests have completed or timed out.

This is useful when performing repeatable connectivity tests or using `ping` inside scripts.

#### Setting the Interval Between Packets

The `-i` option controls the interval between transmitted requests.

```bash
ping -i 2 -c 5 8.8.8.8
```

This command sends five requests with approximately two seconds between transmissions.

A shorter interval can provide more frequent measurements, but it should be used responsibly.

On Linux, very short intervals may require elevated privileges depending on the requested interval and system configuration.

#### Setting the Packet Size

The `-s` option specifies the number of data bytes carried in the ICMP Echo Request payload.

```bash
ping -s 1000 -c 4 8.8.8.8
```

This sends four Echo Requests containing 1000 bytes of ICMP data each.

The total IP packet size is larger because it also includes the IP and ICMP headers.

Changing packet size can help investigate MTU-related problems and determine whether larger packets experience different behavior.

#### Setting the Time to Live

For IPv4, the `-t` option specifies the initial TTL value.

```bash
ping -t 5 -c 4 8.8.8.8
```

A packet with a TTL of five can pass through only a limited number of routers before its TTL expires.

If a router discards the packet because its TTL reaches zero, it may return an ICMP Time Exceeded message.

This behavior is also used by traceroute.

For IPv6, the equivalent field is called Hop Limit. The options used to configure it depend on the `ping` implementation.

#### Using IPv4 and IPv6

Linux supports connectivity testing with both IPv4 and IPv6.

Force IPv4:

```bash
ping -4 -c 4 example.com
```

Force IPv6:

```bash
ping -6 -c 4 example.com
```

Test an IPv6 address directly:

```bash
ping -6 -c 4 2001:4860:4860::8888
```

These commands are useful when investigating situations where a destination behaves differently over IPv4 and IPv6.

For example, a system may successfully connect through IPv4 while experiencing routing or firewall problems over IPv6.

#### Specifying the Source Interface or Address

The `-I` option can specify a source interface or source address.

Example using a network interface:

```bash
ping -I eth0 -c 4 8.8.8.8
```

Example using a source IP address:

```bash
ping -I 192.168.1.10 -c 4 8.8.8.8
```

This is particularly useful on systems with multiple network interfaces or multiple IP addresses.

It helps verify whether traffic is leaving through the expected interface.

The specified source address must be assigned and usable on the system.

#### Setting a Timeout

The `-W` option specifies how long `ping` waits for an individual response, in seconds.

```bash
ping -c 4 -W 2 192.168.1.100
```

This command sends four requests and waits up to approximately two seconds for each response.

The `-w` option specifies an overall deadline for the entire ping operation.

```bash
ping -w 10 8.8.8.8
```

This command stops after approximately ten seconds, regardless of how many requests have been sent.

The distinction is important:

| Option | Purpose |
|---|---|
| `-W` | Controls the response timeout for an individual request. |
| `-w` | Controls the overall execution deadline. |

#### Displaying Timestamps

The `-D` option displays a timestamp before each response line.

```bash
ping -D -c 5 8.8.8.8
```

This can help correlate connectivity changes with other system events or log entries.

#### Quiet and Summary Output

The `-q` option suppresses individual response messages and displays only the final statistics.

```bash
ping -q -c 10 8.8.8.8
```

This is useful for scripts and automated monitoring.

The `-O` option reports outstanding unanswered requests before sending subsequent requests.

```bash
ping -O -i 1 -c 10 8.8.8.8
```

This can help observe delayed or missing responses during a connectivity test.

#### Understanding ping Output

Example:

```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=11.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=117 time=12.1 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=117 time=12.3 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 11.900/12.175/12.400/0.184 ms
```

Important fields:

| Field | Description |
|---|---|
| `icmp_seq` | Sequence number of the Echo Request. |
| `ttl` | Remaining TTL value in the received IPv4 response. |
| `time` | Measured round-trip time. |
| `packets transmitted` | Total number of requests sent. |
| `packets received` | Total number of matching responses received. |
| `packet loss` | Percentage of requests without matching responses. |
| `min` | Minimum measured round-trip time. |
| `avg` | Average measured round-trip time. |
| `max` | Maximum measured round-trip time. |
| `mdev` | Mean deviation of the measured round-trip times. |

The `bytes from` value represents the size of the received response, including the relevant IP and ICMP headers as reported by the utility.

#### Understanding ping Exit Status

The `ping` command returns an exit status that can be used in shell scripts.

For the common Linux iputils implementation:

- Exit status `0`: At least one response was received.
- Exit status `1`: No responses were received within the specified limits, or the configured deadline expired before the required responses were received.
- Exit status `2`: Another error occurred.

Check the exit status:

```bash
ping -c 4 8.8.8.8

echo "$?"
```

Use it in a conditional statement:

```bash
if ping -c 4 -W 2 8.8.8.8 > /dev/null 2>&1; then
    echo "Destination responded to ping."
else
    echo "No successful ping response was received."
fi
```

Remember that a successful exit status means at least one response was received, not necessarily that there was no packet loss.

#### Working with ping in Shell Scripts

`ping` can be used to perform simple automated connectivity checks.

Example:

```bash
#!/usr/bin/env bash

destination="8.8.8.8"

if ping -c 3 -W 2 "$destination" > /dev/null 2>&1; then
    printf 'Connectivity test successful: %s\n' "$destination"
else
    printf 'Connectivity test failed: %s\n' "$destination"
fi
```

A more reusable function:

```bash
check_connectivity() {
    local destination="$1"

    if [[ -z "$destination" ]]; then
        printf 'Usage: check_connectivity DESTINATION\n' >&2
        return 2
    fi

    if ping -c 3 -W 2 "$destination" > /dev/null 2>&1; then
        printf '[OK] %s is responding to ping.\n' "$destination"
        return 0
    else
        printf '[WARNING] No successful ping response from %s.\n' "$destination"
        return 1
    fi
}

check_connectivity "8.8.8.8"
check_connectivity "192.168.1.1"
```

This function can be reused in monitoring scripts and troubleshooting utilities.

#### Limitations of ping

Although `ping` is useful, it has several limitations:

- Some systems block ICMP Echo Requests.
- Firewalls may filter Echo Replies.
- Routers may rate-limit ICMP responses.
- ICMP traffic may receive lower priority than application traffic.
- A successful response does not guarantee application availability.
- A failed response does not necessarily mean that a host is offline.
- Ping measures round-trip time, not available bandwidth.
- Ping alone cannot identify the exact location of packet loss.

Use `ping` together with tools such as `traceroute`, `ss`, `nc`, and `tcpdump` when investigating more complex network problems.

### Understanding Packet Loss and Latency

Packet loss and latency are two important measurements used to evaluate network quality.

They provide information about packet delivery reliability and communication delay.

Understanding both measurements helps administrators distinguish between connectivity failures, network congestion, routing problems, and performance degradation.

#### Understanding Packet Loss

Packet loss occurs when transmitted packets do not successfully reach their intended destination or their responses do not return to the sender.

In a ping test, packet loss represents the percentage of transmitted Echo Requests that did not receive matching Echo Replies.

For example:

```text
10 packets transmitted, 8 received, 20% packet loss
```

This means that eight requests received matching responses and two did not.

Packet loss can occur at different points along a network path.

Common causes include:

- Network congestion.
- Overloaded routers and switches.
- Unstable wireless connections.
- Damaged Ethernet cables.
- Network interface errors.
- Incorrect network configuration.
- Faulty network equipment.
- Firewall filtering.
- Routing problems.
- Provider or upstream network failures.

#### Calculating Packet Loss

Packet loss percentage can be calculated using:

\[
\text{Packet Loss (\%)} =
\frac{\text{Packets Sent} - \text{Packets Received}}
{\text{Packets Sent}} \times 100
\]

Example:

- Packets sent: 100
- Packets received: 95
- Packets lost: 5

\[
\frac{100-95}{100}\times100=5\%
\]

A packet loss rate of zero percent means that all tested requests received matching responses during that measurement period.

However, a short test cannot guarantee that the network will remain loss-free.

#### Understanding the Effects of Packet Loss

Packet loss affects different network applications in different ways.

**TCP Applications**

TCP detects missing data and retransmits segments when necessary.

Packet loss can cause:

- Additional retransmissions.
- Reduced throughput.
- Increased response times.
- Congestion-control adjustments.
- Slower file transfers.

**UDP Applications**

UDP does not provide built-in retransmission or delivery guarantees.

Applications using UDP may experience:

- Missing audio or video data.
- Interrupted real-time communication.
- Incomplete application messages.
- Reduced service quality.

The application itself may implement mechanisms to detect or recover from lost packets.

#### Identifying Packet Loss with ping

Perform a longer connectivity test:

```bash
ping -c 20 8.8.8.8
```

A longer test provides more observations than a test containing only a few packets.

Monitor a local gateway:

```bash
ping -i 1 -c 60 192.168.1.1
```

This sends approximately one request per second for one minute.

If packet loss occurs when testing the local gateway, investigate:

- Local network connectivity.
- Wireless signal quality.
- Ethernet interfaces.
- Local switches.
- Gateway availability.

If the local gateway responds reliably but an external destination shows packet loss, investigate the upstream network path.

This comparison helps narrow down where the problem may exist.

#### Understanding Latency

Latency represents the time required for data to travel between two endpoints.

In ping results, latency is measured as round-trip time (RTT).

RTT includes:

- Time required for the request to reach the destination.
- Processing time at the destination.
- Time required for the response to return.

Latency is usually measured in milliseconds.

Common factors affecting latency include:

- Physical distance.
- Number of network hops.
- Routing path.
- Network congestion.
- Router processing time.
- Queueing delays.
- Wireless communication conditions.
- Network equipment performance.

A longer network path generally introduces additional delay, although routing efficiency and network conditions also influence the result.

#### Understanding Round-Trip Time Measurements

Ping provides several RTT measurements:

| Measurement | Description |
|---|---|
| Minimum RTT | Fastest recorded response. |
| Average RTT | Average response time. |
| Maximum RTT | Slowest recorded response. |
| Mean Deviation | Variation in measured response times. |

Example:

```text
rtt min/avg/max/mdev = 10.2/15.4/32.8/7.1 ms
```

This indicates:

- Minimum RTT: 10.2 ms.
- Average RTT: 15.4 ms.
- Maximum RTT: 32.8 ms.
- Mean deviation: 7.1 ms.

A large difference between minimum and maximum RTT may indicate variable network conditions.

However, the cause should be investigated rather than assumed.

#### Understanding Jitter

Jitter describes variation in packet delay over time.

For example, consider the following RTT measurements:

```text
10 ms
12 ms
11 ms
45 ms
13 ms
```

The response time is usually around 10–13 milliseconds, but one response takes significantly longer.

This variation can affect applications that require predictable packet delivery.

Jitter is particularly important for:

- Voice over IP (VoIP).
- Video conferencing.
- Online gaming.
- Live audio and video streaming.
- Real-time communication systems.

The `mdev` value displayed by Linux ping provides a measure of variation in RTT samples. It is not identical to every formal network jitter metric.

#### Understanding the Relationship Between Packet Loss, Latency, and Jitter

These measurements describe different aspects of network performance.

| Metric | What It Measures | Possible Impact |
|---|---|---|
| Packet Loss | Missing packet responses | Retransmissions and interrupted communication |
| Latency | Communication delay | Slow application response |
| Jitter | Variation in packet delay | Unstable real-time communication |
| Throughput | Actual data transfer rate | Slow downloads and uploads |
| Bandwidth | Maximum theoretical or configured capacity | Limits the potential transfer rate |

A network may have low packet loss but high latency.

Similarly, a network may have low average latency but significant jitter.

These measurements should be analyzed together to understand overall network quality.

#### Understanding Network Congestion

Network congestion occurs when the amount of traffic exceeds the available capacity of a network link or device.

Possible symptoms include:

- Increased latency.
- Packet loss.
- Variable response times.
- Reduced throughput.
- TCP retransmissions.
- Delayed application responses.

Congestion may occur on:

- Local network links.
- Wireless access points.
- Switch uplinks.
- Routers.
- Internet connections.
- Data center network interfaces.

Useful commands include:

```bash
ip -s link
```

```bash
ss -s
```

```bash
sar -n DEV 1 5
```

The `sar` command requires the `sysstat` package and suitable data collection support.

These commands provide useful information about interface statistics, socket states, and network activity, but they do not independently prove that congestion is occurring.

#### Monitoring Packet Loss and Latency Over Time

A single ping test provides only a limited snapshot.

Repeated measurements help identify intermittent problems and performance changes.

Example:

```bash
ping -i 1 -c 60 8.8.8.8
```

Save the results to a file:

```bash
ping -i 1 -c 60 8.8.8.8 > ping-results.txt
```

Display timestamps:

```bash
ping -D -i 1 -c 60 8.8.8.8
```

Monitor multiple destinations separately:

```bash
ping -c 20 192.168.1.1
ping -c 20 8.8.8.8
ping -c 20 example.com
```

Comparing a local gateway, external IP address, and hostname can help distinguish local connectivity, external routing, and DNS-related problems.

#### Investigating Packet Loss with Additional Tools

Ping results should be combined with other diagnostic information.

Inspect interface errors and drops:

```bash
ip -s link
```

Inspect socket statistics:

```bash
ss -s
```

Trace the network path:

```bash
traceroute 8.8.8.8
```

Monitor the path with MTR:

```bash
mtr -rw -c 20 8.8.8.8
```

Capture ICMP packets:

```bash
sudo tcpdump -nn -i any icmp
```

These tools help investigate whether problems are associated with the local interface, routing path, remote destination, or packet filtering.

#### Understanding ICMP Rate Limiting

Some network devices limit the number of ICMP messages they generate.

For example, a router may forward ordinary application traffic successfully while responding to only a limited number of ping requests.

This can produce apparent packet loss in ping results even when application communication is working normally.

Similarly, a router may respond slowly to ICMP probes because diagnostic traffic receives lower processing priority.

Therefore:

- Do not assume that every missing ping response represents lost application traffic.
- Compare ICMP results with TCP-based tests.
- Inspect the behavior of multiple destinations.
- Use packet captures when necessary.
- Consider device-specific rate-limiting behavior.

#### Understanding Bandwidth and Throughput

Bandwidth represents the maximum data-carrying capacity of a network connection.

Throughput represents the amount of data successfully transferred over a period of time.

For example:

- A connection may have a theoretical capacity of 1 Gbps.
- Actual application throughput may be 700 Mbps.
- Congestion, protocol overhead, packet loss, and system limitations may reduce throughput.

Ping is not a bandwidth measurement tool.

To test actual network throughput, tools such as `iperf3` can be used.

On one system:

```bash
iperf3 -s
```

On another system:

```bash
iperf3 -c 192.168.1.10
```

The server and client must be able to communicate over the required port, which is TCP port 5201 by default for iperf3.

This test measures throughput between the two endpoints and should be performed only on networks where testing is authorized.

### Testing Network Reachability

Network reachability refers to the ability of a system to communicate with a specific destination through the available network path.

A destination may be reachable through one protocol but unavailable through another.

For example, a server may respond to ICMP Echo Requests while refusing TCP connections on port 22.

Similarly, a server may block ping requests while continuing to accept HTTPS connections.

Therefore, reachability must be evaluated according to the type of communication being tested.

#### Understanding Different Types of Reachability

Network reachability can be examined at several levels.

**Local Reachability**

Determines whether the local system's networking stack is functioning and whether local interfaces are configured correctly.

Example:

```bash
ping -c 4 127.0.0.1
```

**Local Network Reachability**

Determines whether the system can communicate with devices on its local network.

Example:

```bash
ping -c 4 192.168.1.1
```

**Remote IP Reachability**

Determines whether a remote IP address responds to network probes.

Example:

```bash
ping -c 4 8.8.8.8
```

**Hostname Reachability**

Tests communication using a hostname, including the name-resolution process.

Example:

```bash
ping -c 4 example.com
```

**Service Reachability**

Determines whether a particular network service is accessible on a destination host and port.

Example:

```bash
nc -vz 192.168.1.10 22
```

These tests investigate different parts of network communication and should not be treated as interchangeable.

#### Testing Local Connectivity

Start by testing the local loopback interface.

```bash
ping -c 4 127.0.0.1
```

The loopback interface is commonly named `lo`.

Inspect it:

```bash
ip addr show lo
```

The loopback address verifies communication through the local networking stack without requiring communication with another physical machine.

A successful loopback test does not prove that an external network interface is working.

#### Testing Local Network Reachability

Identify the default gateway:

```bash
ip route
```

Example output:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

In this example:

- Gateway: `192.168.1.1`
- Local interface: `eth0`
- Local address: `192.168.1.10`
- Network prefix: `/24`

Test the gateway:

```bash
ping -c 4 192.168.1.1
```

If the gateway does not respond, inspect:

- Interface status.
- IP address and subnet configuration.
- Neighbor resolution.
- VLAN configuration.
- Gateway availability.
- Firewall behavior.

Inspect the neighbor table:

```bash
ip neigh show
```

This helps determine whether the local system has learned a link-layer address for the gateway.

An incomplete or failed neighbor entry can indicate an address-resolution problem, although it is not definitive by itself.

#### Testing Remote IP Reachability

After verifying local network connectivity, test an external IP address.

```bash
ping -c 4 8.8.8.8
```

If the local gateway responds but the external address does not, investigate:

- Default routing.
- Upstream router connectivity.
- NAT configuration where applicable.
- Firewall restrictions.
- ISP connectivity.
- Remote ICMP filtering.

Inspect the selected route:

```bash
ip route get 8.8.8.8
```

This command shows which route and source address the kernel selects for the destination.

A successful external ping indicates that ICMP communication worked with that destination during the test.

It does not prove that all external services are available.

#### Testing Reachability Through Hostnames

When testing a hostname, the system must first resolve the name into an IP address.

Example:

```bash
ping -c 4 example.com
```

If hostname resolution fails, investigate DNS separately.

Test the resolver:

```bash
getent hosts example.com
```

Query DNS:

```bash
dig example.com
```

Compare with a direct IP connectivity test:

```bash
ping -c 4 8.8.8.8
```

Possible outcomes:

| IP Connectivity | DNS Resolution | Possible Interpretation |
|---|---|---|
| Working | Working | Basic IP and DNS tests succeeded. |
| Working | Failing | Investigate DNS configuration and resolution. |
| Failing | Working | Investigate routing, ICMP filtering, or destination behavior. |
| Failing | Failing | Investigate local configuration, gateway, and upstream connectivity. |

These results are diagnostic indicators, not definitive conclusions.

#### Testing TCP Service Reachability

A destination may be reachable through IP but have a specific application service unavailable.

For example, a server may respond to ping while its SSH service is stopped.

Use `nc` to test a TCP port:

```bash
nc -vz 192.168.1.10 22
```

Test HTTPS:

```bash
nc -vz example.com 443
```

The `-z` option performs a connection scan without sending application data, while `-v` enables verbose output.

A successful TCP connection indicates that a connection was established to the selected destination and port.

It does not prove that the application is functioning correctly after the connection is established.

For more application-specific checks, use the appropriate client.

Test HTTP or HTTPS:

```bash
curl -I https://example.com
```

Test SSH:

```bash
ssh -v user@192.168.1.10
```

These tools help distinguish transport-level connectivity from application-level failures.

#### Understanding Connection Results

Network connectivity tests can produce several common results.

**Successful Response**

The destination returned a response to the selected probe.

Possible interpretation:

- The tested communication path worked.
- The destination or service responded.
- The test does not guarantee that unrelated services are available.

**Request Timed Out**

No matching response arrived within the configured waiting period.

Possible causes:

- Packet filtering.
- Packet loss.
- Routing failures.
- Unavailable destination.
- Rate limiting.
- Remote system restrictions.

**Destination Host Unreachable**

The local system or an intermediate router reported that the destination host could not be reached.

Possible causes:

- Neighbor resolution failure.
- Missing or incorrect routes.
- An unavailable host.
- Network configuration problems.

**Destination Network Unreachable**

The network path to the destination network is unavailable according to the reporting system.

Possible causes:

- Missing route.
- Incorrect gateway.
- Upstream routing failure.

**Connection Refused**

A TCP connection attempt received an explicit rejection.

Possible causes:

- No application listening on the requested port.
- The service is bound to a different address.
- A firewall actively rejects the connection.

**Connection Reset**

The connection was unexpectedly terminated by the remote system or an intermediate network device.

Possible causes include:

- Application termination.
- Server-side connection handling.
- Firewall or proxy behavior.
- Network interruptions.

#### Using Multiple Tests to Verify Reachability

A reliable reachability investigation should use more than one diagnostic method.

Example workflow:

**1. Inspect the interface**

```bash
ip -br addr
```

**2. Inspect the routing table**

```bash
ip route
```

**3. Test the default gateway**

```bash
ping -c 4 192.168.1.1
```

**4. Test an external IP address**

```bash
ping -c 4 8.8.8.8
```

**5. Test DNS resolution**

```bash
getent hosts example.com
```

**6. Test a TCP service**

```bash
nc -vz example.com 443
```

**7. Test the application**

```bash
curl -I https://example.com
```

**8. Inspect the route**

```bash
traceroute example.com
```

This sequence moves from basic network configuration toward application-level communication.

It helps identify whether a problem is related to local networking, routing, DNS, transport connectivity, or the application itself.

#### Understanding Reachability in Multi-Homed Systems

A multi-homed system has more than one network interface or network path.

For example, a Linux server may have:

- An interface connected to a private network.
- An interface connected to a public network.
- A VPN interface.
- A virtual bridge.
- A container network interface.

In these environments, connectivity tests should verify the intended source address and route.

Inspect interfaces:

```bash
ip -br addr
```

Inspect routing tables:

```bash
ip route show table all
```

Inspect routing policy rules:

```bash
ip rule show
```

Test a destination using a specific interface:

```bash
ping -I eth0 -c 4 8.8.8.8
```

Test a destination using a specific source address:

```bash
ping -I 192.168.1.10 -c 4 8.8.8.8
```

This is useful when diagnosing asymmetric routing, incorrect route selection, and source-address-related connectivity problems.

#### Understanding Asymmetric Routing

Asymmetric routing occurs when packets traveling from one endpoint to another follow different network paths in each direction.

For example:

```text
Forward Path:

Client ----> Router A ----> Router B ----> Server


Return Path:

Client <---- Router C <---- Router D <---- Server
```

Asymmetric routing is not inherently a network failure.

However, it can cause problems when:

- Firewalls maintain stateful connection information.
- Different paths have different filtering rules.
- Routing policies are inconsistent.
- Reverse path filtering rejects unexpected traffic.
- Network paths have different MTU or performance characteristics.

When diagnosing asymmetric routing, inspect both the forward and return paths where access permits.

#### Reachability and Firewall Behavior

A firewall can affect network reachability in different ways.

**DROP**

Packets are silently discarded without an explicit rejection response.

The sender may experience a timeout.

**REJECT**

Packets are actively rejected, potentially using an ICMP error message or a TCP reset.

The sender may receive an immediate failure indication.

These behaviors can produce different diagnostic results.

Inspect the firewall configuration on the relevant systems before changing any rules.

Do not disable firewall protection simply to test connectivity.

#### Reachability Testing Best Practices

Follow these practices when testing network reachability:

1. Begin with the local loopback interface.
2. Verify that the network interface is operational.
3. Inspect IP addresses and subnet prefixes.
4. Identify and test the default gateway.
5. Test remote IP connectivity separately from DNS resolution.
6. Test the specific TCP or UDP service when appropriate.
7. Distinguish network reachability from application availability.
8. Inspect routing and firewall configuration when necessary.
9. Consider ICMP filtering and rate limiting.
10. Use multiple diagnostic tools to confirm results.
11. Test the expected source interface on multi-homed systems.
12. Avoid making disruptive network changes during remote sessions.
13. Record diagnostic results for comparison.
14. Verify that the actual application works after connectivity is restored.

---


## Tracing Network Routes

Network route tracing is an important technique in Linux network troubleshooting. It helps administrators understand how packets travel from a source system to a destination across interconnected networks.

When a system communicates with a remote host, packets usually pass through multiple routers before reaching their destination. Each router that forwards a packet represents a network hop.

Route tracing tools identify these intermediate hops and measure the time required to receive responses from them.

Linux provides several utilities for investigating network paths, including:

- `traceroute`: Identifies intermediate routers along a network path.
- `tracepath`: Traces network paths and helps investigate Path MTU information.
- `mtr`: Combines continuous route tracing with latency and packet-loss statistics.

These tools are useful for diagnosing routing failures, network congestion, unexpected routing paths, and connectivity problems between different networks.

### Understanding Traceroute

`traceroute` is a network diagnostic utility that identifies the routers a packet passes through when traveling from a source system to a destination.

It works by sending probe packets with progressively increasing Time to Live (TTL) values.

Each router that receives a packet decreases its TTL by one. When the TTL reaches zero, the router discards the packet and may return an ICMP Time Exceeded message to the original sender.

By analyzing these responses, `traceroute` can identify intermediate routers along the network path.

#### Understanding the Purpose of Traceroute

The primary purpose of `traceroute` is to discover the network path between two systems.

It helps administrators:

- Identify intermediate routers.
- Understand how packets travel across networks.
- Investigate routing failures.
- Identify where communication stops.
- Measure response times at individual hops.
- Detect unexpected routing paths.
- Investigate possible network congestion.
- Compare different network routes.
- Identify routing changes over time.
- Support network performance investigations.

For example, a user may report that a remote server is unreachable.

A basic `ping` test may indicate that the destination is not responding, but it does not reveal where the communication problem occurs.

`traceroute` provides additional information by showing the intermediate network devices that respond along the path.

#### Understanding TTL and Hop Limits

TTL stands for Time to Live in IPv4.

It is an eight-bit field in the IPv4 header that prevents packets from circulating indefinitely because of routing loops.

Every router that forwards an IPv4 packet decreases its TTL by at least one.

When the TTL reaches zero, the router discards the packet and normally generates an ICMP Time Exceeded message.

IPv6 uses a similar field called Hop Limit.

The Hop Limit is also decreased by one whenever an IPv6 packet is forwarded by a router.

Although the fields have different names, they serve the same general purpose.

#### How Traceroute Works

The standard Linux `traceroute` implementation commonly uses UDP probes by default.

The tracing process generally follows these steps:

1. The source sends a probe with TTL set to 1.
2. The first router receives the packet.
3. The router decreases TTL to zero and discards the packet.
4. The router returns an ICMP Time Exceeded message.
5. The source records the router's address and response time.
6. The source sends another probe with TTL set to 2.
7. The second router responds when the TTL expires.
8. The process continues with increasing TTL values.
9. Eventually, a probe reaches the destination.
10. The destination returns a response indicating that the trace has reached its target.

The process can be represented as:

```text
Source
  |
  | TTL = 1
  v
Router 1 ---- ICMP Time Exceeded
  |
  | TTL = 2
  v
Router 2 ---- ICMP Time Exceeded
  |
  | TTL = 3
  v
Router 3 ---- ICMP Time Exceeded
  |
  | TTL = 4
  v
Destination -- Destination Response
```

The destination response depends on the probe method.

For example, with the default UDP method, the destination commonly returns ICMP Destination Unreachable with the Port Unreachable code because the selected high-numbered UDP port is not listening.

With ICMP Echo probes, the destination normally returns an ICMP Echo Reply.

With TCP probes, the destination may return a TCP SYN-ACK or RST.

#### Understanding Network Hops

A network hop represents one forwarding step performed by a router.

For example:

```text
Host A
  |
  v
Router 1
  |
  v
Router 2
  |
  v
Router 3
  |
  v
Router 4
  |
  v
Host B
```

In this example, four routers are located between the source and destination.

Each responding router may appear as a separate hop in the traceroute output.

The number of hops can vary depending on:

- Network topology.
- Routing configuration.
- Destination location.
- Internet service provider.
- Routing policies.
- Network congestion.
- Load balancing.
- Changes in network conditions.

A larger number of hops does not automatically indicate a slower or worse connection.

The actual performance depends on the characteristics of each network segment and the selected route.

#### Understanding Traceroute Probe Methods

Different traceroute methods use different protocols.

**UDP Traceroute**

The traditional Linux `traceroute` command commonly uses UDP probes.

Example:

```bash
traceroute example.com
```

Intermediate routers usually respond with ICMP Time Exceeded messages.

The destination commonly responds with ICMP Port Unreachable when the probe reaches an unused UDP port.

**ICMP Traceroute**

ICMP-based tracing uses Echo Request messages as probes.

Example:

```bash
traceroute -I example.com
```

This method is similar to the probing behavior of `ping`.

The destination typically responds with an ICMP Echo Reply.

**TCP Traceroute**

TCP-based tracing sends TCP probes, often using a selected destination port.

Example:

```bash
traceroute -T -p 443 example.com
```

This can be useful when UDP or ICMP probes are filtered but TCP traffic is permitted.

The destination may respond with a TCP SYN-ACK if the port is open or a TCP RST if the port is closed.

A TCP-based trace can be more representative of the path used by a particular application, although network policies and load balancing can still cause differences.

#### Understanding Traceroute Limitations

Traceroute is a diagnostic tool, not a complete representation of all network behavior.

Some important limitations include:

- Intermediate routers may block ICMP responses.
- Firewalls may filter UDP, ICMP, or TCP probes.
- Routers may rate-limit diagnostic responses.
- Some devices do not return useful TTL-expired messages.
- Different probes may follow different paths.
- Load balancing may produce different responding routers.
- Response times include router processing and return-path delays.
- A missing response does not prove that a router is unable to forward traffic.

A traceroute result should therefore be interpreted together with other network measurements.

### Working with traceroute

The `traceroute` command is used to discover the network path between a Linux system and a destination.

It is available in many Linux distributions, although it may need to be installed separately.

#### Installing traceroute

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install traceroute
```

On Fedora:

```bash
sudo dnf install traceroute
```

On RHEL-compatible systems:

```bash
sudo dnf install traceroute
```

On Arch Linux:

```bash
sudo pacman -S traceroute
```

Verify the installation:

```bash
traceroute --version
```

The exact package name and availability may differ between distributions.

#### Basic traceroute Syntax

The general syntax is:

```bash
traceroute [options] destination
```

The destination can be:

- An IPv4 address.
- An IPv6 address.
- A hostname.
- A domain name.

Example:

```bash
traceroute example.com
```

This command attempts to identify the routers between the local system and `example.com`.

#### Reading Basic Traceroute Output

Example:

```text
traceroute to example.com (93.184.216.34), 30 hops max
 1  192.168.1.1       1.123 ms  1.045 ms  1.210 ms
 2  10.10.0.1         5.432 ms  5.321 ms  5.610 ms
 3  172.16.10.1      12.345 ms 12.100 ms 12.450 ms
 4  203.0.113.1      18.765 ms 18.900 ms 18.500 ms
 5  93.184.216.34    22.100 ms 22.300 ms 22.050 ms
```

Each line represents a hop.

| Field | Description |
|---|---|
| Hop Number | Position of the responding router in the path. |
| IP Address | Address of the responding network device. |
| Hostname | Reverse-resolved name, when available. |
| Response Time 1 | RTT of the first probe. |
| Response Time 2 | RTT of the second probe. |
| Response Time 3 | RTT of the third probe. |

By default, Linux traceroute commonly sends three probes for each TTL value.

The displayed response times represent round-trip measurements from the source to the responding device and back.

They are not necessarily the one-way forwarding delays of that router.

#### Setting the Maximum Number of Hops

The `-m` option specifies the maximum number of hops.

```bash
traceroute -m 15 example.com
```

This command limits the trace to 15 hops.

It is useful when investigating a destination that may be unreachable or located beyond a known network boundary.

If the destination is not reached within the configured maximum, the trace stops.

#### Setting the Number of Probes Per Hop

The `-q` option specifies how many probes are sent for each hop.

```bash
traceroute -q 5 example.com
```

This sends five probes per TTL value.

Increasing the number of probes provides more observations but also increases the duration and amount of diagnostic traffic.

#### Setting the Maximum Wait Time

The `-w` option controls how long traceroute waits for a response to each probe.

```bash
traceroute -w 2 example.com
```

This sets the response wait time to approximately two seconds.

A longer timeout can be useful when investigating networks with high latency, but it also increases the total time required to complete a trace.

#### Disabling Hostname Resolution

The `-n` option disables reverse DNS lookups.

```bash
traceroute -n example.com
```

Instead of displaying hostnames, the command displays IP addresses.

This can make tracing faster when reverse DNS servers are slow or unavailable.

It is particularly useful when performing repeated troubleshooting tests.

#### Using IPv4 and IPv6

Force IPv4:

```bash
traceroute -4 example.com
```

Force IPv6:

```bash
traceroute -6 example.com
```

Trace an IPv6 address:

```bash
traceroute -6 2001:4860:4860::8888
```

IPv4 and IPv6 may follow different routing paths.

Testing both can help identify protocol-specific routing problems.

#### Using ICMP Probes

The `-I` option selects ICMP Echo Request probes.

```bash
traceroute -I example.com
```

This method can be useful when UDP probes are blocked by network policies.

It can also make the trace behavior more similar to a conventional ping test.

#### Using TCP Probes

The `-T` option selects TCP SYN probes in the common Linux traceroute implementation.

Use `-p` to select the destination port.

Example using HTTPS:

```bash
traceroute -T -p 443 example.com
```

Example using SSH:

```bash
traceroute -T -p 22 192.168.1.10
```

TCP-based tracing is useful when investigating the path to a specific TCP service.

However, the trace does not establish that the application itself is working correctly.

#### Specifying the Source Address

The `-s` option specifies the source address used for probes.

```bash
traceroute -s 192.168.1.10 example.com
```

This is useful on systems with multiple IP addresses or network interfaces.

The selected address must be assigned and usable by the local system.

#### Specifying the Source Interface

Some Linux traceroute implementations support selecting an interface with `-i`.

```bash
traceroute -i eth0 example.com
```

Option support can vary by implementation and version.

Check the local manual:

```bash
man traceroute
```

#### Setting the Initial and Maximum TTL

The `-f` option specifies the initial TTL.

```bash
traceroute -f 5 -m 15 example.com
```

This begins tracing at TTL 5 and continues up to TTL 15.

It can be useful when the first few network hops are already known.

The `-m` option controls the maximum TTL.

#### Understanding Asterisks in Traceroute

Example:

```text
traceroute to example.com, 30 hops max
 1  192.168.1.1     1.123 ms  1.045 ms  1.210 ms
 2  10.10.0.1       5.432 ms  5.321 ms  5.610 ms
 3  * * *
 4  203.0.113.1    18.765 ms 18.900 ms 18.500 ms
 5  example.com    22.100 ms 22.300 ms 22.050 ms
```

The asterisks indicate that traceroute did not receive a response for those probes within the configured timeout.

Possible reasons include:

- ICMP filtering.
- Firewall restrictions.
- Router rate limiting.
- Delayed responses.
- Devices configured not to respond to diagnostic probes.
- Packet loss.

Notice that hop 4 and the destination still respond.

Therefore, the missing response at hop 3 does not prove that traffic stopped at that router.

If a router forwards packets but does not respond to traceroute probes, subsequent hops may still be reachable.

#### Saving Traceroute Results

Save the output to a file:

```bash
traceroute -n example.com > traceroute-report.txt
```

Append another test:

```bash
traceroute -n example.org >> traceroute-report.txt
```

Display the saved results:

```bash
cat traceroute-report.txt
```

This is useful when comparing routing paths over time or documenting troubleshooting activities.

#### Practical Traceroute Examples

Trace a domain:

```bash
traceroute example.com
```

Trace an external IP:

```bash
traceroute 8.8.8.8
```

Trace without reverse DNS:

```bash
traceroute -n 8.8.8.8
```

Trace using TCP port 443:

```bash
traceroute -T -p 443 example.com
```

Trace using ICMP:

```bash
traceroute -I example.com
```

Trace using IPv6:

```bash
traceroute -6 2001:4860:4860::8888
```

Trace with a limited number of probes:

```bash
traceroute -q 2 -m 20 -w 2 example.com
```

#### Understanding the Difference Between Traceroute and Ping

| Feature | ping | traceroute |
|---|---|---|
| Primary Purpose | Test destination response | Identify intermediate network hops |
| Main Mechanism | ICMP Echo Requests | TTL/Hop Limit-based probes |
| Intermediate Routers | Not normally displayed | Displayed when they respond |
| Latency Information | Destination RTT | RTT measurements for responding hops |
| Packet Loss | Reports missing Echo Replies | Reports unanswered probes |
| Routing Path | Not displayed | Attempts to reveal the path |
| Typical Use | Basic connectivity checks | Routing and path troubleshooting |

Both tools are useful, but they answer different questions.

### Understanding Tracepath and MTR

Linux provides additional tools for investigating network paths.

Two important utilities are `tracepath` and `mtr`.

`tracepath` performs route tracing and can help identify Path MTU information without typically requiring elevated privileges.

`mtr` combines traceroute functionality with continuous ping-like measurements, allowing administrators to monitor the network path over time.

#### Understanding tracepath

`tracepath` is a Linux network diagnostic utility that discovers the route toward a destination.

Like traceroute, it uses increasing TTL values to identify intermediate routers.

Its important feature is the ability to investigate Path MTU Discovery (PMTUD).

Path MTU represents the largest IP packet that can travel across a network path without fragmentation.

When a packet is too large for a link, the network may return an ICMP message indicating that the packet cannot be forwarded at its current size.

For IPv4, this may be an ICMP Destination Unreachable message with the Fragmentation Needed code.

For IPv6, routers return an ICMPv6 Packet Too Big message.

These messages allow the sending system to adjust packet sizes.

#### Installing tracepath

On Debian and Ubuntu, `tracepath` is commonly provided by the `iputils-tracepath` package.

```bash
sudo apt update
sudo apt install iputils-tracepath
```

On Fedora and other distributions, the utility may be included in an iputils package.

```bash
sudo dnf install iputils
```

Package availability and naming can vary by distribution.

Verify the installation:

```bash
tracepath --version
```

If that option is unsupported, inspect the command's help or manual:

```bash
tracepath -h
```

#### Basic tracepath Syntax

The general syntax is:

```bash
tracepath [options] destination
```

Example:

```bash
tracepath example.com
```

The command traces the network path toward the destination and reports responding hops.

#### Reading tracepath Output

Example:

```text
1?: [LOCALHOST]                      pmtu 1500
1:  192.168.1.1                      1.234ms
2:  10.10.0.1                        5.432ms
3:  172.16.10.1                     12.345ms
4:  203.0.113.1                     18.765ms
5:  example.com                     22.100ms reached
     Resume: pmtu 1500 hops 5 back 5
```

Important fields:

| Field | Description |
|---|---|
| Hop Number | Position of the responding router. |
| Router Address | IP address of the responding device. |
| Response Time | Round-trip response time. |
| `pmtu` | Path Maximum Transmission Unit information. |
| `reached` | Indicates that the destination was reached. |
| `Resume` | Summary of the discovered path and measurements. |

The exact output format may differ between versions.

#### Understanding Path MTU Discovery

Path MTU Discovery determines the maximum packet size that can travel across a network path.

Different links may support different MTU values.

For example:

```text
Host A
  |
  | MTU 1500
  v
Router 1
  |
  | MTU 1492
  v
Router 2
  |
  | MTU 1400
  v
Destination
```

The smallest MTU along the path can constrain the maximum packet size that can be transmitted without fragmentation or packet-size adjustment.

A common Ethernet interface MTU is 1500 bytes.

However, tunnels, VPNs, PPPoE, VLAN-related encapsulation, and other technologies may introduce additional overhead or different MTU requirements.

#### Understanding MTU-Related Problems

MTU problems can cause unusual connectivity failures.

For example:

- Small packets work normally.
- Large packets fail or become delayed.
- Some websites load partially.
- SSH connections work but large transfers stall.
- VPN connections experience intermittent problems.

These symptoms may indicate a Path MTU Discovery problem.

Inspect the local interface MTU:

```bash
ip link show
```

Inspect the route:

```bash
ip route get 8.8.8.8
```

Use tracepath:

```bash
tracepath 8.8.8.8
```

For additional investigation, a controlled IPv4 ping test can be performed:

```bash
ping -M do -s 1472 -c 4 8.8.8.8
```

On a standard 1500-byte IPv4 path, 1472 bytes of ICMP payload plus 8 bytes of ICMP header and 20 bytes of IPv4 header produce a 1500-byte IP packet.

This example assumes no additional IP header options or encapsulation overhead.

The `-M do` option requests that the IPv4 packet not be fragmented.

The test should be adjusted to match the expected path MTU and should not be interpreted as a universal test for all network configurations.

#### Understanding MTR

`mtr` stands for My Traceroute.

It combines the functionality of:

- `ping`, for repeated response-time measurements.
- `traceroute`, for discovering intermediate network hops.

Unlike a traditional one-time traceroute, MTR continuously sends probes and updates its statistics.

This makes it useful for investigating intermittent network problems.

MTR can help identify:

- Packet loss.
- Variable response times.
- Network latency.
- Routing changes.
- Intermittent connectivity.
- Potentially problematic network segments.

#### Installing MTR

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install mtr
```

On Fedora:

```bash
sudo dnf install mtr
```

On Arch Linux:

```bash
sudo pacman -S mtr
```

Verify the installation:

```bash
mtr --version
```

#### Running MTR Interactively

Basic usage:

```bash
mtr example.com
```

MTR starts an interactive interface and continuously updates network statistics.

Press `q` to quit.

The interactive display commonly includes:

- Loss percentage.
- Sent probes.
- Received responses.
- Best response time.
- Average response time.
- Worst response time.
- Standard deviation.

The exact fields depend on the MTR version and display mode.

#### Understanding MTR Output

Example:

```text
HOST: linux-host             Loss%   Snt   Last   Avg  Best  Wrst StDev
  1. 192.168.1.1              0.0%    20    1.2   1.4   1.0   2.1   0.3
  2. 10.10.0.1                0.0%    20    5.4   5.8   4.9   8.2   0.7
  3. 172.16.10.1              10.0%    20   12.1  12.8  11.5  20.4   2.1
  4. 203.0.113.1              0.0%    20   18.7  19.1  18.2  22.5   1.0
  5. example.com               0.0%    20   22.1  22.4  21.8  25.2   0.8
```

Important fields:

| Field | Description |
|---|---|
| `HOST` | Address or hostname of the responding hop. |
| `Loss%` | Percentage of probes without a response from that hop. |
| `Snt` | Number of probes sent. |
| `Last` | Most recent response time. |
| `Avg` | Average response time. |
| `Best` | Lowest response time. |
| `Wrst` | Highest response time. |
| `StDev` | Standard deviation of response times. |

A hop showing packet loss does not automatically mean that it is dropping forwarded traffic.

Some routers prioritize forwarding ordinary packets while limiting responses to diagnostic probes.

For example, if an intermediate hop reports 10% loss but all later hops and the destination show 0% loss, the intermediate router may simply be limiting its own diagnostic responses.

Loss that continues across subsequent hops, especially at the destination, provides stronger evidence of an end-to-end problem, although further investigation is still required.

#### Running MTR in Report Mode

The `-r` option runs MTR in report mode.

Example:

```bash
mtr -r example.com
```

The command performs a finite test and prints a report.

Use `-c` to specify the number of probes:

```bash
mtr -r -c 20 example.com
```

This performs 20 probe cycles and prints the final report.

#### Disabling Reverse DNS Resolution

The `-n` option disables hostname resolution.

```bash
mtr -n -r -c 20 8.8.8.8
```

This displays IP addresses instead of attempting reverse DNS lookups.

It is useful when reverse DNS is slow or unavailable.

#### Using TCP and UDP Modes

MTR commonly supports different probe methods depending on its build and platform.

TCP mode:

```bash
mtr --tcp -P 443 example.com
```

This attempts to use TCP probes toward port 443.

UDP mode:

```bash
mtr --udp example.com
```

Option availability can vary by version.

Inspect the installed manual:

```bash
man mtr
```

These modes are useful when investigating differences between ICMP, UDP, and TCP network behavior.

#### Using IPv4 and IPv6 with MTR

Force IPv4:

```bash
mtr -4 example.com
```

Force IPv6:

```bash
mtr -6 example.com
```

IPv4 and IPv6 may follow different network paths and experience different connectivity conditions.

Comparing both can help identify protocol-specific problems.

#### Saving MTR Reports

Save a report:

```bash
mtr -r -c 30 -n example.com > mtr-report.txt
```

Append another test:

```bash
mtr -r -c 30 -n 8.8.8.8 >> mtr-report.txt
```

Inspect the report:

```bash
cat mtr-report.txt
```

This is useful for documenting network behavior and sharing diagnostic information with network administrators or service providers.

#### Comparing traceroute, tracepath, and MTR

| Feature | traceroute | tracepath | MTR |
|---|---|---|---|
| Route Discovery | Yes | Yes | Yes |
| Repeated Measurements | Usually limited probes per hop | Usually limited probes per hop | Continuous |
| Latency Measurements | Yes | Yes | Yes |
| Packet Loss Statistics | Per-probe responses | Per-probe responses | Continuous statistics |
| Path MTU Information | Not its primary purpose | Yes | Not its primary purpose |
| Interactive Monitoring | No, normally | No, normally | Yes |
| Report Mode | Output redirection | Output redirection | Yes |
| Typical Use | Discover network paths | Route and PMTU investigation | Continuous path analysis |

Use the appropriate utility depending on the troubleshooting requirement.

### Analyzing Network Hops

Analyzing network hops involves interpreting the routers discovered by route-tracing tools and understanding how each hop contributes to the overall communication path.

A traceroute or MTR report provides more than a list of IP addresses. It can reveal routing behavior, response-time variations, filtering, and possible network problems.

However, interpreting these results correctly requires understanding the limitations of diagnostic probes.

#### Understanding the Structure of a Network Path

Consider the following example:

```text
Source Host
    |
    v
Local Gateway
    |
    v
ISP Router
    |
    v
Regional Router
    |
    v
Transit Router
    |
    v
Destination Network
    |
    v
Destination Host
```

Each responding router represents a hop along the discovered path.

The path may include:

- The local default gateway.
- Internal enterprise routers.
- ISP access routers.
- Provider backbone routers.
- Internet transit networks.
- Destination network routers.

Not every router is guaranteed to respond to diagnostic probes.

Some devices may forward packets without returning ICMP messages.

#### Understanding Hop Numbers

Traceroute assigns a number to each TTL level.

Example:

```text
1  192.168.1.1
2  10.10.0.1
3  172.16.10.1
4  203.0.113.1
5  93.184.216.34
```

The first hop normally represents the first responding router.

The second hop represents the next responding router, and so on.

However, a hop number is not a permanent identifier for a specific router.

Routing changes, load balancing, and different probe paths may cause the same destination to appear with different hop sequences.

#### Analyzing Hop Response Times

Each responding hop may report several round-trip time measurements.

Example:

```text
1  192.168.1.1       1.0 ms   1.2 ms   1.1 ms
2  10.10.0.1         5.0 ms   5.3 ms   5.1 ms
3  172.16.10.1      12.0 ms  12.4 ms  12.1 ms
4  203.0.113.1      18.0 ms  18.5 ms  18.2 ms
5  93.184.216.34    22.0 ms  22.3 ms  22.1 ms
```

Response times may increase as packets travel farther through the network.

This is normal because packets travel across additional links and network devices.

However, a large response-time increase between consecutive hops may deserve further investigation.

Possible causes include:

- Longer physical distance.
- Additional network processing.
- Queueing delays.
- Congestion.
- Different return paths.
- ICMP response rate limiting.

Remember that the response time shown for a router includes the return journey of its ICMP response. It is not a direct measurement of the forwarding delay introduced by that router.

#### Identifying Possible Latency Problems

Consider this example:

```text
1  192.168.1.1        1 ms   1 ms   1 ms
2  10.10.0.1          5 ms   5 ms   5 ms
3  172.16.10.1       80 ms  82 ms  79 ms
4  203.0.113.1       85 ms  84 ms  86 ms
5  example.com       90 ms  91 ms  89 ms
```

The response time increases significantly at hop 3.

This could indicate:

- A longer network segment.
- Queueing or congestion.
- A different return route.
- Slow ICMP processing.
- A change in the network path.

If later hops continue to show similarly increased response times, the issue may affect the path beyond hop 3.

However, the increase alone does not prove that hop 3 is the source of a forwarding problem.

Compare the results with MTR, TCP-based tests, and application performance before drawing conclusions.

#### Understanding Packet Loss at Individual Hops

Packet loss in traceroute or MTR output must be interpreted carefully.

Example:

```text
1  192.168.1.1       0% loss
2  10.10.0.1         0% loss
3  172.16.10.1      40% loss
4  203.0.113.1       0% loss
5  example.com       0% loss
```

The loss reported at hop 3 may indicate that the router is limiting or deprioritizing diagnostic responses.

Because later hops and the destination show no loss, there is no evidence from this report that the router is dropping the same percentage of forwarded traffic.

Compare this with:

```text
1  192.168.1.1       0% loss
2  10.10.0.1         0% loss
3  172.16.10.1      20% loss
4  203.0.113.1      20% loss
5  example.com      20% loss
```

Here, loss continues through subsequent hops and reaches the destination.

This is stronger evidence of an end-to-end packet-loss problem somewhere along the path.

Further testing is still necessary to identify the responsible segment.

#### Understanding Missing Hops

Example:

```text
1  192.168.1.1        1.2 ms
2  10.10.0.1          5.3 ms
3  * * *
4  203.0.113.1       18.4 ms
5  example.com       22.1 ms
```

Hop 3 did not return responses.

Possible explanations include:

- ICMP filtering.
- Firewall restrictions.
- Rate limiting.
- Router configuration.
- Probe-specific filtering.

Because later hops respond, the network path continues beyond hop 3.

Missing responses should not automatically be interpreted as routing failures.

#### Understanding Private and Public IP Addresses in Traces

Traceroute may display both private and public IP addresses.

Private IPv4 ranges include:

| Address Range | Description |
|---|---|
| `10.0.0.0/8` | Private address space |
| `172.16.0.0/12` | Private address space |
| `192.168.0.0/16` | Private address space |

These addresses may appear when tracing through:

- Home routers.
- Enterprise networks.
- ISP internal infrastructure.
- Private transit networks.

An address from a private range appearing in a traceroute does not necessarily indicate a configuration problem.

Some providers use private addressing within their infrastructure.

Additionally, routers may not return responses containing their expected interface address, depending on their configuration and response path.

#### Understanding Routing Changes

Network paths can change over time.

Reasons include:

- Dynamic routing updates.
- Link failures.
- Router maintenance.
- Traffic engineering.
- Load balancing.
- Provider changes.
- Network congestion.
- Failover mechanisms.

Run traceroute multiple times:

```bash
traceroute -n example.com
```

Compare the results later:

```bash
traceroute -n example.com
```

Save both reports for comparison.

A different route does not necessarily indicate a problem. Dynamic routing systems may select different valid paths based on network conditions and routing policies.

#### Understanding Load Balancing

Some networks distribute traffic across multiple paths.

This is commonly implemented using Equal-Cost Multi-Path routing (ECMP) or other load-balancing techniques.

As a result, different traceroute probes may receive responses from different routers.

Example:

```text
1  192.168.1.1
2  10.10.0.1
3  172.16.10.1
3  172.16.20.1
4  203.0.113.1
```

Multiple addresses at the same hop level may indicate that probes are traveling through different paths.

Some traceroute implementations support options that vary the probe flow identifiers to help investigate load-balanced routes.

The exact behavior depends on the routing devices and traceroute implementation.

#### Investigating a Routing Problem Step by Step

A practical route investigation can follow this process.

**Step 1: Check the Local Interface**

```bash
ip -br addr
```

Verify that the expected interface has an IP address and is operational.

**Step 2: Inspect the Routing Table**

```bash
ip route
```

Confirm that the expected default route exists.

**Step 3: Identify the Selected Route**

```bash
ip route get 8.8.8.8
```

Check the selected gateway, interface, and source address.

**Step 4: Test the Local Gateway**

```bash
ping -c 4 192.168.1.1
```

Verify that the local gateway responds, if it permits ICMP.

**Step 5: Trace the Route**

```bash
traceroute -n 8.8.8.8
```

Observe the responding routers and any missing hops.

**Step 6: Monitor the Path Continuously**

```bash
mtr -r -c 30 -n 8.8.8.8
```

Inspect packet loss and response-time statistics.

**Step 7: Compare Different Probe Types**

```bash
traceroute -I 8.8.8.8
```

```bash
traceroute -T -p 443 example.com
```

Different probe methods can reveal whether the network treats ICMP, UDP, and TCP traffic differently.

**Step 8: Inspect the Network Interface Statistics**

```bash
ip -s link
```

Look for increasing errors or dropped packets.

**Step 9: Verify the Destination Service**

```bash
nc -vz example.com 443
```

This checks TCP connectivity to the selected port.

**Step 10: Document the Findings**

Record:

- Source IP address.
- Destination IP address.
- Selected interface.
- Selected gateway.
- Trace results.
- Hop response times.
- Packet-loss statistics.
- Probe method.
- Date and time of testing.

This information helps identify changes and communicate findings to network administrators.

#### Common Traceroute Analysis Scenarios

**Scenario 1: The First Hop Does Not Respond**

Possible causes:

- Local gateway filters diagnostic probes.
- Firewall rules block ICMP.
- Gateway is unavailable.
- Local network configuration is incorrect.

Recommended checks:

```bash
ip route
ip neigh show
ping -c 4 192.168.1.1
```

A missing first-hop response alone does not prove that the gateway cannot forward traffic.

**Scenario 2: The Trace Stops at an Intermediate Router**

Possible causes:

- Upstream routing failure.
- Firewall filtering.
- Probe restrictions.
- Destination network filtering.
- An intermediate router that does not return diagnostic messages.

Recommended checks:

```bash
traceroute -I example.com
```

```bash
traceroute -T -p 443 example.com
```

Compare results using different probe methods.

**Scenario 3: High Latency Begins at One Hop**

Possible causes:

- Network congestion.
- Long-distance network links.
- Slow ICMP response processing.
- Asymmetric routing.

Recommended checks:

```bash
mtr -r -c 50 -n example.com
```

Compare latency at later hops and test actual application traffic.

**Scenario 4: Packet Loss Appears at Every Later Hop**

Possible causes:

- Congestion.
- Physical link problems.
- Routing instability.
- Packet loss on a shared network segment.

Recommended checks:

```bash
mtr -r -c 50 -n 8.8.8.8
```

```bash
ip -s link
```

Investigate the earliest point where loss begins and continues toward the destination.

**Scenario 5: Different Routes Appear for IPv4 and IPv6**

Possible causes:

- Different routing policies.
- Different providers or gateways.
- Separate IPv4 and IPv6 connectivity.
- IPv6 firewall configuration.
- Different network topology.

Compare:

```bash
traceroute -4 example.com
```

```bash
traceroute -6 example.com
```

#### Best Practices for Analyzing Network Hops

1. Start by verifying local interface and routing configuration.
2. Use numeric IP output when reverse DNS causes delays.
3. Run multiple probes before interpreting packet-loss results.
4. Compare consecutive hops and the final destination.
5. Do not assume that a missing hop represents a failed router.
6. Consider ICMP filtering and response rate limiting.
7. Compare UDP, ICMP, and TCP probe methods when appropriate.
8. Use MTR to observe network behavior over time.
9. Investigate Path MTU problems when large packets fail.
10. Compare IPv4 and IPv6 paths separately.
11. Check interface errors and routing tables.
12. Verify application connectivity independently.
13. Record results when investigating intermittent problems.
14. Avoid making routing changes without understanding their impact.
15. Perform route tracing only on networks where you have permission.

---


## Inspecting Network Connections

Inspecting network connections is an essential part of Linux network administration and troubleshooting. It allows administrators to understand how applications communicate over a network, identify active connections, monitor listening ports, and investigate network-related problems.

Linux provides several utilities for inspecting network connections and socket information. These tools help administrators determine which services are listening for incoming connections, which remote systems are connected, and which processes are using network resources.

Some of the most commonly used tools include:

- `netstat`: Displays network connections, routing tables, interface statistics, and protocol information.
- `ss`: Provides detailed socket information and is the modern replacement for many `netstat` operations.
- `lsof`: Identifies processes using network sockets and open files.
- `ip`: Displays and manages network interfaces, addresses, and routes.
- `fuser`: Identifies processes using specific files, ports, or sockets.

Understanding network connections is particularly important when troubleshooting unavailable services, investigating unexpected traffic, identifying port conflicts, and monitoring application communication.

### Understanding Network Sockets

A network socket is an endpoint used by a process to communicate with another process locally or across a network.

Sockets provide an interface between applications and the operating system's networking stack.

When an application communicates over a network, it typically creates a socket, configures its communication parameters, and uses that socket to send or receive data.

For example:

- A web server creates a listening socket for incoming HTTP or HTTPS connections.
- An SSH server listens for remote login requests.
- A database server listens for application connections.
- A web browser creates sockets to communicate with remote web servers.
- A DNS resolver uses sockets to send and receive DNS queries.

#### Understanding the Purpose of Network Sockets

Network sockets allow applications to communicate without needing to manage the low-level details of network transmission directly.

They provide mechanisms for:

- Establishing network communication.
- Sending and receiving data.
- Identifying communication endpoints.
- Managing connection states.
- Supporting different communication protocols.
- Handling multiple simultaneous connections.
- Communicating between processes.
- Managing local and remote application endpoints.

Sockets are fundamental to network programming and application communication in Linux.

#### Understanding Socket Components

A network socket can be described using several important properties.

| Component | Description |
|---|---|
| Address Family | Specifies the addressing system, such as IPv4 or IPv6. |
| Socket Type | Defines the communication behavior, such as stream or datagram. |
| Protocol | Specifies the transport protocol, such as TCP or UDP. |
| Local Address | Identifies the local IP address associated with the socket. |
| Local Port | Identifies the local application endpoint. |
| Remote Address | Identifies the remote IP address for a connected socket. |
| Remote Port | Identifies the remote application endpoint. |
| Socket State | Describes the current state of the socket, when applicable. |

For example, a TCP connection might be represented as:

```text
Local Endpoint:
192.168.1.10:51524

Remote Endpoint:
93.184.216.34:443

Protocol:
TCP
```

This represents a local application using port `51524` to communicate with a remote HTTPS service on port `443`.

#### Understanding Socket Address Families

Linux supports several socket address families.

The most commonly used network-related families include:

| Address Family | Description |
|---|---|
| `AF_INET` | IPv4 communication. |
| `AF_INET6` | IPv6 communication. |
| `AF_UNIX` | Local inter-process communication using Unix domain sockets. |
| `AF_NETLINK` | Communication between user-space processes and the Linux kernel. |
| `AF_PACKET` | Low-level packet communication at the network interface layer. |
| `AF_BLUETOOTH` | Bluetooth communication. |

The two most important families for traditional IP networking are `AF_INET` and `AF_INET6`.

#### Understanding Socket Types

Socket types define how data is exchanged between communicating endpoints.

**1. SOCK_STREAM**

`SOCK_STREAM` provides a reliable, connection-oriented byte stream.

It is commonly used with TCP.

Characteristics:

- Connection-oriented communication.
- Reliable, ordered data delivery.
- Error detection and retransmission handled by TCP.
- Data is delivered as a continuous byte stream.
- Connection establishment and termination are managed by TCP.

Common applications include:

- HTTP and HTTPS.
- SSH.
- SMTP.
- Database connections.
- Remote administration.

**2. SOCK_DGRAM**

`SOCK_DGRAM` provides datagram-based communication.

It is commonly used with UDP.

Characteristics:

- Connectionless communication at the transport layer.
- Independent message boundaries.
- No built-in guarantee of delivery.
- No built-in guarantee of packet ordering.
- Low protocol overhead compared with TCP.

Common applications include:

- DNS queries.
- DHCP.
- NTP.
- Voice and video communication.
- Real-time streaming.

**3. SOCK_RAW**

`SOCK_RAW` provides access to lower-level network protocols.

It can be used for:

- Network diagnostics.
- Custom protocol implementations.
- Packet inspection.
- Specialized networking applications.

Raw socket creation may require elevated privileges or specific Linux capabilities.

#### Understanding TCP and UDP Sockets

TCP and UDP use different communication models.

| Feature | TCP Socket | UDP Socket |
|---|---|---|
| Communication | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanism | No built-in delivery guarantee |
| Ordering | Maintains ordered byte stream | No built-in ordering |
| Retransmission | Supported by TCP | Not provided by UDP itself |
| Connection Handshake | Yes | No transport handshake |
| Data Format | Byte stream | Datagrams |
| Common Applications | SSH, HTTPS, SMTP | DNS, DHCP, NTP |

A TCP socket usually moves through different connection states.

A UDP socket does not use the TCP connection-state model.

Some UDP applications may use a connected UDP socket, but this does not create a TCP-style connection or guarantee reliable delivery.

#### Understanding TCP Socket States

TCP connections move through several states during their lifecycle.

Important TCP states include:

| State | Description |
|---|---|
| `LISTEN` | A server socket waits for incoming connections. |
| `SYN-SENT` | A connection request has been sent. |
| `SYN-RECV` | A connection request has been received and is awaiting completion. |
| `ESTABLISHED` | The connection is active and can exchange data. |
| `FIN-WAIT-1` | The local endpoint has started closing the connection. |
| `FIN-WAIT-2` | The local endpoint has received acknowledgment of its close request. |
| `CLOSE-WAIT` | The remote endpoint has requested connection termination. |
| `CLOSING` | Both endpoints are attempting to close simultaneously. |
| `LAST-ACK` | The endpoint is waiting for acknowledgment of its final close request. |
| `TIME-WAIT` | The endpoint waits before fully releasing connection state. |
| `CLOSED` | The connection is no longer active. |

These states help administrators investigate connection establishment and termination problems.

For example, a large number of connections in `TIME-WAIT` may occur on a busy server because TCP connections are frequently opened and closed.

A large number of `CLOSE-WAIT` connections may indicate that an application is not closing its sockets correctly after the remote endpoint terminates communication.

However, the meaning of a state count depends on the workload and application behavior.

#### Understanding Listening Sockets

A listening socket is a server-side socket waiting for incoming connection requests.

For example, an SSH server commonly listens on TCP port 22.

A web server may listen on:

- TCP port 80 for HTTP.
- TCP port 443 for HTTPS.

A database server may listen on a service-specific port.

Listening sockets are important because they identify which network services are accepting incoming communication.

A listening TCP socket does not represent an established client connection.

When a TCP client connects, the server normally creates or uses a separate connected socket to handle that connection.

#### Understanding Local and Remote Endpoints

A socket connection can be identified by its local and remote endpoints.

For a TCP connection, the combination of the following values identifies the connection:

- Source IP address.
- Source port.
- Destination IP address.
- Destination port.
- Transport protocol.

Example:

```text
TCP

192.168.1.10:51524
        |
        v
93.184.216.34:443
```

The local system uses a temporary source port to communicate with the remote HTTPS service.

A server can handle many simultaneous TCP connections on the same listening port because each established connection has its own local and remote endpoint combination.

#### Understanding Unix Domain Sockets

Not all sockets communicate over IP networks.

Unix domain sockets provide communication between processes on the same Linux system.

They are commonly used by:

- Databases.
- System services.
- Container runtimes.
- Application servers.
- Local management tools.

Unix domain sockets may use filesystem paths.

Example:

```text
/run/docker.sock
/run/systemd/private
/run/postgresql/.s.PGSQL.5432
```

These paths are examples and may differ between distributions or application configurations.

Inspect Unix domain sockets:

```bash
ss -x -a
```

Display listening Unix domain sockets:

```bash
ss -x -l
```

Display Unix domain socket information with process details:

```bash
sudo ss -x -ap
```

Unix domain sockets do not use TCP or UDP ports.

Their access is commonly controlled through filesystem permissions and, depending on the application, additional authentication mechanisms.

#### Understanding Socket Buffers

Sockets use buffers to temporarily store data during communication.

Important socket buffer concepts include:

- Send Buffer: Holds data waiting to be transmitted.
- Receive Buffer: Holds received data waiting for the application to read it.
- Buffer Size: Determines how much data can be queued.
- Queue Length: Indicates how much data is waiting to be processed.

Inspect socket statistics:

```bash
ss -m
```

The output may include:

- `skmem`: Socket memory information.
- `r`: Receive buffer memory.
- `rb`: Receive buffer limit.
- `t`: Transmit buffer memory.
- `tb`: Transmit buffer limit.
- `f`: Forward allocation.
- `w`: Write memory.
- `o`: Option memory.
- `bl`: Backlog memory.

Large queues may indicate that an application is not processing incoming or outgoing data quickly enough, although the exact interpretation depends on socket type and state.

#### Understanding Socket Backlogs

A listening TCP socket maintains queues related to incoming connection establishment.

These queues help the kernel manage connection requests before an application accepts them.

If an application cannot accept connections quickly enough, the system may experience:

- Connection delays.
- Failed connection attempts.
- Increased connection queue pressure.
- Application-level availability problems.

The configured backlog is influenced by application settings and kernel limits.

Useful commands for inspecting socket information include:

```bash
ss -ltn
```

```bash
ss -s
```

Kernel settings related to connection queues can be inspected with:

```bash
sysctl net.core.somaxconn
```

```bash
sysctl net.ipv4.tcp_max_syn_backlog
```

These values should not be changed without understanding the application's workload and the actual source of the problem.

#### Inspecting Socket Information with ss

Although `netstat` is useful for learning traditional network inspection, `ss` is the preferred modern tool on most Linux systems.

Display all TCP sockets:

```bash
ss -t -a
```

Display all UDP sockets:

```bash
ss -u -a
```

Display listening TCP sockets:

```bash
ss -t -l
```

Display listening UDP sockets:

```bash
ss -u -l
```

Display process information:

```bash
sudo ss -tulnp
```

Display socket statistics:

```bash
ss -s
```

The `ss` command will be explored further in the following examples.

### Working with netstat

`netstat` is a traditional Linux command-line utility used to display network connections, listening ports, routing tables, interface statistics, and protocol information.

It was historically part of the `net-tools` package.

Although `netstat` is still useful and widely documented, it has largely been superseded by modern tools such as `ss`, `ip`, and `nft`.

Understanding `netstat` remains valuable because it is frequently encountered in older systems, troubleshooting documentation, and administration environments.

#### Installing netstat

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install net-tools
```

On Fedora:

```bash
sudo dnf install net-tools
```

On Arch Linux:

```bash
sudo pacman -S net-tools
```

Verify the installation:

```bash
netstat --version
```

The package name and availability may differ between distributions.

#### Basic netstat Syntax

The general syntax is:

```bash
netstat [options]
```

The command supports several operating modes for displaying network information.

Its main capabilities include:

- Displaying active network connections.
- Listing listening sockets.
- Showing TCP and UDP connections.
- Displaying routing tables.
- Showing network interface statistics.
- Displaying protocol statistics.
- Identifying network services and associated processes.

#### Displaying All Network Connections

Use the `-a` option to display all sockets, including listening and non-listening sockets.

```bash
netstat -a
```

This command can display both TCP and UDP socket information.

For TCP and UDP separately:

```bash
netstat -at
```

```bash
netstat -au
```

The output includes information about local addresses, remote addresses, socket states, and other protocol-specific fields.

#### Displaying TCP Connections

Use the `-t` option to display TCP sockets.

```bash
netstat -t
```

Display all TCP sockets:

```bash
netstat -at
```

Display only established TCP connections:

```bash
netstat -at | grep ESTABLISHED
```

This can help identify currently established TCP connections.

However, filtering text output with `grep` is less reliable than using the socket-state filters provided by `ss`.

#### Displaying UDP Connections

Use the `-u` option to display UDP sockets.

```bash
netstat -u
```

Display all UDP sockets:

```bash
netstat -au
```

UDP is connectionless at the transport layer, so UDP sockets generally do not have TCP states such as `ESTABLISHED` or `LISTEN`.

The output may display UDP endpoints without a remote address.

#### Displaying Listening Ports

Use the `-l` option to display listening sockets.

```bash
netstat -l
```

Display listening TCP sockets:

```bash
netstat -lt
```

Display listening UDP sockets:

```bash
netstat -lu
```

Display all listening TCP and UDP sockets:

```bash
netstat -tul
```

This is useful when checking whether a service has opened the expected listening socket.

#### Displaying Numeric Addresses and Ports

By default, `netstat` may attempt to resolve IP addresses into hostnames and port numbers into service names.

The `-n` option disables these lookups.

```bash
netstat -n
```

Display numeric TCP and UDP sockets:

```bash
netstat -tun
```

Display listening sockets with numeric addresses:

```bash
netstat -tuln
```

Numeric output is often faster and easier to analyze during troubleshooting.

For example, it displays port `443` instead of resolving it to a service name such as `https`.

#### Displaying Process Information

The `-p` option attempts to display the process ID and process name associated with a socket.

```bash
sudo netstat -tulnp
```

Example output:

```text
Proto Recv-Q Send-Q Local Address       Foreign Address     State       PID/Program name
tcp        0      0 0.0.0.0:22          0.0.0.0:*           LISTEN      812/sshd
tcp        0      0 127.0.0.1:5432      0.0.0.0:*           LISTEN      930/postgres
tcp        0      0 0.0.0.0:80          0.0.0.0:*           LISTEN      1050/nginx
```

This example shows:

- SSH listening on port 22.
- PostgreSQL listening on local port 5432.
- Nginx listening on port 80.

Process information may be incomplete without sufficient privileges.

#### Understanding netstat Output

The meaning of output columns depends on the operating mode.

For TCP sockets, common columns include:

| Column | Description |
|---|---|
| `Proto` | Transport protocol. |
| `Recv-Q` | Data received but not yet consumed by the application, or queued connection requests for a listening socket. |
| `Send-Q` | Data queued for transmission or, for a listening socket, the configured or reported connection backlog information. |
| `Local Address` | Local IP address and port. |
| `Foreign Address` | Remote IP address and port. |
| `State` | TCP connection state. |
| `PID/Program name` | Process identifier and application name, when available. |

The interpretation of `Recv-Q` and `Send-Q` differs between listening and established sockets.

For established TCP sockets, these fields describe queued data.

For listening sockets, they describe connection queue information rather than ordinary application data buffers.

#### Displaying Established Connections

Use:

```bash
netstat -ant | grep ESTABLISHED
```

This displays established TCP connections using numeric addresses.

Example:

```text
tcp  0  0 192.168.1.10:22     192.168.1.50:52340  ESTABLISHED
tcp  0  0 192.168.1.10:443    192.168.1.60:49122  ESTABLISHED
```

This indicates that the local system has two established TCP connections.

One is associated with SSH and the other with HTTPS.

#### Displaying Network Routing Information

The `-r` option displays the kernel routing table.

```bash
netstat -r
```

Display numeric routing information:

```bash
netstat -rn
```

Example:

```text
Kernel IP routing table
Destination     Gateway         Genmask         Flags  Iface
default         192.168.1.1     0.0.0.0         UG     eth0
192.168.1.0     0.0.0.0         255.255.255.0   U      eth0
```

Important fields:

| Field | Description |
|---|---|
| `Destination` | Destination network or host. |
| `Gateway` | Next-hop gateway. |
| `Genmask` | Network mask. |
| `Flags` | Route properties. |
| `Iface` | Network interface used for the route. |

Although `netstat -rn` remains useful, modern Linux systems generally use:

```bash
ip route
```

#### Displaying Interface Statistics

Use the `-i` option to display network interface statistics.

```bash
netstat -i
```

Display extended interface information:

```bash
netstat -ie
```

The output may include:

- Interface name.
- MTU.
- RX packets.
- RX errors.
- RX drops.
- TX packets.
- TX errors.
- TX drops.
- Collision counts, where applicable.

These statistics can help identify interface-level problems.

Modern alternative:

```bash
ip -s link
```

#### Displaying Protocol Statistics

Use the `-s` option to display protocol statistics.

```bash
netstat -s
```

The output may include information about:

- IP packets.
- TCP segments.
- UDP datagrams.
- ICMP messages.
- Retransmissions.
- Receive errors.
- Packet discards.
- Protocol-specific counters.

To display a specific protocol's statistics, some implementations support options such as:

```bash
netstat -st
```

```bash
netstat -su
```

The exact supported options can vary by implementation.

#### Displaying IPv4 and IPv6 Connections

Display IPv4 connections:

```bash
netstat -4 -tuln
```

Display IPv6 connections:

```bash
netstat -6 -tuln
```

This is useful when investigating services that behave differently over IPv4 and IPv6.

For example, a service may listen on an IPv4 address but not on the expected IPv6 address.

#### Filtering netstat Output

`netstat` does not provide the same expressive filtering capabilities as `ss`, but its output can be filtered using standard text-processing tools.

Display established connections:

```bash
netstat -ant | grep ESTABLISHED
```

Find a particular port:

```bash
netstat -tuln | grep ':22'
```

Display TCP listening ports:

```bash
netstat -lnt
```

Display the number of established TCP connections:

```bash
netstat -ant | grep -c ESTABLISHED
```

For scripts, be aware that text matching can produce false matches. For example, searching for `:22` may also match a different port ending in `22`.

When accurate structured filtering is important, prefer `ss`.

#### Comparing netstat and ss

`ss` is the modern socket inspection utility included in the `iproute2` toolset.

It provides similar functionality while offering more flexible filtering and efficient access to kernel socket information.

| Feature | netstat | ss |
|---|---|---|
| Active Connections | Yes | Yes |
| Listening Ports | Yes | Yes |
| TCP and UDP | Yes | Yes |
| Process Information | Yes | Yes |
| Routing Table | Yes | No, use `ip route` |
| Interface Statistics | Yes | No, use `ip -s link` |
| Protocol Statistics | Yes | Yes, with socket-related statistics |
| Advanced Filtering | Limited | Extensive |
| Modern Linux Recommendation | Legacy compatibility | Preferred |

Examples of modern alternatives:

```bash
netstat -tuln
```

Equivalent:

```bash
ss -tuln
```

```bash
netstat -ant
```

Equivalent:

```bash
ss -ant
```

```bash
netstat -rn
```

Modern alternative:

```bash
ip route
```

```bash
netstat -i
```

Modern alternative:

```bash
ip -s link
```

#### Important Limitations of netstat

Administrators should understand several limitations:

- `netstat` belongs to the legacy `net-tools` package.
- It may not be installed by default.
- Some displayed information may be less detailed than modern alternatives.
- Process information may require root privileges.
- Text-based filtering can produce inaccurate matches.
- It is not the preferred tool for advanced socket filtering.
- Its behavior and output may differ across implementations.

For modern Linux administration, prefer `ss`, `ip`, and other `iproute2` utilities while remaining familiar with `netstat`.

### Inspecting Listening Ports and Connections

Inspecting listening ports and active connections is an important security and troubleshooting task.

It allows administrators to identify which applications accept incoming connections, determine which remote systems communicate with the server, and detect unexpected network activity.

A listening port is not necessarily exposed to the entire network. Its accessibility depends on the address to which the application binds, routing, and firewall rules.

#### Understanding Listening Ports

A listening port is a local network endpoint waiting for incoming connection requests.

For example, an SSH server may listen on TCP port 22.

A web server may listen on TCP port 80 or 443.

A DNS server may accept queries on UDP port 53 and, depending on its configuration, TCP port 53.

Some commonly used ports include:

| Port | Protocol | Common Service |
|---|---|---|
| 20 | TCP | FTP Data |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67 | UDP | DHCP Server |
| 68 | UDP | DHCP Client |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | Common Alternate HTTP Port |

This table describes common conventions, not mandatory assignments. Services can be configured to use different ports.

#### Understanding Listening Addresses

A service can listen on different types of addresses.

**1. Loopback Address**

Example:

```text
127.0.0.1:5432
```

This means the service accepts connections through the local IPv4 loopback interface.

Other network systems cannot directly connect to this IPv4 loopback address.

**2. All IPv4 Interfaces**

Example:

```text
0.0.0.0:8080
```

This indicates that the service is bound to all local IPv4 interfaces.

Whether remote systems can connect also depends on routing and firewall configuration.

**3. Specific IPv4 Address**

Example:

```text
192.168.1.10:22
```

The service is bound to that specific local IPv4 address.

**4. All IPv6 Interfaces**

Example:

```text
[::]:443
```

This indicates a wildcard IPv6 listening address.

Depending on the application's configuration and the system's IPv6 socket settings, an IPv6 wildcard socket may also accept IPv4-mapped connections.

Do not assume that `[::]` always means IPv4 is also covered. Verify actual behavior.

**5. Specific IPv6 Address**

Example:

```text
[2001:db8::10]:443
```

The service is bound to a specific IPv6 address.

#### Listing All Listening TCP and UDP Ports

Using `ss`:

```bash
sudo ss -tulnp
```

Options:

| Option | Description |
|---|---|
| `-t` | Display TCP sockets. |
| `-u` | Display UDP sockets. |
| `-l` | Display listening sockets. |
| `-n` | Display numeric addresses and ports. |
| `-p` | Display associated processes when permitted. |

Using `netstat`:

```bash
sudo netstat -tulnp
```

Both commands are useful for identifying services that have opened network sockets.

Note that UDP sockets are connectionless and are not in a TCP `LISTEN` state. They may still appear in a listening-oriented UDP socket listing because they are bound and available to receive datagrams.

#### Inspecting a Specific Port

Use `ss` to inspect a specific local port.

Example for SSH:

```bash
sudo ss -ltnp 'sport = :22'
```

Example for HTTPS:

```bash
sudo ss -ltnp 'sport = :443'
```

Example for a database:

```bash
sudo ss -ltnp 'sport = :5432'
```

These commands display TCP listening sockets associated with the selected local port.

For UDP:

```bash
sudo ss -lunp 'sport = :53'
```

The `sport` filter refers to the source or local port in the displayed socket context.

#### Finding Which Process Uses a Port

Use `ss`:

```bash
sudo ss -ltnp
```

Example:

```text
State   Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
LISTEN  0      4096   0.0.0.0:22         0.0.0.0:*         users:(("sshd",pid=812,fd=3))
```

This indicates that the `sshd` process is listening on TCP port 22.

You can also use `lsof`.

Install it if necessary:

```bash
sudo apt install lsof
```

List processes using TCP port 22:

```bash
sudo lsof -iTCP:22 -sTCP:LISTEN
```

List processes using port 443:

```bash
sudo lsof -i :443
```

List all network connections:

```bash
sudo lsof -i -n -P
```

The options mean:

- `-i`: Select network files and sockets.
- `-n`: Disable hostname resolution.
- `-P`: Display numeric port numbers.
- `-sTCP:LISTEN`: Select TCP listening sockets.

Another useful tool is `fuser`.

Find processes using TCP port 8080:

```bash
sudo fuser -v 8080/tcp
```

Find processes using UDP port 53:

```bash
sudo fuser -v 53/udp
```

These tools are particularly useful when an application cannot start because a required port is already in use.

#### Understanding Port Conflicts

A port conflict occurs when an application attempts to bind to an address and port combination that is already occupied by another socket in an incompatible way.

For example, if a web server is already listening on TCP port 8080, another application may fail when trying to bind to the same local address and port.

A common error is:

```text
Address already in use
```

Investigate the port:

```bash
sudo ss -ltnp 'sport = :8080'
```

Identify the process:

```bash
sudo lsof -iTCP:8080 -sTCP:LISTEN
```

Inspect the process:

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

Do not terminate the process until you understand which application it belongs to and whether stopping it is safe.

#### Inspecting Established TCP Connections

Established connections represent active TCP communication between local and remote endpoints.

Display established connections:

```bash
ss -tn state established
```

Display process information:

```bash
sudo ss -tnp state established
```

Using `netstat`:

```bash
netstat -ant | grep ESTABLISHED
```

These commands help identify active remote sessions and application communication.

#### Inspecting Connections to a Specific Remote Address

Use `ss` filters to inspect connections involving a remote address.

Example:

```bash
ss -tn dst 192.168.1.50
```

Inspect connections involving a specific remote port:

```bash
ss -tn dport = :443
```

Inspect connections involving a specific local port:

```bash
ss -tn sport = :22
```

These filters are useful when investigating communication with a specific server or service.

#### Understanding Connection States During Troubleshooting

Certain TCP states can provide useful clues.

**LISTEN**

The application is waiting for incoming connections.

If a service should be listening but no socket appears, investigate whether the service started correctly and whether it is bound to the expected address.

**ESTABLISHED**

A TCP connection is active.

This indicates that the TCP connection was established, but it does not guarantee that the application is responding correctly.

**SYN-SENT**

The local system has sent a connection request and is waiting for a response.

A large number of `SYN-SENT` connections may indicate unreachable destinations, filtering, or connection-establishment problems.

**SYN-RECV**

The system has received a connection request and is waiting for the final handshake acknowledgment.

A high number of these sockets may occur during heavy connection traffic or SYN flood conditions.

**CLOSE-WAIT**

The remote endpoint has closed its side of the connection, but the local application has not yet closed its socket.

A large and growing number may indicate an application resource-management problem.

**TIME-WAIT**

The connection has entered a state that helps ensure delayed packets do not interfere with future connections.

A high number of `TIME-WAIT` sockets can be normal on busy servers.

#### Inspecting Connection Information with ss

Display all TCP connections:

```bash
ss -at
```

Display all UDP sockets:

```bash
ss -au
```

Display all listening TCP sockets:

```bash
ss -lt
```

Display all listening TCP and UDP sockets:

```bash
ss -tuln
```

Display connections with process information:

```bash
sudo ss -tunap
```

Display connections with extended TCP information:

```bash
ss -ti
```

Display socket memory information:

```bash
ss -m
```

Display summary statistics:

```bash
ss -s
```

#### Inspecting Established SSH Connections

To investigate active SSH sessions, inspect TCP connections involving local port 22.

```bash
sudo ss -tnp 'sport = :22'
```

This displays TCP connections where the local port is 22.

On a server, these connections may represent active SSH sessions.

You can also inspect logged-in users:

```bash
who
```

```bash
w
```

These commands provide user-session information, while `ss` provides network socket information.

The two types of information complement each other.

#### Inspecting Network Connections with lsof

The `lsof` utility lists open files, including network sockets.

List all TCP connections:

```bash
sudo lsof -iTCP
```

List all UDP sockets:

```bash
sudo lsof -iUDP
```

Display established TCP connections:

```bash
sudo lsof -iTCP -sTCP:ESTABLISHED
```

Display listening TCP sockets:

```bash
sudo lsof -iTCP -sTCP:LISTEN
```

Find connections associated with a specific process:

```bash
sudo lsof -p 812 -i
```

Replace `812` with the actual process ID.

#### Inspecting Connections with fuser

The `fuser` command identifies processes accessing specified files or sockets.

Example:

```bash
sudo fuser -v 22/tcp
```

Display processes using port 8080:

```bash
sudo fuser -v 8080/tcp
```

The `-v` option displays detailed information.

Be careful with the `-k` option:

```bash
sudo fuser -k 8080/tcp
```

This sends a signal to processes using the specified resource.

It can terminate applications and interrupt active connections. Do not use it without identifying the target processes and understanding the consequences.

#### Investigating Unexpected Listening Ports

Unexpected listening ports may indicate:

- An application configured incorrectly.
- A development service left running.
- An unnecessary service.
- A misconfigured database.
- An unauthorized application.
- A compromised system.

Begin by listing listening sockets:

```bash
sudo ss -tulnp
```

Identify the associated process:

```bash
ps -fp PID
```

Inspect the executable path:

```bash
sudo readlink -f /proc/PID/exe
```

Inspect the process command line:

```bash
sudo tr '\0' ' ' < /proc/PID/cmdline
```

Replace `PID` with the actual process identifier.

Then investigate the application's configuration, service unit, logs, and network exposure.

A listening port is not automatically a security vulnerability. Its risk depends on the service, binding address, authentication, firewall rules, and intended use.

### Analyzing Network Statistics

Network statistics provide information about network activity, protocol behavior, packet transmission, errors, and socket usage.

Linux exposes networking statistics through kernel interfaces and diagnostic utilities.

Analyzing these statistics helps administrators identify:

- Packet transmission failures.
- Receive and transmit errors.
- Interface drops.
- TCP retransmissions.
- Connection-state problems.
- UDP receive errors.
- High network activity.
- Socket resource pressure.
- Possible network congestion.

Statistics are particularly valuable when investigating problems that are intermittent or difficult to reproduce.

#### Understanding Network Statistics

Network statistics can be grouped into several categories.

**1. Interface Statistics**

Describe traffic and errors at the network interface level.

Examples:

- RX packets.
- TX packets.
- RX bytes.
- TX bytes.
- RX errors.
- TX errors.
- RX drops.
- TX drops.

**2. Protocol Statistics**

Describe the behavior of protocols such as:

- IP.
- TCP.
- UDP.
- ICMP.
- ICMPv6.

**3. Socket Statistics**

Describe active sockets, connection states, memory usage, and socket queues.

**4. Routing Statistics**

Provide information about routes, forwarding behavior, and network path selection.

**5. Performance Statistics**

Describe throughput, retransmissions, latency, and other performance indicators.

These categories should be analyzed together when investigating complex network problems.

#### Monitoring Interface Statistics with ip

The `ip` command is part of the `iproute2` package.

Display interface statistics:

```bash
ip -s link
```

Display detailed statistics:

```bash
ip -s -s link
```

Example:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    RX:  bytes  packets errors dropped missed mcast
    123456789  100000      2      10      0   1500
    TX:  bytes  packets errors dropped carrier collsns
    987654321   90000      1       3       0       0
```

Important fields:

| Field | Description |
|---|---|
| RX bytes | Total received data. |
| RX packets | Number of received packets. |
| RX errors | Receive errors reported by the interface. |
| RX dropped | Received packets dropped by the interface or driver. |
| RX missed | Packets missed by the device, when reported. |
| TX bytes | Total transmitted data. |
| TX packets | Number of transmitted packets. |
| TX errors | Transmission errors. |
| TX dropped | Transmitted packets dropped. |
| Carrier | Carrier-related transmission errors. |
| Collisions | Ethernet collision statistics, where applicable. |

The exact fields depend on the driver and network interface.

A nonzero counter is not automatically a problem. Some counters are cumulative and may reflect historical events.

The important factor is whether error and drop counters continue increasing during the period when problems occur.

#### Monitoring Interface Statistics with netstat

Display interface statistics:

```bash
netstat -i
```

Display extended information:

```bash
netstat -ie
```

These commands show interface-level packet and error counters.

For modern Linux systems, `ip -s link` is generally preferred.

#### Monitoring Socket Statistics with ss

Display a summary of socket usage:

```bash
ss -s
```

Example:

```text
Total: 150
TCP:   35 (estab 12, closed 5, orphaned 0, timewait 8)

Transport Total IPv4 IPv6
TCP       35    20   15
UDP       18    10    8
```

The exact output depends on the system.

Socket statistics can help identify:

- Number of TCP sockets.
- Established connections.
- Time-wait sockets.
- UDP sockets.
- Other socket families.
- Resource usage patterns.

Inspect individual TCP sockets:

```bash
ss -ti
```

This may display extended TCP information, including congestion-control details, retransmission-related information, RTT estimates, and other kernel TCP metrics.

The fields depend on kernel version and socket state.

#### Monitoring Protocol Statistics with netstat

Use the `-s` option to display protocol statistics.

```bash
netstat -s
```

The output is typically organized by protocol.

Examples of TCP-related information include:

- Active connection openings.
- Passive connection openings.
- Failed connection attempts.
- Connection resets.
- Segments received.
- Segments sent.
- Retransmitted segments.

UDP-related information may include:

- Datagrams received.
- Datagrams sent.
- Receive buffer errors.
- Incomplete datagrams.
- Port unreachable responses.

IP-related information may include:

- Packets received.
- Packets forwarded.
- Packets discarded.
- Fragmentation statistics.
- Routing-related information.

These counters help administrators identify abnormal network behavior.

#### Monitoring Protocol Statistics with nstat

`nstat` is another utility provided by the `iproute2` toolset.

It displays kernel network statistics.

Display available statistics:

```bash
nstat
```

Display statistics without historical rate calculation:

```bash
nstat -az
```

Display a selected statistic:

```bash
nstat | grep TcpRetransSegs
```

The output may include counters such as:

| Counter | Description |
|---|---|
| `IpInReceives` | Total IP packets received. |
| `IpInDiscards` | Received IP packets discarded. |
| `IpOutRequests` | IP packets requested for transmission. |
| `TcpActiveOpens` | Active TCP connection attempts. |
| `TcpPassiveOpens` | Passive TCP connection openings. |
| `TcpAttemptFails` | Failed TCP connection attempts. |
| `TcpEstabResets` | Established TCP connections reset. |
| `TcpRetransSegs` | TCP segments retransmitted. |
| `UdpInDatagrams` | UDP datagrams received. |
| `UdpNoPorts` | UDP datagrams received for unavailable ports. |
| `UdpInErrors` | UDP receive errors. |

Counter availability and names depend on the kernel and protocol implementation.

#### Understanding TCP Retransmissions

TCP retransmission occurs when transmitted data is not acknowledged within the expected time or when other recovery mechanisms determine that data must be sent again.

Retransmissions can happen because of:

- Packet loss.
- Network congestion.
- Unstable wireless connections.
- Transmission errors.
- Network path problems.
- Delayed acknowledgments or other transport behavior.

Inspect TCP retransmission statistics:

```bash
nstat | grep TcpRetransSegs
```

Inspect TCP connection details:

```bash
ss -ti
```

A high retransmission count can indicate network problems, but it must be interpreted in context.

Since many network counters are cumulative, compare their values over time rather than relying on a single absolute number.

#### Understanding UDP Errors

UDP applications may experience communication problems when datagrams are lost or cannot be delivered to an appropriate socket.

Relevant UDP statistics include:

- Received datagrams.
- Sent datagrams.
- Receive buffer errors.
- No-port errors.
- Other input errors.

Inspect UDP statistics:

```bash
netstat -su
```

Or:

```bash
nstat | grep '^Udp'
```

A high number of UDP no-port errors may indicate that datagrams are reaching a system without a matching listening socket.

This may be normal in some environments, but unexpected increases should be investigated.

#### Monitoring Network Statistics with /proc

Linux exposes many kernel networking counters through the `/proc` filesystem.

Important files include:

| File | Description |
|---|---|
| `/proc/net/dev` | Network interface statistics. |
| `/proc/net/snmp` | IP, TCP, UDP, and ICMP statistics. |
| `/proc/net/netstat` | Extended networking statistics. |
| `/proc/net/sockstat` | Socket resource statistics. |
| `/proc/net/route` | IPv4 routing information. |
| `/proc/net/arp` | IPv4 neighbor information on systems exposing this interface. |
| `/proc/net/tcp` | TCP socket information in a kernel-specific representation. |
| `/proc/net/udp` | UDP socket information in a kernel-specific representation. |

View interface statistics:

```bash
cat /proc/net/dev
```

View protocol statistics:

```bash
cat /proc/net/snmp
```

View extended statistics:

```bash
cat /proc/net/netstat
```

View socket resource statistics:

```bash
cat /proc/net/sockstat
```

These files are useful for understanding the kernel's networking counters.

For routine administration, prefer tools such as `ip`, `ss`, and `nstat` because they provide more convenient and readable output.

#### Monitoring Network Activity Over Time

A single statistics snapshot is often insufficient.

Repeated measurements help determine whether counters are increasing and whether network activity changes during a problem.

Use `watch`:

```bash
watch -n 2 'ip -s link'
```

This refreshes interface statistics every two seconds.

Monitor socket statistics:

```bash
watch -n 2 'ss -s'
```

Monitor TCP statistics:

```bash
watch -n 2 'nstat'
```

The `watch` command is useful for observing changes without repeatedly executing commands manually.

#### Calculating Network Throughput from Interface Counters

Network throughput represents the amount of data transferred over time.

It can be estimated by comparing byte counters at two different moments.

The basic formula is:

\[
\text{Throughput (bits/s)} =
\frac{\text{Bytes Received During Interval} \times 8}
{\text{Time in Seconds}}
\]

For example:

- Initial RX bytes: 1,000,000,000
- Final RX bytes: 1,250,000,000
- Measurement interval: 10 seconds

\[
\frac{(1,250,000,000-1,000,000,000)\times8}{10}
=200,000,000 \text{ bits/s}
\]

The estimated receive throughput is 200 Mbps.

This is an approximation based on interface byte counters. It may not equal application-level throughput because of protocol overhead, retransmissions, and differences in what the counters include.

#### Monitoring Network Traffic with sar

The `sar` utility is part of the `sysstat` package.

It provides historical and real-time system performance information, including network interface activity.

Install it on Debian and Ubuntu:

```bash
sudo apt install sysstat
```

On Fedora:

```bash
sudo dnf install sysstat
```

Display network interface statistics:

```bash
sar -n DEV 1 5
```

This reports network activity every second for five intervals.

Display interface errors:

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

Available metrics depend on the installed sysstat version.

Historical data may require system activity collection to be enabled and configured.

#### Understanding Network Statistics with ethtool

`ethtool` provides information about Ethernet devices and their driver-level statistics.

Inspect interface information:

```bash
sudo ethtool eth0
```

Display driver-specific statistics:

```bash
sudo ethtool -S eth0
```

The output may include:

- RX errors.
- TX errors.
- CRC errors.
- Dropped packets.
- Queue statistics.
- Driver-specific counters.

These statistics are especially useful when investigating physical interface problems.

The exact counters depend on the network adapter and its driver.

#### Identifying Common Network Problems from Statistics

**1. Increasing RX Errors**

Possible causes:

- Physical cable problems.
- Network adapter problems.
- Driver issues.
- Link-layer errors.

Useful commands:

```bash
ip -s link
```

```bash
sudo ethtool -S eth0
```

**2. Increasing RX or TX Drops**

Possible causes:

- Queue congestion.
- Buffer exhaustion.
- Resource pressure.
- Driver or interface limitations.

Useful commands:

```bash
ip -s link
```

```bash
ss -m
```

**3. Increasing TCP Retransmissions**

Possible causes:

- Packet loss.
- Network congestion.
- Unstable links.
- Routing problems.

Useful commands:

```bash
nstat | grep TcpRetransSegs
```

```bash
ss -ti
```

**4. Large Numbers of CLOSE-WAIT Connections**

Possible causes:

- Applications not closing sockets correctly.
- Connection-handling problems.
- Resource-management issues.

Useful commands:

```bash
ss -tan state close-wait
```

**5. Large Numbers of SYN-RECV Connections**

Possible causes:

- High incoming connection rates.
- Slow application acceptance.
- Connection queue pressure.
- Potential SYN flood activity.

Useful commands:

```bash
ss -tan state syn-recv
```

**6. Unexpected UDP No-Port Errors**

Possible causes:

- Applications sending to unavailable services.
- Incorrect destination ports.
- Misconfigured network applications.

Useful commands:

```bash
netstat -su
```

```bash
nstat | grep UdpNoPorts
```

These indicators identify areas for investigation, not definitive root causes.

#### Building a Simple Network Statistics Report

The following Bash script collects basic network information.

```bash
#!/usr/bin/env bash

set -u

interface="${1:-eth0}"

printf '%s\n' "================================"
printf '%s\n' " Linux Network Statistics Report"
printf '%s\n' "================================"

printf '\nDate: '
date

printf '\nHostname: '
hostname

printf '\nInterface: %s\n' "$interface"

printf '\n--- Interface Information ---\n'
ip -s link show dev "$interface" || {
    printf 'Interface not found: %s\n' "$interface" >&2
    exit 1
}

printf '\n--- IP Address Information ---\n'
ip addr show dev "$interface"

printf '\n--- Routing Information ---\n'
ip route

printf '\n--- Socket Summary ---\n'
ss -s

printf '\n--- Listening TCP and UDP Ports ---\n'
sudo ss -tulnp

printf '\n--- TCP Statistics ---\n'
nstat | grep '^Tcp' || true

printf '\n--- UDP Statistics ---\n'
nstat | grep '^Udp' || true

printf '\n================================\n'
printf '%s\n' "Report completed."
printf '%s\n' "================================"
```

Save the script as:

```text
network-report.sh
```

Make it executable:

```bash
chmod +x network-report.sh
```

Run it:

```bash
./network-report.sh eth0
```

Replace `eth0` with the actual interface name on your system.

This example assumes the required utilities are installed. Some commands may require elevated privileges to display complete process information.

#### Best Practices for Analyzing Network Statistics

1. Collect baseline statistics before investigating a problem.
2. Compare counters over time instead of relying on a single snapshot.
3. Monitor both receive and transmit errors.
4. Investigate increasing packet-drop counters.
5. Review TCP retransmissions when diagnosing performance issues.
6. Inspect socket states when applications experience connection problems.
7. Use `ss` for modern socket inspection.
8. Use `ip -s link` for interface-level statistics.
9. Use `nstat` and `netstat -s` for protocol counters.
10. Use `ethtool -S` when investigating driver and hardware statistics.
11. Use `sar` for periodic and historical performance monitoring.
12. Consider normal workload patterns before identifying an abnormal condition.
13. Avoid terminating processes solely because they own a listening port.
14. Protect network reports because they may expose internal addresses and service information.
15. Combine statistics with packet captures and application logs when necessary.

---


## Network Packet Analysis

Network Packet Analysis is an essential technique in Linux network administration, cybersecurity, and troubleshooting. It involves capturing, inspecting, and analyzing network packets to understand how devices communicate and how data moves across a network.

Every network communication consists of packets that contain protocol information, addressing details, control information, and sometimes application data.

By analyzing these packets, administrators can investigate communication failures, identify suspicious network activity, troubleshoot protocol problems, and understand application behavior.

Linux provides several tools for packet analysis, including:

- `tcpdump`: A command-line packet capture and analysis utility.
- `Wireshark`: A graphical network protocol analyzer.
- `tshark`: The command-line version of Wireshark's analysis engine.
- `dumpcap`: A packet capture utility used by Wireshark and available independently.
- `tcpflow`: A tool for reconstructing TCP streams.
- `ngrep`: A network packet inspection utility with pattern-matching capabilities.

Packet analysis is useful for:

- Troubleshooting network connectivity.
- Investigating DNS resolution failures.
- Inspecting TCP connection establishment.
- Identifying retransmissions and packet loss symptoms.
- Analyzing HTTP and TLS communication metadata.
- Investigating suspicious network traffic.
- Understanding application communication.
- Verifying firewall and routing behavior.
- Detecting unexpected protocols and services.

### Understanding Packet Analysis

Packet analysis is the process of examining network packets to understand communication between devices and applications.

When information travels across a network, it is divided into smaller units and transmitted according to different networking protocols.

A packet capture allows administrators to observe this communication and inspect the information contained in individual packets.

#### Understanding Network Packets

A network packet contains multiple fields that describe how data should be transmitted and processed.

The exact structure depends on the protocol being used.

For example, an Ethernet frame carrying an IPv4 packet containing a TCP segment may have the following structure:

```text
+------------------------------+
|       Ethernet Header        |
+------------------------------+
|          IP Header           |
+------------------------------+
|         TCP Header           |
+------------------------------+
|       Application Data       |
+------------------------------+
|       Ethernet FCS           |
+------------------------------+
```

Each layer adds information required for communication.

**Ethernet Header**

Contains information such as:

- Source MAC address.
- Destination MAC address.
- EtherType.

**IP Header**

Contains information such as:

- Source IP address.
- Destination IP address.
- TTL or Hop Limit.
- Protocol identifier.
- Packet length.
- Fragmentation-related fields, where applicable.

**TCP Header**

Contains information such as:

- Source port.
- Destination port.
- Sequence number.
- Acknowledgment number.
- TCP flags.
- Window size.
- Checksum.

**Application Data**

Contains the information exchanged by the application.

Examples include:

- HTTP requests.
- DNS queries.
- SSH protocol data.
- SMTP messages.
- Other application-specific content.

The Ethernet Frame Check Sequence (FCS) is normally used for error detection at the Ethernet layer. Network interface hardware commonly removes it before packet capture, so it may not appear in captured traffic.

#### Understanding Packet Encapsulation

Network communication uses encapsulation.

When an application sends data, each networking layer adds its own protocol information.

For example:

1. An application generates data.
2. The transport layer adds a TCP or UDP header.
3. The network layer adds an IP header.
4. The data-link layer adds an Ethernet header.
5. The resulting frame is transmitted through the network interface.

The receiving system performs the reverse operation through decapsulation.

```text
Application Data
       |
       v
TCP / UDP Segment
       |
       v
IP Packet
       |
       v
Ethernet Frame
       |
       v
Network Transmission
```

Packet analysis allows administrators to inspect these different layers.

#### Understanding Packet Capture

Packet capture is the process of collecting network packets from a network interface or another supported capture source.

A capture utility observes packets and stores selected information for later analysis.

Packet capture can be performed on:

- Ethernet interfaces.
- Wireless interfaces.
- Loopback interfaces.
- Virtual network interfaces.
- Bridge interfaces.
- VPN interfaces.
- Container network interfaces.

Examples of Linux network interfaces:

```bash
ip link show
```

Example output:

```text
lo
eth0
wlan0
docker0
```

The actual interface names depend on the system.

To capture traffic, an administrator generally needs sufficient permissions to access the selected interface.

On Linux, packet capture often requires root privileges or an appropriate capability such as `CAP_NET_RAW`.

#### Understanding Packet Capture Modes

There are different ways to capture network traffic.

**1. Live Packet Capture**

Packets are displayed as they are observed.

Example:

```bash
sudo tcpdump -i eth0
```

**2. File-Based Packet Capture**

Packets are saved to a file for later inspection.

Example:

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

**3. Filtered Packet Capture**

Only packets matching specified conditions are captured.

Example:

```bash
sudo tcpdump -i eth0 port 53
```

**4. Offline Packet Analysis**

Previously captured files are opened and inspected without capturing new traffic.

Example:

```bash
tcpdump -r capture.pcap
```

These approaches allow administrators to investigate both real-time and historical network activity.

#### Understanding Packet Capture Formats

Packet capture utilities commonly use the PCAP and PCAPNG formats.

| Format | Description |
|---|---|
| PCAP | Traditional packet capture file format. |
| PCAPNG | Packet Capture Next Generation format with support for additional metadata and multiple interfaces. |

Common file extensions include:

```text
capture.pcap
capture.pcapng
network-traffic.pcap
```

PCAP files are widely supported by packet analysis tools.

PCAPNG can preserve additional information such as interface descriptions, capture statistics, and other metadata.

The exact metadata depends on the capture tool and file contents.

#### Understanding Packet Capture Filters

Packet capture filters allow administrators to select specific traffic.

For example, instead of capturing all network traffic, an administrator may capture only:

- Traffic involving a particular IP address.
- TCP connections.
- UDP packets.
- DNS requests.
- HTTP traffic.
- Packets using a specific port.
- ICMP messages.

Filtering reduces the amount of captured data and makes analysis easier.

Two important filter types are:

**Capture Filters**

Applied before or during packet capture to determine which packets are collected.

Commonly based on Berkeley Packet Filter (BPF) syntax.

**Display Filters**

Applied after packets have been captured to control which packets are displayed.

Wireshark uses its own display-filter syntax, which differs from BPF capture filters.

This distinction is important because the two filter languages are not interchangeable.

#### Understanding Packet Analysis at Different Network Layers

Packet analysis can investigate different layers of network communication.

| Layer | Information to Analyze | Common Protocols |
|---|---|---|
| Application | Application requests and responses | HTTP, DNS, SSH, SMTP |
| Transport | Ports, connection states, retransmissions | TCP, UDP |
| Network | IP addresses, TTL, routing-related information | IPv4, IPv6, ICMP |
| Data Link | MAC addresses and frame information | Ethernet, ARP |
| Physical | Signal and hardware-related problems | Ethernet PHY, Wi-Fi radio |

Packet captures provide different levels of visibility depending on the capture point and available protocol information.

For example, capturing traffic on a server's Ethernet interface may show Ethernet, IP, TCP, and application-layer information.

However, encrypted application data may not be readable without appropriate decryption material.

#### Understanding Promiscuous Mode

Promiscuous mode allows a network interface to pass frames to the packet capture process even when their destination MAC address does not match the interface's own address.

This can be useful for packet analysis.

Enable promiscuous mode with:

```bash
sudo ip link set eth0 promisc on
```

Disable it with:

```bash
sudo ip link set eth0 promisc off
```

Check interface flags:

```bash
ip link show eth0
```

If promiscuous mode is enabled, the output may contain the `PROMISC` flag.

Important considerations:

- Promiscuous mode does not automatically allow a normal switched Ethernet port to receive every packet on the network.
- A switch usually forwards unicast traffic only to the appropriate destination port.
- To observe broader network traffic, administrators may need a switch mirror port, network TAP, or another authorized capture point.
- Promiscuous mode should only be enabled when necessary.

#### Understanding Packet Capture Limitations

Packet capture does not always reveal every packet or every application detail.

Common limitations include:

- Encrypted application traffic.
- Packet loss during high-volume capture.
- Hardware offloading.
- Network interface driver behavior.
- Incorrect capture interface selection.
- Switch forwarding behavior.
- VPN and container network boundaries.
- Capture permissions.
- Truncated packets due to snapshot-length settings.

Some network interfaces also use offloading features such as:

- TCP Segmentation Offload (TSO).
- Generic Segmentation Offload (GSO).
- Generic Receive Offload (GRO).
- Checksum offloading.

These features can make captured packets look different from the packets actually transmitted over the physical network.

For example, a locally captured packet may appear larger than the physical Ethernet MTU because segmentation occurs later in the transmission path.

A packet capture should therefore be interpreted in the context of the capture location and the system's network configuration.

### Working with tcpdump

`tcpdump` is a powerful command-line packet capture and analysis utility for Linux and other Unix-like operating systems.

It allows administrators to capture packets from network interfaces, filter traffic, inspect protocol headers, and save packet captures for further analysis.

It is commonly used for:

- Troubleshooting connectivity.
- Inspecting DNS traffic.
- Analyzing TCP connections.
- Investigating ICMP messages.
- Identifying unexpected network communication.
- Capturing traffic for Wireshark analysis.
- Diagnosing firewall and routing problems.

#### Installing tcpdump

On Debian and Ubuntu:

```bash
sudo apt update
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

Verify the installation:

```bash
tcpdump --version
```

Display available command-line options:

```bash
tcpdump --help
```

Read the manual:

```bash
man tcpdump
```

#### Understanding tcpdump Syntax

The general syntax is:

```bash
tcpdump [options] [filter expression]
```

Important components:

- `options`: Control packet capture and output behavior.
- `filter expression`: Determines which packets are selected.

A basic example:

```bash
sudo tcpdump -i eth0
```

This captures packets observed on the `eth0` interface.

Press `Ctrl+C` to stop the capture.

#### Listing Available Interfaces

Before capturing traffic, identify the available network interfaces.

```bash
ip link show
```

You can also use:

```bash
sudo tcpdump -D
```

This displays interfaces supported by the capture mechanism.

Example:

```text
1.eth0
2.lo
3.wlan0
4.any
```

The available interfaces depend on the system.

#### Capturing Traffic on a Specific Interface

Use the `-i` option to select an interface.

```bash
sudo tcpdump -i eth0
```

Capture traffic on a wireless interface:

```bash
sudo tcpdump -i wlan0
```

Capture loopback traffic:

```bash
sudo tcpdump -i lo
```

Capture traffic from all supported interfaces:

```bash
sudo tcpdump -i any
```

The `any` pseudo-interface is useful when the relevant interface is unknown.

However, its output may use Linux cooked capture formats rather than ordinary Ethernet headers. Depending on the system and network topology, duplicate-looking packets may also appear.

#### Controlling the Number of Captured Packets

Use `-c` to stop after capturing a specified number of packets.

Capture 10 packets:

```bash
sudo tcpdump -i eth0 -c 10
```

Capture 100 packets:

```bash
sudo tcpdump -i eth0 -c 100
```

This is useful when performing short diagnostic captures.

#### Displaying Numeric Addresses

By default, `tcpdump` may attempt to resolve IP addresses and port numbers into hostnames and service names.

Use `-n` to disable address resolution:

```bash
sudo tcpdump -i eth0 -n
```

Use `-nn` to disable both hostname and service-name resolution:

```bash
sudo tcpdump -i eth0 -nn
```

Numeric output is generally preferred during troubleshooting because it avoids DNS lookups and provides predictable results.

#### Increasing Packet Output Details

Use `-v` to display additional packet information.

```bash
sudo tcpdump -i eth0 -v
```

Increase verbosity further:

```bash
sudo tcpdump -i eth0 -vv
```

Maximum commonly supported verbosity:

```bash
sudo tcpdump -i eth0 -vvv
```

Additional output may include:

- IP header information.
- TTL.
- Packet length.
- TCP options.
- Protocol-specific details.

The exact information depends on the protocol and tcpdump version.

#### Displaying Packet Contents

Use `-A` to display packet contents as ASCII text:

```bash
sudo tcpdump -i eth0 -A
```

Use `-X` to display packet contents in hexadecimal and ASCII:

```bash
sudo tcpdump -i eth0 -X
```

Use `-XX` to include link-layer header information where supported:

```bash
sudo tcpdump -i eth0 -XX
```

These options are useful when inspecting protocols that contain readable data.

However, packet contents may include sensitive information such as credentials, session data, or personal information.

Encrypted traffic generally cannot be interpreted as readable application content without appropriate decryption material.

#### Saving Packet Captures

Use `-w` to save captured packets to a file.

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

Stop the capture using `Ctrl+C`.

The resulting file can be analyzed later using `tcpdump`, `Wireshark`, or `tshark`.

Example:

```bash
ls -lh capture.pcap
```

Saving captures is useful when:

- A problem occurs intermittently.
- Multiple administrators need to analyze the same traffic.
- A detailed investigation is required.
- Captures must be preserved for documentation.

#### Reading Packet Capture Files

Use `-r` to read a previously saved capture.

```bash
tcpdump -r capture.pcap
```

Display numeric addresses:

```bash
tcpdump -nn -r capture.pcap
```

Display detailed packet information:

```bash
tcpdump -vvv -r capture.pcap
```

Read only the first 20 packets:

```bash
tcpdump -r capture.pcap -c 20
```

Read a capture and apply a filter:

```bash
tcpdump -nn -r capture.pcap 'tcp port 443'
```

This makes it possible to analyze captured traffic without connecting to the original network.

#### Controlling Packet Capture Length

By default, tcpdump may capture only enough bytes to provide a useful representation of each packet.

Use `-s` to specify the snapshot length.

Capture the full packet:

```bash
sudo tcpdump -i eth0 -s 0 -w full-capture.pcap
```

The value `0` requests tcpdump to use its default behavior for capturing the full packet.

A smaller snapshot length can reduce storage requirements, but it may remove information needed for later analysis.

For example:

```bash
sudo tcpdump -i eth0 -s 128
```

This limits the captured packet snapshot to 128 bytes.

The actual captured length may also be affected by packet size and capture mechanisms.

#### Capturing Traffic for a Limited Time

Use the `timeout` command to limit capture duration.

Capture traffic for 30 seconds:

```bash
sudo timeout 30 tcpdump -i eth0 -w capture.pcap
```

Capture traffic for 60 seconds:

```bash
sudo timeout 60 tcpdump -i eth0 -nn -w capture.pcap
```

This is useful when collecting short diagnostic captures without manually stopping the process.

#### Capturing Traffic with Timestamps

Packet timestamps help administrators understand the timing and sequence of network events.

By default, tcpdump displays timestamps in its output.

Use `-tttt` for a human-readable date and time:

```bash
sudo tcpdump -i eth0 -tttt
```

Use `-tt` for Unix timestamps:

```bash
sudo tcpdump -i eth0 -tt
```

Use `-ttt` to display the time difference between consecutive packets:

```bash
sudo tcpdump -i eth0 -ttt
```

Timestamp formats are useful for investigating delays and correlating packet captures with application logs.

#### Understanding tcpdump Exit and Capture Statistics

When a capture is stopped, tcpdump commonly displays statistics such as:

```text
10 packets captured
12 packets received by filter
0 packets dropped by kernel
```

These values have specific meanings:

- Packets captured: Packets delivered to tcpdump for processing.
- Packets received by filter: A platform-dependent capture statistic.
- Packets dropped by kernel: Packets dropped by the capture mechanism because they could not be processed in time.

The exact interpretation of capture statistics depends on the operating system and capture backend.

A nonzero kernel-drop count may indicate that the capture process could not keep up with incoming traffic.

### Capturing and Filtering Network Traffic

Packet filtering is one of the most important features of `tcpdump`.

Without filtering, a busy interface may generate an enormous amount of packet data.

Filters allow administrators to focus on the traffic relevant to a particular investigation.

`tcpdump` commonly uses Berkeley Packet Filter (BPF) expressions for capture filtering.

These expressions can match:

- Host addresses.
- Source and destination addresses.
- Network ranges.
- Protocols.
- Port numbers.
- TCP flags.
- Packet lengths.
- Specific header fields.

#### Understanding BPF Filter Expressions

BPF expressions consist of one or more filtering conditions.

Common keywords include:

| Keyword | Description |
|---|---|
| `host` | Matches traffic involving a specific host. |
| `src` | Matches a source address or source endpoint. |
| `dst` | Matches a destination address or destination endpoint. |
| `net` | Matches a network range. |
| `port` | Matches a port number. |
| `src port` | Matches a source port. |
| `dst port` | Matches a destination port. |
| `tcp` | Matches TCP traffic. |
| `udp` | Matches UDP traffic. |
| `icmp` | Matches ICMPv4 traffic. |
| `icmp6` | Matches ICMPv6 traffic. |
| `ip` | Matches IPv4 traffic. |
| `ip6` | Matches IPv6 traffic. |
| `arp` | Matches ARP traffic. |
| `and` | Requires both conditions. |
| `or` | Requires at least one condition. |
| `not` | Excludes matching traffic. |

Examples:

Capture TCP traffic:

```bash
sudo tcpdump -i eth0 tcp
```

Capture UDP traffic:

```bash
sudo tcpdump -i eth0 udp
```

Capture IPv4 traffic:

```bash
sudo tcpdump -i eth0 ip
```

Capture IPv6 traffic:

```bash
sudo tcpdump -i eth0 ip6
```

Capture ARP traffic:

```bash
sudo tcpdump -i eth0 arp
```

Capture ICMPv4 traffic:

```bash
sudo tcpdump -i eth0 icmp
```

Capture ICMPv6 traffic:

```bash
sudo tcpdump -i eth0 icmp6
```

#### Filtering Traffic by Host

Capture all traffic involving a specific host:

```bash
sudo tcpdump -i eth0 host 192.168.1.100
```

Capture traffic originating from a specific host:

```bash
sudo tcpdump -i eth0 src host 192.168.1.100
```

Capture traffic destined for a specific host:

```bash
sudo tcpdump -i eth0 dst host 192.168.1.100
```

These filters are useful when investigating communication with a particular system.

#### Filtering Traffic by Network

Capture traffic involving a specific network:

```bash
sudo tcpdump -i eth0 net 192.168.1.0/24
```

Capture traffic from a network:

```bash
sudo tcpdump -i eth0 src net 192.168.1.0/24
```

Capture traffic destined for a network:

```bash
sudo tcpdump -i eth0 dst net 192.168.1.0/24
```

CIDR notation allows administrators to specify the network and prefix length.

#### Filtering Traffic by Port

Capture traffic involving TCP port 80:

```bash
sudo tcpdump -i eth0 tcp port 80
```

Capture HTTPS traffic:

```bash
sudo tcpdump -i eth0 tcp port 443
```

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 port 53
```

Capture SSH traffic:

```bash
sudo tcpdump -i eth0 tcp port 22
```

Capture traffic originating from source port 443:

```bash
sudo tcpdump -i eth0 src port 443
```

Capture traffic destined for port 443:

```bash
sudo tcpdump -i eth0 dst port 443
```

A port filter without a protocol restriction may match more than one transport protocol.

For example, `port 53` can match both UDP and TCP DNS traffic.

#### Combining Multiple Filters

Filters can be combined using logical operators.

Capture TCP traffic involving host `192.168.1.100`:

```bash
sudo tcpdump -i eth0 'tcp and host 192.168.1.100'
```

Capture traffic involving HTTP or HTTPS:

```bash
sudo tcpdump -i eth0 'tcp and (port 80 or port 443)'
```

Capture DNS traffic involving a specific host:

```bash
sudo tcpdump -i eth0 'host 192.168.1.100 and port 53'
```

Capture traffic excluding SSH:

```bash
sudo tcpdump -i eth0 'not port 22'
```

Capture traffic from one host to another:

```bash
sudo tcpdump -i eth0 'src host 192.168.1.10 and dst host 192.168.1.20'
```

Parentheses are useful when combining multiple conditions.

Quoting the complete expression prevents the shell from interpreting special characters before tcpdump receives the filter.

#### Understanding TCP Flags

TCP uses control flags to manage connection establishment, data transfer, and connection termination.

Important TCP flags include:

| Flag | Description |
|---|---|
| SYN | Initiates a TCP connection. |
| ACK | Acknowledges received data or connection information. |
| FIN | Indicates that a sender has finished transmitting. |
| RST | Resets a connection. |
| PSH | Requests prompt delivery of buffered data to the application. |
| URG | Indicates that the urgent pointer field is significant. |
| ECE | Used in Explicit Congestion Notification signaling. |
| CWR | Indicates congestion-window reduction. |
| NS | An additional ECN-related flag. |

TCP flags can be inspected in tcpdump output.

Example:

```text
Flags [S]
```

A SYN packet.

```text
Flags [S.]
```

A SYN-ACK packet.

```text
Flags [.]
```

An ACK packet.

```text
Flags [F.]
```

A FIN-ACK packet.

```text
Flags [R.]
```

A RST-ACK packet.

#### Capturing the TCP Three-Way Handshake

The TCP three-way handshake establishes a TCP connection.

Its normal sequence is:

1. Client sends SYN.
2. Server responds with SYN-ACK.
3. Client sends ACK.

Example:

```text
Client                         Server
  |                               |
  | -------- SYN ----------------> |
  |                               |
  | <------ SYN-ACK -------------- |
  |                               |
  | -------- ACK ----------------> |
  |                               |
  |       Connection Ready        |
```

Capture TCP traffic involving port 443:

```bash
sudo tcpdump -i eth0 -nn 'tcp port 443'
```

Capture packets containing a SYN flag:

```bash
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & tcp-syn != 0'
```

Capture initial SYN packets without the ACK flag:

```bash
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-ack) = tcp-syn'
```

This helps identify connection attempts.

The first filter matches packets with the SYN bit set, including SYN-ACK packets. The second narrows the match to initial SYN packets without ACK.

#### Capturing TCP Connection Termination

TCP connections normally use FIN and ACK packets during graceful termination.

Capture packets with the FIN flag:

```bash
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-fin != 0'
```

Capture packets with the RST flag:

```bash
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-rst != 0'
```

RST packets can indicate:

- Connection rejection.
- Application termination.
- Invalid connection state.
- A remote endpoint resetting the connection.

However, a reset does not always indicate a network fault. Applications and operating systems may legitimately send resets.

#### Capturing DNS Traffic

DNS commonly uses UDP port 53, but TCP port 53 is also used.

Capture all DNS traffic:

```bash
sudo tcpdump -i eth0 -nn port 53
```

Capture DNS requests originating from the local system:

```bash
sudo tcpdump -i eth0 -nn 'udp dst port 53'
```

Capture DNS responses:

```bash
sudo tcpdump -i eth0 -nn 'udp src port 53'
```

Save DNS traffic:

```bash
sudo tcpdump -i eth0 -w dns-capture.pcap port 53
```

This can help investigate:

- DNS timeouts.
- Unexpected DNS servers.
- Incorrect query responses.
- Repeated DNS requests.
- DNS communication failures.

DNS over TLS and DNS over HTTPS use different transport patterns and will not necessarily match a simple port 53 filter.

#### Capturing HTTP and HTTPS Traffic

Capture HTTP traffic:

```bash
sudo tcpdump -i eth0 -nn 'tcp port 80'
```

Capture HTTPS traffic:

```bash
sudo tcpdump -i eth0 -nn 'tcp port 443'
```

Capture both:

```bash
sudo tcpdump -i eth0 -nn 'tcp and (port 80 or port 443)'
```

For ordinary unencrypted HTTP, application requests and responses may be visible in packet payloads.

For HTTPS, application content is encrypted by TLS.

A packet capture can still reveal useful metadata such as:

- Source and destination IP addresses.
- TCP ports.
- Connection timing.
- Packet sizes.
- TCP flags.
- TLS handshake information that is not encrypted.
- Some visible TLS metadata, depending on protocol version and configuration.

Do not assume that capturing port 443 reveals the contents of HTTPS communication.

#### Capturing ICMP Traffic

Capture ICMPv4:

```bash
sudo tcpdump -i eth0 icmp
```

Capture ICMPv6:

```bash
sudo tcpdump -i eth0 icmp6
```

Capture ICMP traffic involving a specific host:

```bash
sudo tcpdump -i eth0 'icmp and host 192.168.1.100'
```

ICMP packet analysis is useful when investigating:

- Ping failures.
- Destination unreachable messages.
- Time exceeded messages.
- Path MTU discovery problems.
- Routing issues.

Remember that ICMPv4 and ICMPv6 are distinct protocol families.

#### Capturing ARP Traffic

Capture ARP packets:

```bash
sudo tcpdump -i eth0 arp
```

Display ARP packets with detailed information:

```bash
sudo tcpdump -i eth0 -nn -e arp
```

The `-e` option displays link-layer information.

ARP analysis can help identify:

- IP-to-MAC address resolution.
- Repeated ARP requests.
- Unexpected ARP replies.
- Duplicate IP address symptoms.
- Neighbor discovery problems in IPv4 networks.

ARP only operates within the local Layer 2 network segment. Routers do not forward ordinary ARP broadcasts between different IP networks.

#### Capturing Traffic to a File with Filters

Save only DNS traffic:

```bash
sudo tcpdump -i eth0 -w dns.pcap port 53
```

Save only TCP traffic involving a host:

```bash
sudo tcpdump -i eth0 -w host-tcp.pcap 'tcp and host 192.168.1.100'
```

Save ICMP traffic:

```bash
sudo tcpdump -i eth0 -w icmp.pcap icmp
```

Save HTTP and HTTPS traffic:

```bash
sudo tcpdump -i eth0 -w web-traffic.pcap 'tcp and (port 80 or port 443)'
```

A filtered capture reduces file size and makes later analysis easier.

#### Rotating Capture Files

For longer captures, a single output file can become very large.

`tcpdump` supports file rotation.

Example:

```bash
sudo tcpdump -i eth0 -w capture.pcap -C 100 -W 5
```

This configuration:

- Creates capture files with a size limit of approximately 100 MB each.
- Keeps up to five rotating files.
- Reuses files when the configured rotation limit is reached.

The actual file sizes can vary because packet records and filesystem behavior add overhead.

Another example uses time-based rotation:

```bash
sudo tcpdump -i eth0 -G 300 -w 'capture-%Y%m%d-%H%M%S.pcap'
```

This creates a new capture file every 300 seconds.

File rotation is useful for continuous monitoring and long-running investigations.

#### Understanding Common tcpdump Filtering Examples

| Requirement | Command |
|---|---|
| Capture all traffic | `sudo tcpdump -i eth0` |
| Capture TCP traffic | `sudo tcpdump -i eth0 tcp` |
| Capture UDP traffic | `sudo tcpdump -i eth0 udp` |
| Capture DNS traffic | `sudo tcpdump -i eth0 port 53` |
| Capture SSH traffic | `sudo tcpdump -i eth0 port 22` |
| Capture HTTPS traffic | `sudo tcpdump -i eth0 tcp port 443` |
| Capture ICMP traffic | `sudo tcpdump -i eth0 icmp` |
| Capture ARP traffic | `sudo tcpdump -i eth0 arp` |
| Capture traffic from a host | `sudo tcpdump -i eth0 src host 192.168.1.100` |
| Capture traffic to a host | `sudo tcpdump -i eth0 dst host 192.168.1.100` |
| Save packets | `sudo tcpdump -i eth0 -w capture.pcap` |
| Read a capture | `tcpdump -r capture.pcap` |

#### Best Practices for Packet Capturing

1. Identify the correct network interface before capturing.
2. Use filters to reduce unnecessary traffic.
3. Use numeric output during troubleshooting.
4. Save captures when detailed offline analysis is required.
5. Use timestamps to correlate packets with application logs.
6. Choose an appropriate snapshot length.
7. Monitor capture-drop statistics.
8. Avoid capturing unnecessary payload data.
9. Protect capture files because they may contain sensitive information.
10. Capture traffic only on systems and networks you are authorized to inspect.
11. Use rotating files for long-running captures.
12. Stop captures when they are no longer needed.

### Analyzing Packet Captures

Capturing network packets is only the first step.

The next step is interpreting the captured information to understand communication behavior and identify possible problems.

Packet analysis involves examining packet headers, protocol fields, connection sequences, timestamps, and application-level information when available.

Administrators can analyze packet captures directly with `tcpdump` or use tools such as Wireshark and `tshark`.

#### Understanding Packet Capture Analysis

A packet capture may contain thousands or millions of packets.

The purpose of analysis is to identify relevant communication patterns rather than inspect every packet individually.

A structured analysis usually includes:

1. Identifying the source and destination.
2. Identifying the transport protocol.
3. Examining source and destination ports.
4. Reviewing packet timestamps.
5. Inspecting connection establishment.
6. Checking packet sequence and acknowledgment information.
7. Identifying retransmissions and resets.
8. Reviewing application protocol behavior.
9. Comparing communication with expected behavior.
10. Identifying unusual or suspicious patterns.

#### Reading Basic tcpdump Output

Example:

```text
14:22:10.123456 IP 192.168.1.10.51524 > 93.184.216.34.443:
Flags [S], seq 123456789, win 64240, length 0
```

This output contains several important fields.

| Field | Description |
|---|---|
| `14:22:10.123456` | Packet timestamp. |
| `IP` | IPv4 packet. |
| `192.168.1.10.51524` | Source IP and port. |
| `93.184.216.34.443` | Destination IP and port. |
| `Flags [S]` | TCP SYN flag. |
| `seq` | TCP sequence number. |
| `win` | Advertised TCP window. |
| `length` | TCP payload length reported by tcpdump. |

This packet represents an initial TCP connection request from the local system to a remote HTTPS service.

The example IP address is illustrative.

#### Analyzing a TCP Three-Way Handshake

A normal TCP connection begins with a three-way handshake.

Example:

```text
14:22:10.100000 IP 192.168.1.10.51524 > 192.168.1.20.443:
Flags [S], seq 1000

14:22:10.110000 IP 192.168.1.20.443 > 192.168.1.10.51524:
Flags [S.], seq 5000, ack 1001

14:22:10.120000 IP 192.168.1.10.51524 > 192.168.1.20.443:
Flags [.], ack 5001
```

Interpretation:

1. The client sends SYN with sequence number 1000.
2. The server replies with SYN-ACK and acknowledges sequence 1000.
3. The client sends ACK and acknowledges the server's sequence number.

The connection is now established.

If the handshake does not complete, investigate:

- Whether the destination is reachable.
- Whether the service is listening.
- Whether a firewall blocks traffic.
- Whether return traffic can reach the client.
- Whether the server is overloaded.
- Whether a routing problem exists.

#### Analyzing Failed TCP Connections

Consider this example:

```text
192.168.1.10.51524 > 192.168.1.20.443: Flags [S]
192.168.1.10.51524 > 192.168.1.20.443: Flags [S]
192.168.1.10.51524 > 192.168.1.20.443: Flags [S]
```

The client repeatedly sends SYN packets without an observed response.

Possible explanations include:

- The destination is unreachable.
- The server is not responding.
- A firewall silently drops the packets.
- The return path is unavailable.
- The capture point cannot observe the response.
- The server is experiencing resource or connectivity problems.

Repeated SYN packets alone do not identify the exact cause.

Compare captures from both endpoints when possible.

Another example:

```text
192.168.1.10.51524 > 192.168.1.20.443: Flags [S]
192.168.1.20.443 > 192.168.1.10.51524: Flags [R.]
```

A RST response indicates that the connection was reset or rejected.

One common reason is that no service is listening on the requested port, although other application and firewall behaviors can also generate resets.

#### Analyzing TCP Retransmissions

TCP retransmissions occur when data must be sent again.

They can indicate:

- Packet loss.
- Congestion.
- Network instability.
- Transmission errors.
- Delayed or missing acknowledgments.

`tcpdump` may display annotations such as:

```text
[TCP Retransmission]
```

The exact annotations depend on the packet analyzer.

Capture TCP traffic:

```bash
sudo tcpdump -i eth0 -nn tcp
```

Inspect extended TCP socket information:

```bash
ss -ti
```

Inspect protocol counters:

```bash
nstat | grep TcpRetransSegs
```

A retransmission should be interpreted together with other indicators, such as packet loss, RTT, interface errors, and network load.

#### Analyzing DNS Queries and Responses

DNS analysis helps determine whether name resolution is working correctly.

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 -nn port 53
```

Example query:

```text
192.168.1.10.53000 > 192.168.1.1.53:
A? example.com.
```

Example response:

```text
192.168.1.1.53 > 192.168.1.10.53000:
A 93.184.216.34
```

The first packet represents a DNS query asking for an IPv4 address.

The second packet contains a DNS response with an A record.

During DNS troubleshooting, examine:

- Whether the query leaves the client.
- Which DNS server receives the query.
- Whether a response returns.
- Whether the response contains the expected record.
- Whether the response indicates an error.
- Whether repeated queries suggest timeouts or retries.

DNS traffic may also use TCP, and encrypted DNS protocols such as DoT and DoH are not necessarily visible through a port 53 capture.

#### Analyzing HTTP Traffic

HTTP is an application-layer protocol commonly used for web communication.

When HTTP is unencrypted, packet payloads may contain readable request and response data.

Capture HTTP traffic:

```bash
sudo tcpdump -i eth0 -nn -A 'tcp port 80'
```

A readable request might resemble:

```text
GET / HTTP/1.1
Host: example.com
User-Agent: ExampleClient
Accept: */*
```

This can help identify:

- HTTP methods.
- Requested paths.
- Host headers.
- Response status codes.
- Application-level communication problems.

However, packet boundaries do not necessarily correspond to complete HTTP messages because TCP provides a byte stream.

For accurate HTTP message reconstruction, use a protocol-aware analyzer.

#### Analyzing HTTPS and TLS Traffic

HTTPS uses TLS to protect HTTP communication.

A packet capture of HTTPS traffic can reveal transport-level information and some TLS handshake metadata.

Depending on the TLS version and configuration, visible information may include:

- Source and destination addresses.
- Source and destination ports.
- TCP connection establishment.
- TLS handshake messages.
- Negotiated TLS version, when observable.
- Cipher suite information, when observable.
- Connection timing and packet sizes.

Encrypted application data is not normally readable directly.

TLS 1.3 encrypts more of the handshake than earlier versions. Encrypted Client Hello (ECH), where supported and used, can also reduce the visibility of some handshake metadata.

Decryption requires appropriate session secrets or other supported decryption material and authorization.

#### Analyzing ICMP Errors

ICMP messages provide useful information about network problems.

Capture ICMP packets:

```bash
sudo tcpdump -i eth0 -nn icmp
```

Important ICMP messages include:

| Message | Meaning |
|---|---|
| Echo Request | A system is testing reachability. |
| Echo Reply | A response to an Echo Request. |
| Destination Unreachable | A destination or service cannot be reached. |
| Time Exceeded | A packet's TTL expired or another time limit was exceeded. |
| Fragmentation Needed | An IPv4 packet could not be forwarded without fragmentation when fragmentation was prohibited. |

For IPv6, Packet Too Big messages are important for Path MTU Discovery.

Capture ICMPv6:

```bash
sudo tcpdump -i eth0 icmp6
```

Do not block ICMPv6 indiscriminately because it supports important IPv6 functions, including Neighbor Discovery and Path MTU Discovery.

#### Analyzing ARP Communication

ARP maps IPv4 addresses to MAC addresses on a local network.

Capture ARP traffic:

```bash
sudo tcpdump -i eth0 -nn -e arp
```

Example:

```text
ARP, Request who-has 192.168.1.20 tell 192.168.1.10
ARP, Reply 192.168.1.20 is-at 00:11:22:33:44:55
```

Interpretation:

1. The system at `192.168.1.10` requests the MAC address of `192.168.1.20`.
2. The system at `192.168.1.20` responds with its MAC address.

Repeated ARP requests without replies may indicate:

- The target is offline.
- The target is on a different Layer 2 segment.
- The interface or VLAN is misconfigured.
- The destination address is incorrect.
- ARP traffic is being filtered or otherwise not delivered.

ARP traffic should be analyzed within the correct broadcast domain.

#### Analyzing Packet Timing

Packet timestamps help identify communication delays and unusual timing patterns.

For example:

```text
14:22:10.100000
14:22:10.110000
14:22:10.120000
14:22:11.120000
```

The first three packets occur close together, while the last packet appears approximately one second later.

Timing analysis can help investigate:

- Delayed application responses.
- TCP retransmission intervals.
- DNS timeouts.
- Connection establishment delays.
- Periodic application communication.

Use tcpdump's relative timestamp option:

```bash
sudo tcpdump -i eth0 -ttt
```

Accurate timing comparisons between different systems require synchronized clocks, for example through NTP or another time synchronization mechanism.

#### Understanding Packet Lengths and MTU Problems

The Maximum Transmission Unit (MTU) defines the maximum packet size supported by a network interface at a particular layer.

A common Ethernet IP MTU is 1500 bytes.

Unexpected packet sizes or Path MTU Discovery problems may lead to:

- Fragmentation in IPv4.
- Packet loss.
- Delayed connections.
- Applications that work only for small messages.
- Problems with VPNs and encapsulated traffic.

Inspect packet lengths:

```bash
sudo tcpdump -i eth0 -nn
```

Inspect interface MTU:

```bash
ip link show eth0
```

Test IPv4 Path MTU behavior where supported:

```bash
ping -M do -s 1472 192.168.1.1
```

For a standard IPv4 header without options, 1472 bytes of ICMP payload plus 8 bytes of ICMP header and 20 bytes of IPv4 header equals 1500 bytes.

Additional encapsulation can reduce the effective path MTU.

#### Analyzing Packet Captures with tcpdump

Read a saved capture:

```bash
tcpdump -nn -r capture.pcap
```

Display detailed information:

```bash
tcpdump -vvv -nn -r capture.pcap
```

Display packet contents:

```bash
tcpdump -A -r capture.pcap
```

Display hexadecimal and ASCII data:

```bash
tcpdump -X -r capture.pcap
```

Apply a TCP filter:

```bash
tcpdump -nn -r capture.pcap 'tcp'
```

Apply a DNS filter:

```bash
tcpdump -nn -r capture.pcap 'port 53'
```

Apply a host filter:

```bash
tcpdump -nn -r capture.pcap 'host 192.168.1.100'
```

This allows administrators to investigate selected traffic without capturing it again.

#### Understanding Packet Analysis Indicators

| Observation | Possible Meaning |
|---|---|
| Repeated SYN packets | Connection attempts without an observed response. |
| RST packets | Connection reset or rejection. |
| Repeated TCP retransmissions | Possible packet loss or congestion. |
| DNS query without response | Possible DNS server or network problem. |
| Repeated ARP requests | Target may not be responding at Layer 2. |
| ICMP Destination Unreachable | A destination, network, or service may be unreachable. |
| ICMP Time Exceeded | TTL or Hop Limit expired. |
| Increasing packet drops | Possible capture, driver, or network resource pressure. |
| Unexpected outbound connections | Possible misconfiguration or suspicious activity. |

These observations are diagnostic clues, not definitive conclusions. Always correlate packet captures with endpoint logs, socket information, firewall rules, and routing information.

#### Building a Basic Packet Analysis Workflow

A practical packet analysis investigation can follow these steps:

1. Define the communication problem.
2. Identify the affected client and server.
3. Determine the expected protocol and ports.
4. Identify the correct capture interface.
5. Start a filtered packet capture.
6. Reproduce the problem.
7. Stop and save the capture.
8. Identify source and destination endpoints.
9. Inspect protocol headers and connection states.
10. Review retransmissions, resets, and errors.
11. Compare requests and responses.
12. Correlate packet timestamps with system logs.
13. Identify the most likely source of the problem.
14. Apply a controlled corrective action.
15. Capture again to verify the result.

This process makes packet analysis more systematic and reduces unnecessary investigation.

### Understanding Wireshark and tshark

Wireshark and tshark are powerful network protocol analysis tools.

Both use Wireshark's protocol dissection capabilities to decode and interpret captured network traffic.

The main difference is their interface:

- `Wireshark` provides a graphical interface for interactive packet analysis.
- `tshark` provides a command-line interface for packet capture and analysis.

They are useful when `tcpdump` output is insufficient for understanding complex protocol behavior.

#### Understanding Wireshark

Wireshark is a graphical network protocol analyzer used to capture and inspect network packets.

It supports hundreds of protocols and provides detailed information about packet structures, protocol fields, and communication sequences.

Wireshark is commonly used for:

- Network troubleshooting.
- Protocol analysis.
- TCP connection investigation.
- DNS troubleshooting.
- HTTP and TLS analysis.
- Security investigations.
- Application communication analysis.
- Educational networking exercises.

#### Installing Wireshark

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install wireshark
```

On Fedora:

```bash
sudo dnf install wireshark
```

On Arch Linux:

```bash
sudo pacman -S wireshark-qt
```

Package names and available graphical interfaces may vary by distribution.

Verify the installation:

```bash
wireshark --version
```

Launch Wireshark from a desktop environment:

```bash
wireshark
```

On headless systems, `tshark` may be more appropriate.

#### Understanding the Wireshark Interface

Wireshark's main interface contains several important areas.

**1. Interface Selection**

Allows users to select the network interface from which packets should be captured.

Examples:

- Ethernet.
- Wireless.
- Loopback.
- Virtual interfaces.

**2. Packet List Pane**

Displays captured packets in a table.

Common columns include:

- No.: Packet number.
- Time: Packet timestamp.
- Source: Source address.
- Destination: Destination address.
- Protocol: Detected protocol.
- Length: Packet length.
- Info: Short packet description.

**3. Packet Details Pane**

Displays decoded protocol information for the selected packet.

For example:

```text
Frame
Ethernet II
Internet Protocol Version 4
Transmission Control Protocol
Hypertext Transfer Protocol
```

Each section can be expanded to inspect individual fields.

**4. Packet Bytes Pane**

Displays the selected packet's raw bytes in hexadecimal and ASCII representations.

This is useful for understanding packet contents and validating protocol decoding.

**5. Display Filter Bar**

Allows users to filter packets after they have been captured.

This is one of Wireshark's most important features.

#### Capturing Traffic with Wireshark

Start Wireshark:

```bash
wireshark
```

Then:

1. Select the appropriate network interface.
2. Start the capture.
3. Generate network traffic.
4. Observe the captured packets.
5. Apply display filters.
6. Select packets for detailed inspection.
7. Stop the capture when finished.
8. Save the capture for later analysis.

The selected capture interface determines which traffic Wireshark can observe.

Capturing traffic on an incorrect interface may produce an empty or incomplete capture.

#### Understanding Wireshark Capture Filters

Capture filters determine which packets are collected.

They use BPF syntax, similar to `tcpdump`.

Examples:

Capture DNS traffic:

```text
port 53
```

Capture TCP traffic:

```text
tcp
```

Capture traffic involving a host:

```text
host 192.168.1.100
```

Capture HTTP or HTTPS:

```text
tcp port 80 or tcp port 443
```

Capture ICMP:

```text
icmp
```

Capture ARP:

```text
arp
```

Capture filters are applied before packets enter the capture file.

This can reduce storage and processing requirements.

#### Understanding Wireshark Display Filters

Display filters are applied after packets have been captured.

They use Wireshark's own filter language.

Common display filters include:

| Requirement | Display Filter |
|---|---|
| TCP traffic | `tcp` |
| UDP traffic | `udp` |
| DNS traffic | `dns` |
| HTTP traffic | `http` |
| TLS traffic | `tls` |
| ICMPv4 traffic | `icmp` |
| ICMPv6 traffic | `icmpv6` |
| ARP traffic | `arp` |
| Traffic involving an IP | `ip.addr == 192.168.1.100` |
| Source IP address | `ip.src == 192.168.1.10` |
| Destination IP address | `ip.dst == 192.168.1.20` |
| TCP destination port 443 | `tcp.dstport == 443` |
| TCP source port 22 | `tcp.srcport == 22` |
| DNS queries | `dns.flags.response == 0` |
| DNS responses | `dns.flags.response == 1` |
| TCP SYN packets | `tcp.flags.syn == 1` |
| TCP RST packets | `tcp.flags.reset == 1` |
| TCP retransmissions | `tcp.analysis.retransmission` |
| TCP duplicate ACKs | `tcp.analysis.duplicate_ack` |
| TCP connection establishment | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |

Display filters do not modify the original capture file. They only control which packets are displayed.

#### Understanding Capture Filters vs. Display Filters

Capture filters and display filters serve different purposes.

| Feature | Capture Filter | Display Filter |
|---|---|---|
| Applied | During capture | After capture |
| Purpose | Select packets to collect | Select packets to display |
| Syntax | BPF | Wireshark display-filter language |
| Reduces Capture File Size | Yes | No |
| Can Be Changed After Capture | No, captured packets cannot be recovered | Yes |
| Example | `tcp port 443` | `tcp.dstport == 443` |

For example:

Capture only HTTPS TCP traffic:

```text
tcp port 443
```

Display HTTPS TCP traffic in an existing capture:

```text
tcp.port == 443
```

The two expressions are different because they belong to different filter languages.

#### Inspecting Packet Details in Wireshark

Select a packet in the packet list to view its decoded fields.

For an Ethernet packet, you may see:

```text
Frame
    Frame Length
    Capture Length
    Arrival Time

Ethernet II
    Destination MAC Address
    Source MAC Address
    Type

Internet Protocol Version 4
    Source IP Address
    Destination IP Address
    Time to Live
    Protocol

Transmission Control Protocol
    Source Port
    Destination Port
    Sequence Number
    Acknowledgment Number
    Flags
    Window Size
```

Expanding protocol sections reveals detailed field values.

This is useful when investigating incorrect addresses, unexpected protocol values, TCP flags, and other communication problems.

#### Following TCP Streams

Wireshark can reconstruct the application data exchanged over a TCP connection.

To follow a TCP stream:

1. Select a TCP packet.
2. Open the packet context menu.
3. Select **Follow**.
4. Choose **TCP Stream**.

Wireshark displays the reconstructed byte stream exchanged between the endpoints.

This feature is particularly useful for:

- Understanding HTTP communication.
- Investigating application requests.
- Examining unencrypted protocols.
- Reconstructing client-server exchanges.

Encrypted TLS payloads remain encrypted unless Wireshark has suitable decryption material.

#### Analyzing DNS Traffic in Wireshark

Use the display filter:

```text
dns
```

To display only DNS queries:

```text
dns.flags.response == 0
```

To display only DNS responses:

```text
dns.flags.response == 1
```

To filter queries for a particular domain:

```text
dns.qry.name == "example.com"
```

Inspect:

- Query name.
- Query type.
- Transaction ID.
- Response code.
- Answer records.
- Time between query and response.

DNS analysis helps identify name resolution failures and unexpected DNS behavior.

#### Analyzing TCP Problems in Wireshark

Wireshark provides TCP analysis features that help identify potential connection problems.

Useful filters include:

```text
tcp.analysis.retransmission
```

```text
tcp.analysis.fast_retransmission
```

```text
tcp.analysis.duplicate_ack
```

```text
tcp.analysis.out_of_order
```

```text
tcp.analysis.lost_segment
```

These indicators help identify unusual TCP behavior.

However, they are based on packet-analysis heuristics and capture visibility. A missing packet in a capture does not always mean it was lost on the actual network.

#### Understanding Wireshark Statistics

Wireshark includes several statistics views.

Important examples include:

**1. Protocol Hierarchy**

Displays the protocols observed in a capture and their relative contribution to packet and byte counts.

**2. Conversations**

Displays communication between pairs of endpoints.

It can show:

- Source and destination.
- Packet counts.
- Byte counts.
- Duration.
- Relative traffic volume.

**3. Endpoints**

Displays unique network endpoints observed in the capture.

**4. I/O Graphs**

Visualizes packet or byte rates over time.

**5. TCP Stream Graphs**

Provides visual information about TCP communication, such as sequence numbers and throughput.

**6. Expert Information**

Highlights protocol events and potential issues, such as retransmissions, resets, and malformed packets.

These tools help identify patterns that are difficult to notice by reading individual packets.

#### Saving and Exporting Wireshark Captures

Save a capture:

1. Open the File menu.
2. Select Save As.
3. Choose a filename.
4. Select a supported capture format.
5. Save the file.

Common formats include:

```text
capture.pcap
capture.pcapng
```

You can also export selected packets or packet data when supported by the selected protocol and export function.

Original capture files should be preserved when they are required for investigation or documentation.

#### Understanding tshark

`tshark` is the command-line network protocol analyzer included with Wireshark.

It uses Wireshark's protocol dissection engine and supports many of the same protocols and analysis features.

It is particularly useful for:

- Automated packet analysis.
- Remote servers without graphical interfaces.
- Shell scripts.
- Filtering packet captures.
- Extracting protocol fields.
- Generating reports.
- Processing large capture files.

#### Installing tshark

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install tshark
```

On Fedora:

```bash
sudo dnf install wireshark-cli
```

On Arch Linux:

```bash
sudo pacman -S wireshark-cli
```

Package names can vary by distribution.

Verify the installation:

```bash
tshark --version
```

Display help:

```bash
tshark --help
```

#### Listing Capture Interfaces with tshark

Display available interfaces:

```bash
tshark -D
```

Example:

```text
1. eth0
2. lo
3. wlan0
4. any
```

Capture traffic from a specific interface:

```bash
sudo tshark -i eth0
```

Capture traffic from the loopback interface:

```bash
sudo tshark -i lo
```

Capture a limited number of packets:

```bash
sudo tshark -i eth0 -c 20
```

#### Saving Packets with tshark

Save captured packets to a file:

```bash
sudo tshark -i eth0 -w capture.pcapng
```

Capture only DNS traffic:

```bash
sudo tshark -i eth0 -f 'port 53' -w dns.pcapng
```

The `-f` option specifies a capture filter.

Read a capture file:

```bash
tshark -r capture.pcapng
```

Read only a limited number of packets:

```bash
tshark -r capture.pcapng -c 20
```

#### Filtering Packets with tshark

`tshark` supports both capture filters and display filters.

Capture filters use `-f`.

Example:

```bash
sudo tshark -i eth0 -f 'tcp port 443'
```

Display filters use `-Y`.

Example:

```bash
tshark -r capture.pcapng -Y 'tcp.port == 443'
```

Display only DNS traffic:

```bash
tshark -r capture.pcapng -Y 'dns'
```

Display only ICMP traffic:

```bash
tshark -r capture.pcapng -Y 'icmp'
```

Display TCP retransmissions:

```bash
tshark -r capture.pcapng -Y 'tcp.analysis.retransmission'
```

The `-Y` option uses Wireshark display-filter syntax.

#### Displaying Selected Packet Fields

One of the most useful features of tshark is extracting individual protocol fields.

Use `-T fields` to display selected fields.

Example:

```bash
tshark -r capture.pcapng \
  -T fields \
  -e frame.number \
  -e frame.time \
  -e ip.src \
  -e ip.dst \
  -e tcp.srcport \
  -e tcp.dstport
```

This extracts:

- Packet number.
- Timestamp.
- Source IP.
- Destination IP.
- TCP source port.
- TCP destination port.

Extract DNS query names:

```bash
tshark -r capture.pcapng \
  -Y 'dns.flags.response == 0' \
  -T fields \
  -e frame.time \
  -e ip.src \
  -e dns.qry.name
```

Extract HTTP request information where visible:

```bash
tshark -r capture.pcapng \
  -Y 'http.request' \
  -T fields \
  -e ip.src \
  -e http.request.method \
  -e http.host \
  -e http.request.uri
```

Field availability depends on protocol decoding and the contents of the capture.

For IPv6 traffic, use fields such as `ipv6.src` and `ipv6.dst`.

#### Displaying Detailed Packet Information with tshark

Use `-V` to display detailed protocol information:

```bash
tshark -r capture.pcapng -V
```

Use `-x` to display packet bytes:

```bash
tshark -r capture.pcapng -x
```

Use `-O` to select specific protocol dissectors:

```bash
tshark -r capture.pcapng -O tcp,ip
```

These options are useful when a detailed command-line inspection is required.

#### Displaying Packet Statistics with tshark

Display protocol hierarchy statistics:

```bash
tshark -r capture.pcapng -q -z io,phs
```

Display conversations:

```bash
tshark -r capture.pcapng -q -z conv,tcp
```

Display IPv4 endpoints:

```bash
tshark -r capture.pcapng -q -z endpoints,ip
```

Display packet and byte counts over time:

```bash
tshark -r capture.pcapng -q -z io,stat,1
```

These reports are useful for understanding traffic distribution and communication patterns.

#### Understanding tcpdump, Wireshark, and tshark

These tools have overlapping capabilities but serve different workflows.

| Feature | tcpdump | Wireshark | tshark |
|---|---|---|---|
| Interface | Command Line | Graphical | Command Line |
| Live Capture | Yes | Yes | Yes |
| Offline Analysis | Yes | Yes | Yes |
| Capture Filters | BPF | BPF | BPF |
| Display Filters | Limited through BPF when reading | Yes | Yes |
| Protocol Dissection | Basic to detailed textual output | Extensive | Extensive |
| Graphical Analysis | No | Yes | No |
| Packet Statistics | Limited | Extensive | Extensive |
| Field Extraction | Limited | Yes | Yes |
| Automation | Yes | Limited | Excellent |
| Remote Server Usage | Excellent | Possible but GUI-oriented | Excellent |

A practical workflow often uses all three:

1. Use `tcpdump` for quick packet captures.
2. Use `Wireshark` for interactive visual analysis.
3. Use `tshark` for automated analysis and extracting structured information.

#### Choosing the Appropriate Tool

Use `tcpdump` when:

- Working on a remote Linux server.
- Capturing traffic quickly.
- Applying simple capture filters.
- Saving packets for later analysis.
- Performing command-line troubleshooting.

Use `Wireshark` when:

- Detailed protocol inspection is required.
- Analyzing TCP streams.
- Investigating complex DNS or HTTP communication.
- Visualizing network conversations.
- Examining packet timing and statistics.

Use `tshark` when:

- Automating packet analysis.
- Extracting fields from capture files.
- Running analysis on headless systems.
- Integrating network analysis into shell scripts.
- Generating repeatable reports.

#### Building a Simple Packet Analysis Report with tshark

The following script extracts basic information from an existing capture file.

```bash
#!/usr/bin/env bash

set -u

capture_file="${1:-}"

if [[ -z "$capture_file" ]]; then
    printf 'Usage: %s <capture-file>\n' "$0" >&2
    exit 1
fi

if [[ ! -f "$capture_file" ]]; then
    printf 'Error: Capture file not found: %s\n' "$capture_file" >&2
    exit 1
fi

if ! command -v tshark >/dev/null 2>&1; then
    printf 'Error: tshark is not installed.\n' >&2
    exit 1
fi

printf '%s\n' "=================================="
printf '%s\n' " Linux Packet Analysis Report"
printf '%s\n' "=================================="

printf '\nCapture File: %s\n' "$capture_file"

printf '\n--- Packet Count ---\n'
tshark -r "$capture_file" -q -z io,stat,0

printf '\n--- Protocol Hierarchy ---\n'
tshark -r "$capture_file" -q -z io,phs

printf '\n--- TCP Conversations ---\n'
tshark -r "$capture_file" -q -z conv,tcp

printf '\n--- DNS Queries ---\n'
tshark -r "$capture_file" \
    -Y 'dns.flags.response == 0' \
    -T fields \
    -e frame.time \
    -e ip.src \
    -e dns.qry.name

printf '\n--- TCP Retransmissions ---\n'
tshark -r "$capture_file" \
    -Y 'tcp.analysis.retransmission' \
    -T fields \
    -e frame.number \
    -e ip.src \
    -e ip.dst \
    -e tcp.srcport \
    -e tcp.dstport

printf '\n==================================\n'
printf '%s\n' "Analysis completed."
printf '%s\n' "=================================="
```

Save the script as:

```text
packet-analysis.sh
```

Make it executable:

```bash
chmod +x packet-analysis.sh
```

Run it:

```bash
./packet-analysis.sh capture.pcapng
```

The script assumes that the capture file is readable by the current user and that the relevant protocol fields are available.

For a production-grade reporting tool, additional validation, error handling, IPv6 field extraction, and output-file management should be added.

#### Packet Analysis Security and Privacy Considerations

Packet captures can contain highly sensitive information.

Depending on the protocols and encryption, captures may expose:

- Internal IP addresses.
- MAC addresses.
- Usernames.
- DNS queries.
- HTTP requests.
- Application metadata.
- Session information.
- Authentication data in insecure protocols.
- Unencrypted application payloads.

Follow these practices:

1. Capture only traffic you are authorized to inspect.
2. Avoid collecting unnecessary application payloads.
3. Protect capture files with appropriate filesystem permissions.
4. Do not share captures containing credentials or private information.
5. Store captures securely.
6. Remove captures when they are no longer required.
7. Be careful when analyzing traffic from other users.
8. Use encryption for sensitive application communication.
9. Apply access controls to packet analysis tools.
10. Follow organizational security and privacy policies.

Example: create a capture file with restricted permissions.

```bash
umask 077
sudo tcpdump -i eth0 -w capture.pcap
```

Remember that `umask` applies to files created by the current shell and its child processes. When a command runs through `sudo`, the effective file-creation environment can depend on how `sudo` is configured and how the capture process is launched. Verify the resulting file permissions.

---


## Network Troubleshooting Scenarios

Network troubleshooting is the systematic process of identifying, analyzing, and resolving problems that affect network connectivity, communication, and performance.

Linux provides many built-in tools that help administrators investigate network problems at different layers of the networking stack.

Network troubleshooting requires more than simply executing commands. Administrators must understand how network interfaces, IP addressing, routing, DNS, transport protocols, and firewalls work together.

A network problem can originate from several different locations:

- The local network interface.
- Incorrect IP configuration.
- Physical connectivity problems.
- Incorrect subnet configuration.
- Default gateway failures.
- Routing table problems.
- DNS resolution failures.
- Firewall restrictions.
- Services that are not listening.
- Packet loss or network congestion.
- Application-level failures.

The purpose of troubleshooting is to identify the actual source of a problem rather than applying random configuration changes.

Common Linux networking tools include:

| Tool | Purpose |
|---|---|
| `ip` | Inspect and manage network interfaces and routes. |
| `ping` | Test network reachability and measure round-trip time. |
| `traceroute` | Identify network hops along a route. |
| `tracepath` | Inspect network paths and Path MTU information. |
| `mtr` | Combine route tracing and continuous probing. |
| `ss` | Inspect network sockets and connections. |
| `netstat` | Display legacy network connection and statistics information. |
| `dig` | Query DNS servers and inspect DNS responses. |
| `nslookup` | Perform DNS queries. |
| `getent` | Test name resolution through system name-service configuration. |
| `resolvectl` | Inspect and manage systemd-resolved information. |
| `curl` | Test application-level network communication. |
| `nc` | Test TCP and UDP connectivity. |
| `tcpdump` | Capture and inspect network packets. |
| `ethtool` | Inspect Ethernet interface and link information. |
| `nstat` | Inspect network protocol statistics. |

### Troubleshooting Connectivity Issues

Connectivity problems occur when a system cannot establish or maintain communication with another device or network.

These problems may affect:

- Local network communication.
- Communication with the default gateway.
- Internet access.
- Remote server connections.
- Communication between virtual machines.
- Container networking.
- Communication between different subnets.

The first step is to determine where connectivity fails.

#### Understanding Common Connectivity Problems

Common connectivity problems include:

**1. Network Interface Is Down**

The network interface may be disabled or administratively down.

**2. Missing IP Address**

The interface may not have received an IP address through DHCP or may have an incorrect static configuration.

**3. Incorrect Subnet Configuration**

An incorrect subnet mask or prefix length can cause a system to treat remote hosts as local or local hosts as remote.

**4. Default Gateway Problems**

The system may not have a valid default route or may be unable to reach its gateway.

**5. Physical Connectivity Problems**

Damaged cables, disconnected switches, wireless interference, or hardware failures can interrupt communication.

**6. Firewall Restrictions**

Firewall rules may block traffic even when the network interface and routing configuration are correct.

**7. Remote Host Problems**

The destination system may be offline, overloaded, or configured to reject incoming connections.

**8. Packet Loss**

Packets may be dropped because of congestion, hardware errors, wireless interference, or other network problems.

#### Following a Systematic Connectivity Troubleshooting Methodology

A useful troubleshooting methodology is to investigate connectivity from the local system outward.

A typical sequence is:

1. Inspect network interfaces.
2. Verify IP configuration.
3. Check the local routing table.
4. Test loopback connectivity.
5. Test the local network.
6. Test the default gateway.
7. Test an external IP address.
8. Test DNS resolution.
9. Test the required application or service.
10. Capture packets if the problem remains unresolved.

The following workflow helps narrow down the source of a connectivity problem:

```text
          Start
            |
            v
   Check Network Interface
            |
            v
     Check IP Address
            |
            v
    Check Routing Table
            |
            v
    Test Default Gateway
            |
            v
     Test Remote IP
            |
            v
      Test DNS Lookup
            |
            v
    Test Application Port
            |
            v
     Analyze Packet Traffic
            |
            v
       Identify Problem
```

Not every investigation needs every step. The workflow provides a logical starting point.

#### Inspecting Network Interfaces

The first step is checking whether the network interface exists and is operational.

Display available interfaces:

```bash
ip link show
```

Display interface information:

```bash
ip address show
```

Display a specific interface:

```bash
ip address show dev eth0
```

Example output:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    state UP
    link/ether 00:11:22:33:44:55
    inet 192.168.1.100/24
```

Important information includes:

- Interface name.
- Administrative state.
- Operational state.
- MAC address.
- MTU.
- Assigned IP addresses.

The `UP` flag indicates that the interface is administratively enabled.

`LOWER_UP` indicates that the lower-layer link is operational according to the interface driver.

If the interface is administratively down, it may be enabled with:

```bash
sudo ip link set eth0 up
```

To disable an interface:

```bash
sudo ip link set eth0 down
```

Be careful when changing network interface states on remote systems. Disabling the interface used by your SSH session can disconnect you.

#### Understanding Interface States

Linux network interfaces have different operational states.

Common states include:

| State | Meaning |
|---|---|
| `UP` | Interface is administratively enabled. |
| `DOWN` | Interface is administratively disabled or not operational. |
| `LOWER_UP` | Lower-layer link is detected as operational. |
| `NO-CARRIER` | The interface does not currently detect a carrier signal. |
| `UNKNOWN` | Operational state cannot be determined reliably. |

The administrative state and operational state are not identical.

An interface can be administratively enabled while its physical or lower-layer connection is unavailable.

For example, an Ethernet interface may be `UP` but lack `LOWER_UP` because its cable is disconnected.

For wireless interfaces, additional checks may be necessary because carrier and association states do not always map directly to Ethernet behavior.

#### Checking IP Address Configuration

An interface must have a valid IP configuration to communicate using IP.

Display assigned addresses:

```bash
ip addr show
```

Display IPv4 addresses:

```bash
ip -4 addr show
```

Display IPv6 addresses:

```bash
ip -6 addr show
```

Check a specific interface:

```bash
ip addr show dev eth0
```

Example:

```text
inet 192.168.1.100/24
```

This indicates:

- IP address: `192.168.1.100`
- Prefix length: `/24`
- Network: `192.168.1.0/24`

A missing or incorrect address may indicate:

- DHCP failure.
- Incorrect static configuration.
- An incorrect interface configuration.
- Network manager problems.
- Address conflicts.

Check DHCP-related configuration using the network management system available on your distribution.

For NetworkManager:

```bash
nmcli device status
```

Display active connections:

```bash
nmcli connection show --active
```

Inspect a device:

```bash
nmcli device show eth0
```

#### Checking the Routing Table

After verifying the IP address, inspect the routing table.

```bash
ip route show
```

Example:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```

This indicates:

- The default gateway is `192.168.1.1`.
- The local network is `192.168.1.0/24`.
- The system uses `eth0` for this network.

Check which route Linux would use for a destination:

```bash
ip route get 8.8.8.8
```

This is particularly useful when a system has multiple network interfaces or several possible routes.

An incorrect route may cause packets to leave through the wrong interface or gateway.

#### Testing Loopback Connectivity

The loopback interface is used for communication within the local system.

Its common IPv4 address is:

```text
127.0.0.1
```

Its IPv6 address is:

```text
::1
```

Test IPv4 loopback:

```bash
ping -c 4 127.0.0.1
```

Test IPv6 loopback:

```bash
ping -6 -c 4 ::1
```

If loopback communication fails, investigate the local networking stack and system configuration before troubleshooting external connectivity.

Loopback success does not prove that the physical network interface is working.

#### Testing Local Network Connectivity

Test communication with another device on the same local network.

For example:

```bash
ping -c 4 192.168.1.20
```

If the target responds, basic IP communication with that address is working.

If it does not respond, possible causes include:

- The target is offline.
- The target has an incorrect IP address.
- The systems are on different VLANs.
- A firewall blocks ICMP.
- A local routing or subnet configuration is incorrect.
- The target does not respond to Echo Requests.

For IPv4 local-network communication, inspect ARP information:

```bash
ip neigh show
```

Inspect a specific neighbor:

```bash
ip neigh show 192.168.1.20
```

If necessary, inspect ARP traffic:

```bash
sudo tcpdump -i eth0 -nn arp
```

This helps determine whether the system is successfully resolving the destination's MAC address.

For IPv6, use Neighbor Discovery information:

```bash
ip -6 neigh show
```

IPv6 Neighbor Discovery uses ICMPv6 rather than ARP.

#### Testing the Default Gateway

The default gateway is generally the next-hop router used to reach destinations outside the local network.

Test the gateway:

```bash
ping -c 4 192.168.1.1
```

If the gateway responds, basic connectivity to the gateway is working.

If it does not respond, investigate:

- Gateway availability.
- VLAN configuration.
- Local IP configuration.
- Subnet mask.
- ARP resolution.
- Firewall rules.
- Physical or wireless connectivity.

A failed ping does not always mean the gateway is unavailable. Some routers intentionally block ICMP Echo Requests.

You can also inspect neighbor information:

```bash
ip neigh show 192.168.1.1
```

For IPv4 Ethernet networks, a successfully resolved MAC address is useful evidence that Layer 2 communication with the gateway is working.

#### Testing External IP Connectivity

If local connectivity and gateway communication appear correct, test an external IP address.

```bash
ping -c 4 1.1.1.1
```

Another example:

```bash
ping -c 4 8.8.8.8
```

If an external IP address responds but domain names do not resolve, DNS may be the problem.

If the external address does not respond, investigate:

- Default routing.
- Upstream connectivity.
- Firewall rules.
- NAT configuration.
- ISP connectivity.
- Remote ICMP filtering.

Some networks block ICMP Echo Requests, so a failed ping alone is not sufficient evidence of an Internet connectivity failure.

Test an application-level connection as well:

```bash
curl -I --connect-timeout 5 https://example.com
```

This checks whether an HTTPS connection and HTTP response can be established.

#### Testing Connectivity with Different Protocols

ICMP is useful, but not every service uses ICMP.

You can test TCP connectivity with `nc`:

```bash
nc -vz -w 5 example.com 443
```

Test SSH connectivity:

```bash
nc -vz -w 5 192.168.1.20 22
```

Test an HTTP endpoint:

```bash
curl -v --connect-timeout 5 http://192.168.1.20
```

These commands help distinguish basic network reachability from service-specific connectivity.

#### Checking Network Interface Statistics

Network interfaces maintain counters that can reveal transmission and reception problems.

Display interface statistics:

```bash
ip -s link
```

Example:

```text
RX: bytes  packets  errors  dropped
TX: bytes  packets  errors  dropped
```

Inspect:

- RX errors.
- TX errors.
- RX drops.
- TX drops.
- Packet counts.
- Byte counts.

A growing error or drop counter may indicate a problem with the interface, driver, link, or system resource availability.

Compare counters over time rather than relying on a single reading.

#### Inspecting Physical Link Information

For supported Ethernet devices, `ethtool` provides detailed link information.

Install it if necessary:

```bash
sudo apt install ethtool
```

Inspect link information:

```bash
sudo ethtool eth0
```

Important fields include:

- Link detected.
- Speed.
- Duplex.
- Auto-negotiation.
- Supported link modes.

Example:

```text
Speed: 1000Mb/s
Duplex: Full
Auto-negotiation: on
Link detected: yes
```

If the link is not detected, investigate cables, switch ports, transceivers, and physical connectivity.

Wireless interfaces require wireless-specific tools and checks, such as:

```bash
iw dev
```

#### Troubleshooting with Packet Capture

When basic checks do not identify the problem, capture network traffic.

Capture ICMP traffic:

```bash
sudo tcpdump -i eth0 -nn icmp
```

Capture traffic involving a particular host:

```bash
sudo tcpdump -i eth0 -nn host 192.168.1.20
```

Capture all traffic involving the default gateway:

```bash
sudo tcpdump -i eth0 -nn host 192.168.1.1
```

Save traffic for later analysis:

```bash
sudo tcpdump -i eth0 -nn -w connectivity.pcap
```

Packet captures help determine whether requests leave the system and whether responses return.

#### Example: Troubleshooting a System Without Internet Access

Assume a Linux server cannot access the Internet.

Start by checking the interface:

```bash
ip link show
```

Check the IP address:

```bash
ip addr show
```

Check the routing table:

```bash
ip route
```

Test the gateway:

```bash
ping -c 4 192.168.1.1
```

Test an external IP:

```bash
ping -c 4 1.1.1.1
```

Test DNS:

```bash
getent hosts example.com
```

Test HTTPS:

```bash
curl -I --connect-timeout 5 https://example.com
```

Possible results:

| Result | Possible Problem |
|---|---|
| Interface is down | Interface configuration or link problem. |
| No IP address | DHCP or static configuration problem. |
| Gateway unreachable | Local network, VLAN, or gateway problem. |
| Gateway reachable, external IP unreachable | Routing or upstream connectivity problem. |
| External IP reachable, domain lookup fails | DNS problem. |
| DNS works, HTTPS fails | Port, firewall, TLS, proxy, or application problem. |

This approach narrows down the problem before making configuration changes.

### Troubleshooting DNS Problems

The Domain Name System (DNS) translates domain names into IP addresses.

For example:

```text
example.com
    |
    v
DNS Resolution
    |
    v
93.184.216.34
```

DNS is essential for most network applications.

A DNS problem can prevent users from accessing services even when the underlying IP network is working correctly.

DNS troubleshooting involves checking the resolver configuration, testing queries, inspecting DNS responses, and verifying communication with DNS servers.

#### Understanding Common DNS Problems

Common DNS issues include:

**1. DNS Server Unavailable**

The configured DNS server may be offline or unreachable.

**2. Incorrect DNS Configuration**

The system may be configured to use an incorrect or unavailable DNS server.

**3. Incorrect DNS Records**

A domain may have incorrect A, AAAA, CNAME, MX, or other records.

**4. DNS Timeouts**

Queries may not receive responses within the expected time.

**5. DNS Cache Problems**

Cached DNS records may be outdated or inconsistent with current DNS information.

**6. DNS Firewall Restrictions**

Firewall rules may block DNS traffic.

**7. Search Domain Problems**

The resolver may append unexpected search domains to short hostnames.

**8. Encrypted DNS Configuration Problems**

DNS over TLS or DNS over HTTPS may fail because of incorrect service or resolver configuration.

#### Understanding the Linux DNS Resolution Process

Linux name resolution can involve several components.

A simplified resolution process is:

```text
Application
     |
     v
Name Service Switch (NSS)
     |
     v
/etc/nsswitch.conf
     |
     v
System Resolver Configuration
     |
     v
Local Resolver or DNS Server
     |
     v
DNS Response
```

The actual process depends on the system configuration.

Important files and services include:

| Component | Purpose |
|---|---|
| `/etc/hosts` | Local static hostname mappings. |
| `/etc/resolv.conf` | Resolver configuration, often managed by another service. |
| `/etc/nsswitch.conf` | Controls the order of name-service sources. |
| `systemd-resolved` | Optional local DNS resolver and cache service. |
| NetworkManager | May manage network and DNS configuration. |
| `dnsmasq` | Can provide local DNS forwarding and caching. |
| `named` | DNS server software from BIND. |

#### Inspecting DNS Configuration

Display resolver configuration:

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 192.168.1.1
search example.local
```

The `nameserver` entry identifies a configured DNS server.

The `search` entry specifies a search domain.

Inspect the name-service configuration:

```bash
cat /etc/nsswitch.conf
```

Look for:

```text
hosts: files dns
```

This example indicates that local files are checked before DNS.

Other configurations may include `resolve`, `myhostname`, or additional NSS modules.

#### Checking systemd-resolved

On systems using systemd-resolved, inspect resolver status:

```bash
resolvectl status
```

Display DNS servers:

```bash
resolvectl dns
```

Display domain configuration:

```bash
resolvectl domain
```

Inspect a specific interface:

```bash
resolvectl status eth0
```

Check whether the service is running:

```bash
systemctl status systemd-resolved
```

Not all Linux distributions use systemd-resolved.

If it is not installed or enabled, use the resolver and network management tools configured by the distribution.

#### Testing DNS Resolution with getent

`getent` tests name resolution through the system's configured Name Service Switch.

Resolve a hostname:

```bash
getent hosts example.com
```

Resolve a specific hostname using IPv4:

```bash
getent ahostsv4 example.com
```

Resolve a hostname using IPv6:

```bash
getent ahostsv6 example.com
```

This is particularly useful because applications commonly use the system resolver configuration rather than querying a DNS server directly.

If `getent` fails but a direct DNS query succeeds, investigate NSS configuration, local hosts entries, and resolver integration.

#### Working with dig

`dig` is a command-line DNS lookup utility used to inspect DNS queries and responses.

Install it on Debian and Ubuntu:

```bash
sudo apt install dnsutils
```

On Fedora:

```bash
sudo dnf install bind-utils
```

On Arch Linux:

```bash
sudo pacman -S bind
```

Resolve a domain:

```bash
dig example.com
```

Display a concise answer:

```bash
dig +short example.com
```

Query an A record:

```bash
dig example.com A
```

Query an AAAA record:

```bash
dig example.com AAAA
```

Query a CNAME record:

```bash
dig example.com CNAME
```

Query MX records:

```bash
dig example.com MX
```

Query NS records:

```bash
dig example.com NS
```

These queries help verify whether the expected DNS records exist.

#### Testing a Specific DNS Server

To determine whether a particular DNS server is responding, query it directly.

Example:

```bash
dig @1.1.1.1 example.com
```

Another example:

```bash
dig @8.8.8.8 example.com
```

This allows administrators to compare the responses of different DNS servers.

For example:

```bash
dig @192.168.1.1 example.com
dig @1.1.1.1 example.com
```

If one server responds correctly while another fails, investigate the failing resolver or the network path to it.

Direct queries do not necessarily use the same DNS path as ordinary applications, especially on systems using local DNS proxies or encrypted DNS services.

#### Checking DNS Response Details

A DNS response contains several important sections.

Example:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; flags: qr rd ra
;; QUESTION SECTION:
;example.com.          IN      A

;; ANSWER SECTION:
example.com.     300   IN      A   93.184.216.34

;; Query time: 25 msec
;; SERVER: 192.168.1.1#53
```

Important fields include:

| Field | Meaning |
|---|---|
| `status` | DNS response code. |
| `NOERROR` | Query completed without a DNS error. |
| `NXDOMAIN` | Requested domain name does not exist according to the responding DNS server. |
| `SERVFAIL` | DNS server failed to complete the query. |
| `REFUSED` | Server refused the query. |
| `Query time` | Time taken to receive the DNS response. |
| `SERVER` | DNS server that answered the query. |
| `ANSWER SECTION` | Returned DNS records. |
| `AUTHORITY SECTION` | Relevant authority information. |
| `ADDITIONAL SECTION` | Additional records included in the response. |

A `NOERROR` response does not necessarily mean that the requested record exists. The answer section must also be inspected.

#### Troubleshooting DNS Timeouts

A timeout occurs when a DNS query does not receive a response within the expected time.

Test a query:

```bash
dig example.com
```

Inspect the query time and response status.

Test a specific resolver:

```bash
dig @192.168.1.1 example.com
```

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 -nn port 53
```

Look for:

- DNS queries leaving the client.
- DNS responses returning.
- Repeated queries.
- Requests sent to unexpected servers.
- Missing responses.

Possible causes include:

- DNS server outage.
- Firewall restrictions.
- Incorrect routing.
- Packet loss.
- Resolver misconfiguration.
- Upstream DNS failures.

DNS normally uses UDP port 53, but TCP port 53 is also required for some DNS operations and larger responses.

Blocking TCP port 53 indiscriminately can break DNS resolution in certain situations.

#### Checking DNS over TCP

DNS can use TCP as well as UDP.

Test a DNS query over TCP:

```bash
dig +tcp example.com
```

Query a specific DNS server over TCP:

```bash
dig +tcp @192.168.1.1 example.com
```

This is useful when investigating UDP fragmentation, filtering, or resolver compatibility problems.

#### Understanding DNS Caching

DNS caching stores previously resolved records to reduce query latency and network traffic.

Caches may exist in:

- Applications.
- Local resolver services.
- Network devices.
- Recursive DNS servers.

If cached information is outdated, a system may continue using an old address until the record expires or the cache is cleared.

On systems using systemd-resolved, flush its cache with:

```bash
sudo resolvectl flush-caches
```

Check cache statistics:

```bash
resolvectl statistics
```

Not every Linux system has a local DNS cache.

Flushing the local cache does not clear caches held by upstream DNS servers.

#### Inspecting Local Hostname Resolution

The `/etc/hosts` file can override DNS results for locally configured names.

Inspect it:

```bash
cat /etc/hosts
```

Example:

```text
127.0.0.1       localhost
192.168.1.20    server01.example.local server01
```

A hostname mapped to an incorrect IP address in this file may cause unexpected resolution behavior.

Test a hostname:

```bash
getent hosts server01
```

Remember that the system resolver may consult `/etc/hosts` before DNS, depending on `/etc/nsswitch.conf`.

#### Checking DNS Search Domains

Search domains allow short hostnames to be expanded automatically.

For example:

```text
server01
```

May be resolved as:

```text
server01.example.local
```

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Inspect systemd-resolved domain settings:

```bash
resolvectl domain
```

Incorrect search domains can cause unexpected hostname resolution or delays when the resolver tries multiple possible names.

#### Understanding DNS Troubleshooting Results

| Observation | Possible Cause |
|---|---|
| `NXDOMAIN` | The requested name does not exist according to the responding server. |
| `SERVFAIL` | Resolver or upstream DNS problem. |
| `REFUSED` | Query rejected by DNS server policy. |
| Timeout | Server unreachable, packet filtering, or no response. |
| Direct `dig` works but `getent` fails | NSS or local resolver integration problem. |
| One resolver works, another fails | Resolver-specific or network-path problem. |
| Incorrect IP returned | Wrong DNS record, stale cache, or local override. |
| DNS works over TCP but not UDP | Possible UDP filtering or transport issue. |

#### Example: Troubleshooting a Website That Cannot Be Resolved

Assume a Linux system can reach external IP addresses but cannot open a website by its domain name.

First, test the system resolver:

```bash
getent hosts example.com
```

Query DNS:

```bash
dig example.com
```

Inspect the configured resolver:

```bash
cat /etc/resolv.conf
```

Query the configured DNS server directly:

```bash
dig @192.168.1.1 example.com
```

Test another resolver:

```bash
dig @1.1.1.1 example.com
```

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 -nn port 53
```

Finally, test application communication:

```bash
curl -I --connect-timeout 5 https://example.com
```

This sequence helps determine whether the problem is related to the local resolver, DNS server, DNS transport, or application connectivity.

### Troubleshooting Routing Problems

Routing determines how packets travel from a source network to a destination network.

Linux uses routing tables to decide which interface and next-hop gateway should be used for outgoing packets.

Routing problems can prevent communication between systems even when their network interfaces and IP addresses appear correct.

#### Understanding Common Routing Problems

Common routing issues include:

**1. Missing Default Route**

The system has no default gateway and cannot reach destinations outside its directly connected networks.

**2. Incorrect Gateway**

The configured gateway is unavailable or belongs to an incorrect network.

**3. Incorrect Network Prefix**

An incorrect subnet mask or prefix length causes the system to make incorrect local-versus-remote routing decisions.

**4. Missing Static Route**

A route to a remote network has not been configured.

**5. Incorrect Route Metric**

The system selects an unexpected route when multiple routes are available.

**6. Asymmetric Routing**

Traffic travels through different paths in opposite directions, which can cause problems with firewalls and stateful network devices.

**7. IP Forwarding Disabled**

A Linux system acting as a router does not forward packets because IP forwarding is disabled.

**8. Policy Routing Problems**

Routing rules direct traffic according to source addresses, packet marks, or other selectors rather than only the main routing table.

#### Inspecting the Routing Table

Display IPv4 routes:

```bash
ip -4 route show
```

Display IPv6 routes:

```bash
ip -6 route show
```

Display all routing tables:

```bash
ip route show table all
```

Example:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
10.10.0.0/16 via 192.168.1.254 dev eth0
```

Interpretation:

- `default`: Default route.
- `via`: Next-hop gateway.
- `dev`: Outgoing network interface.
- `192.168.1.0/24`: Directly connected network.
- `10.10.0.0/16`: Remote network reached through another router.

A missing or incorrect route may explain why packets cannot reach their destination.

#### Understanding Route Selection

Linux generally selects the route with the longest matching destination prefix.

This is known as Longest Prefix Match.

For example:

```text
default via 192.168.1.1 dev eth0
10.0.0.0/8 via 192.168.1.2 dev eth0
10.10.0.0/16 via 192.168.1.3 dev eth0
```

For a destination such as `10.10.5.20`, the `/16` route is more specific than the `/8` route and will generally be selected if the routing rules and tables allow it.

Route metrics can help determine preference between otherwise comparable routes.

Policy routing rules and multiple routing tables can affect the final decision.

#### Checking the Route to a Destination

Use:

```bash
ip route get 8.8.8.8
```

Example:

```text
8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.100
```

This reveals:

- Destination address.
- Selected gateway.
- Outgoing interface.
- Selected source address.

For IPv6:

```bash
ip -6 route get 2001:4860:4860::8888
```

This is one of the most useful commands when investigating unexpected routing behavior.

#### Testing Gateway Reachability

Test the configured gateway:

```bash
ping -c 4 192.168.1.1
```

Inspect its neighbor entry:

```bash
ip neigh show 192.168.1.1
```

For an Ethernet IPv4 network, a failed neighbor resolution can indicate a local Layer 2 problem.

However, a successful neighbor resolution does not guarantee that the gateway can forward traffic to remote networks.

#### Inspecting Network Routes with traceroute

`traceroute` displays intermediate routing hops between a source and destination.

Install it if necessary:

```bash
sudo apt install traceroute
```

Run a trace:

```bash
traceroute example.com
```

Trace a specific IP address:

```bash
traceroute 8.8.8.8
```

Use ICMP probes:

```bash
traceroute -I 8.8.8.8
```

Use TCP probes:

```bash
traceroute -T -p 443 example.com
```

Different probe methods may produce different results because routers and firewalls handle probe traffic differently.

Asterisks in traceroute output indicate that a probe did not receive a response within the expected time. They do not necessarily mean that the destination or network path is broken.

#### Using tracepath

`tracepath` is another route-diagnostic tool.

Example:

```bash
tracepath example.com
```

It can help inspect:

- Network hops.
- Path MTU information.
- Possible routing problems.

Check the tool's availability:

```bash
command -v tracepath
```

Install the appropriate iputils package if it is missing.

#### Using mtr for Continuous Route Analysis

`mtr` combines traceroute-style path discovery with repeated probing.

Install it:

```bash
sudo apt install mtr
```

Run an interactive trace:

```bash
mtr example.com
```

Display a report:

```bash
mtr -r -c 10 example.com
```

Use TCP probes:

```bash
mtr -T -P 443 example.com
```

Important output fields include:

| Field | Description |
|---|---|
| Loss% | Percentage of probes without a response. |
| Snt | Number of probes sent. |
| Last | Last observed round-trip time. |
| Avg | Average round-trip time. |
| Best | Lowest observed round-trip time. |
| Wrst | Highest observed round-trip time. |
| StDev | Standard deviation of response times. |

A hop that does not respond to probes may still forward traffic normally.

Packet loss reported at an intermediate hop is not necessarily end-to-end packet loss. Routers may limit or deprioritize responses to diagnostic probes.

Look for loss that continues through subsequent hops and affects the destination before concluding that forwarding is failing.

#### Adding a Static Route

A static route manually defines how to reach a specific network.

Example:

```bash
sudo ip route add 10.10.0.0/16 via 192.168.1.254 dev eth0
```

This instructs Linux to reach `10.10.0.0/16` through `192.168.1.254` using `eth0`.

Verify the route:

```bash
ip route show
```

Test the destination:

```bash
ip route get 10.10.5.20
```

#### Removing an Incorrect Route

Remove a route:

```bash
sudo ip route del 10.10.0.0/16
```

Remove a default route:

```bash
sudo ip route del default
```

Be extremely careful when deleting the default route on a remote server.

It may immediately interrupt remote connectivity.

#### Replacing a Route

Use `replace` to add a route or update an existing route with the same destination.

```bash
sudo ip route replace 10.10.0.0/16 via 192.168.1.253 dev eth0
```

Verify the change:

```bash
ip route get 10.10.5.20
```

#### Understanding Route Metrics

When multiple routes can reach the same destination prefix, route metrics can influence which route is preferred.

Example:

```bash
ip route show
```

Output:

```text
default via 192.168.1.1 dev eth0 metric 100
default via 192.168.2.1 dev wlan0 metric 600
```

A lower metric is generally preferred among comparable routes in the same routing decision context.

Inspect the selected route:

```bash
ip route get 8.8.8.8
```

Do not assume that metric alone explains route selection. Routing tables, rules, and prefix specificity also matter.

#### Inspecting Policy Routing Rules

Linux supports policy-based routing.

Display routing rules:

```bash
ip rule show
```

Example:

```text
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default
```

Display a specific routing table:

```bash
ip route show table main
```

Policy routing may use:

- Source IP addresses.
- Destination IP addresses.
- Firewall marks.
- Incoming interfaces.
- Other routing selectors.

When a route appears correct in the main table but packets still take an unexpected path, inspect routing rules and additional routing tables.

#### Checking IP Forwarding

A Linux system can forward packets between network interfaces when configured as a router.

Check IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Example:

```text
net.ipv4.ip_forward = 0
```

Enable IPv4 forwarding temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Check IPv6 forwarding:

```bash
sysctl net.ipv6.conf.all.forwarding
```

Enable IPv6 forwarding temporarily:

```bash
sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

For persistent configuration, use an appropriate file under:

```text
/etc/sysctl.d/
```

Example:

```text
net.ipv4.ip_forward = 1
```

Apply configuration:

```bash
sudo sysctl --system
```

Enabling forwarding alone does not make a Linux system a fully functioning router.

Correct routes, firewall rules, return paths, and possibly NAT must also be configured.

#### Understanding Asymmetric Routing

Asymmetric routing occurs when packets travel through different network paths in opposite directions.

For example:

```text
Client
  |
  v
Router A
  |
  v
Server

Server
  |
  v
Router B
  |
  v
Client
```

This can cause problems with:

- Stateful firewalls.
- Connection tracking.
- Network address translation.
- Security appliances.
- Some routing configurations.

To investigate asymmetric routing:

1. Capture traffic on both endpoints.
2. Inspect routing tables.
3. Check the selected source addresses.
4. Inspect firewall connection tracking.
5. Compare forward and return paths.

Do not assume that different forward and return paths are automatically invalid. Asymmetric routing is supported in many network environments, but stateful devices and security policies must account for it.

#### Understanding Common Routing Problems

| Observation | Possible Cause |
|---|---|
| No default route | Missing gateway configuration. |
| Gateway unreachable | Local link, VLAN, address, or gateway problem. |
| Local network works, remote network fails | Missing route or upstream routing problem. |
| Traffic exits through the wrong interface | Incorrect route, metric, or policy rule. |
| Traceroute stops at one hop | Filtering, rate limiting, or routing issue. |
| Router receives packets but does not forward them | Forwarding disabled or firewall restrictions. |
| Return traffic uses another path | Asymmetric routing or routing policy. |

#### Example: Troubleshooting a Remote Network That Is Unreachable

Assume a Linux server can communicate with its local network but cannot reach `10.10.5.20`.

Inspect the routing table:

```bash
ip route
```

Check the selected route:

```bash
ip route get 10.10.5.20
```

Trace the path:

```bash
traceroute 10.10.5.20
```

Check gateway reachability:

```bash
ping -c 4 192.168.1.1
```

Inspect network interface statistics:

```bash
ip -s link
```

Capture traffic to the destination:

```bash
sudo tcpdump -i eth0 -nn host 10.10.5.20
```

If the routing table has no route to the remote network, determine the correct gateway with the network administrator before adding a route.

If the route exists but traffic does not reach the destination, investigate intermediate routers, firewall policies, and the return path.

### Troubleshooting Port and Firewall Issues

A system can have working network connectivity while individual services remain unreachable.

This commonly occurs because:

- The application is not running.
- The application is not listening on the expected port.
- The service is bound to the wrong address.
- A firewall blocks incoming or outgoing traffic.
- A router or security device filters traffic.
- NAT or port forwarding is configured incorrectly.
- The client is connecting to the wrong port.

Port and firewall troubleshooting requires examining both the application and the network path.

#### Understanding Network Ports

A port identifies a communication endpoint associated with a transport protocol.

Common examples include:

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCPv4 |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 465 | TCP | SMTP over TLS |
| 587 | TCP | SMTP submission |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |

Actual service configurations can use different ports.

A port number alone does not prove which application is running.

#### Checking Listening Ports with ss

`ss` is the preferred modern Linux utility for inspecting sockets.

Display listening TCP sockets:

```bash
ss -ltn
```

Display listening UDP sockets:

```bash
ss -lun
```

Display all listening TCP and UDP sockets:

```bash
ss -tuln
```

Display process information:

```bash
sudo ss -tulnp
```

Important options:

| Option | Description |
|---|---|
| `-l` | Display listening or bound sockets. |
| `-t` | TCP sockets. |
| `-u` | UDP sockets. |
| `-n` | Numeric addresses and ports. |
| `-p` | Process information. |
| `-a` | All sockets. |

TCP sockets have states such as `LISTEN` and `ESTABLISHED`.

UDP does not use TCP-style connection states, even when a UDP socket is displayed as bound or listening by socket-inspection tools.

#### Checking a Specific Port

Check whether a service is listening on port 22:

```bash
sudo ss -ltnp 'sport = :22'
```

Check port 80:

```bash
sudo ss -ltnp 'sport = :80'
```

Check port 443:

```bash
sudo ss -ltnp 'sport = :443'
```

If no matching TCP listener appears, investigate whether the service is running and configured to listen on the expected port.

For UDP:

```bash
sudo ss -lunp 'sport = :53'
```

#### Understanding Listening Addresses

The address to which a service binds determines which local interfaces can accept connections.

Common examples:

```text
127.0.0.1:8080
```

The service listens only on IPv4 loopback.

```text
0.0.0.0:8080
```

The service listens on all local IPv4 interfaces.

```text
192.168.1.100:8080
```

The service listens on one specific IPv4 address.

```text
[::]:8080
```

The service listens on an IPv6 wildcard address.

Whether an IPv6 wildcard socket also accepts IPv4 connections depends on socket configuration and system settings.

A service bound only to `127.0.0.1` cannot normally be reached directly from another machine using the server's LAN IP address.

#### Identifying the Process Using a Port

Use `ss`:

```bash
sudo ss -ltnp
```

You can also use `lsof`:

```bash
sudo lsof -i :8080
```

Inspect TCP listeners on port 22:

```bash
sudo lsof -iTCP:22 -sTCP:LISTEN
```

Another option is `fuser`:

```bash
sudo fuser -v 8080/tcp
```

These tools help identify the process responsible for a listening socket.

Be careful with commands such as `fuser -k`, which can terminate processes using a port.

#### Testing TCP Port Connectivity with nc

`nc` (netcat) is useful for checking whether a TCP port can be reached.

Test SSH:

```bash
nc -vz -w 5 192.168.1.20 22
```

Test HTTP:

```bash
nc -vz -w 5 192.168.1.20 80
```

Test HTTPS:

```bash
nc -vz -w 5 example.com 443
```

A successful connection indicates that a TCP connection could be established.

It does not prove that the application is functioning correctly.

A failed connection can indicate:

- No listening service.
- Firewall restrictions.
- Routing problems.
- Incorrect destination address.
- Connection refusal.
- Network timeouts.

#### Understanding Connection Refused vs. Connection Timeout

These errors provide different clues.

**Connection Refused**

A connection attempt receives an explicit rejection, commonly through a TCP RST.

Possible causes:

- No application is listening on the destination port.
- The application actively rejects the connection.
- A firewall sends a TCP reset.

**Connection Timeout**

A connection attempt does not receive a response within the expected time.

Possible causes:

- A firewall silently drops packets.
- The destination is unreachable.
- Return traffic is blocked.
- Routing is incorrect.
- The server is unavailable.
- The network path is experiencing packet loss.

Neither error alone identifies the exact cause.

#### Inspecting Firewall Configuration with nftables

`nftables` is the modern Linux packet filtering framework.

Display the current ruleset:

```bash
sudo nft list ruleset
```

List tables:

```bash
sudo nft list tables
```

Inspect a specific table:

```bash
sudo nft list table inet filter
```

Inspect chains:

```bash
sudo nft list chains
```

When investigating a blocked port, examine:

- Input chains.
- Output chains.
- Forward chains.
- Chain hook and priority.
- Default chain policies.
- Accept and drop rules.
- Port and address matches.
- Connection-tracking conditions.

A packet may be blocked before it reaches the application.

Do not flush the ruleset as a troubleshooting shortcut. Doing so may remove important security policies and expose the system.

#### Inspecting Firewall Configuration with iptables

Some systems still use `iptables`.

Display IPv4 filter rules:

```bash
sudo iptables -L -n -v
```

Display NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

Display rules with line numbers:

```bash
sudo iptables -L -n -v --line-numbers
```

Inspect IPv6 firewall rules:

```bash
sudo ip6tables -L -n -v
```

Check packet and byte counters to determine whether matching rules are receiving traffic.

On many modern Linux distributions, the iptables command may use the nftables backend.

Avoid assuming that iptables and nftables are independent firewall systems.

#### Troubleshooting with UFW

UFW provides a simplified firewall management interface.

Check its status:

```bash
sudo ufw status
```

Display detailed status:

```bash
sudo ufw status verbose
```

Display numbered rules:

```bash
sudo ufw status numbered
```

Check whether SSH is allowed:

```bash
sudo ufw status | grep 22
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Delete a rule:

```bash
sudo ufw delete allow 443/tcp
```

Before changing firewall rules on a remote server, ensure that you have a recovery method and that your current SSH access will remain available.

#### Troubleshooting with firewalld

`firewalld` is a firewall management service used by several Linux distributions.

Check its status:

```bash
sudo firewall-cmd --state
```

Display active zones:

```bash
sudo firewall-cmd --get-active-zones
```

Display the default zone:

```bash
sudo firewall-cmd --get-default-zone
```

List services and ports in a zone:

```bash
sudo firewall-cmd --list-all
```

Allow HTTP temporarily:

```bash
sudo firewall-cmd --add-service=http
```

Allow HTTPS permanently:

```bash
sudo firewall-cmd --add-service=https --permanent
```

Reload firewalld:

```bash
sudo firewall-cmd --reload
```

Inspect a specific zone:

```bash
sudo firewall-cmd --zone=public --list-all
```

The active zone and interface assignment must be considered when troubleshooting a blocked service.

Do not assume that a rule added to one zone affects all interfaces.

#### Understanding Stateful Firewall Rules

Modern Linux firewalls commonly use connection tracking.

Connection tracking maintains information about network flows.

Common connection states include:

| State | Meaning |
|---|---|
| `new` | A new connection is being initiated. |
| `established` | Packets belong to an established connection. |
| `related` | Traffic is associated with an existing connection. |
| `invalid` | Traffic does not match a valid tracked connection. |

A firewall may allow new incoming connections only for specific ports while permitting responses belonging to established connections.

This is why an outbound connection may work even when unsolicited inbound connections are blocked.

#### Inspecting Connection Tracking

On systems with the appropriate tools installed, inspect connection-tracking entries:

```bash
sudo conntrack -L
```

Filter by destination port:

```bash
sudo conntrack -L -p tcp --dport 443
```

Monitor connection events:

```bash
sudo conntrack -E
```

Connection tracking information can help investigate:

- NAT behavior.
- Stateful firewall decisions.
- Unexpected connection states.
- Connection-table exhaustion.

The `conntrack` utility may require installation and kernel support.

#### Understanding NAT and Port Forwarding Problems

Network Address Translation (NAT) modifies network addresses or ports as packets pass through a network device.

Port forwarding allows traffic arriving at a public or external address and port to be redirected to an internal system.

Example:

```text
Internet Client
      |
      v
Public IP: 203.0.113.10
      |
      v
Router / NAT Device
      |
      v
192.168.1.20:8080
```

If external users cannot access an internal service, investigate:

- The external destination address.
- The port forwarding rule.
- The internal server address.
- The internal service port.
- Firewall rules on the router.
- Firewall rules on the Linux server.
- The return route.
- Whether the ISP or upstream network blocks the port.

A correctly configured port-forwarding rule does not automatically guarantee that the internal service is reachable.

#### Capturing Packets to Investigate Port Problems

Capture traffic involving port 443:

```bash
sudo tcpdump -i eth0 -nn 'tcp port 443'
```

Capture SYN packets:

```bash
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & tcp-syn != 0'
```

Capture RST packets:

```bash
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & tcp-rst != 0'
```

Capture traffic involving a particular host and port:

```bash
sudo tcpdump -i eth0 -nn 'host 192.168.1.20 and tcp port 8080'
```

Interpretation:

- SYN leaves the client but no response arrives: investigate the server, firewall, and return path.
- SYN reaches the server but no listener exists: investigate the application.
- RST returns: investigate service availability and rejection behavior.
- Handshake completes but application fails: investigate the application protocol and service logs.

Capture traffic on both endpoints when possible to distinguish network filtering from application behavior.

#### Checking Service Status and Logs

A service may have a valid firewall rule but still be unavailable because the application is not running.

Check service status:

```bash
systemctl status nginx
```

Check recent service logs:

```bash
journalctl -u nginx -n 50
```

Follow logs in real time:

```bash
journalctl -u nginx -f
```

Replace `nginx` with the actual service name.

Check whether the service is listening:

```bash
sudo ss -ltnp
```

A complete investigation should verify both the service process and the network path.

#### Example: Troubleshooting an Unreachable SSH Server

Assume a client cannot connect to a Linux server using SSH.

On the server, inspect the service:

```bash
systemctl status ssh
```

On some distributions, the service name is `sshd`:

```bash
systemctl status sshd
```

Check the listening socket:

```bash
sudo ss -ltnp 'sport = :22'
```

Check firewall configuration:

```bash
sudo ufw status verbose
```

Or, where applicable:

```bash
sudo firewall-cmd --list-all
```

From the client, test connectivity:

```bash
nc -vz -w 5 192.168.1.20 22
```

If necessary, capture SSH traffic on the server:

```bash
sudo tcpdump -i eth0 -nn 'tcp port 22'
```

Inspect SSH logs:

```bash
sudo journalctl -u ssh -n 50
```

Or:

```bash
sudo journalctl -u sshd -n 50
```

This helps determine whether the problem is caused by the service, firewall, routing, or authentication.

**Important:** Never restart or reconfigure the SSH service or firewall on a remote production system without ensuring an alternative access path or recovery mechanism.

### Analyzing Network Performance Problems

Network performance problems occur when communication is slower, less reliable, or less efficient than expected.

A network can remain technically connected while experiencing poor performance.

Common symptoms include:

- Slow downloads.
- Slow website loading.
- High latency.
- Packet loss.
- Unstable connections.
- Low throughput.
- Frequent TCP retransmissions.
- DNS delays.
- Uneven application response times.

Performance analysis requires examining several metrics and understanding how they interact.

#### Understanding Network Performance Metrics

Important network performance metrics include:

**1. Latency**

The time required for data to travel between two endpoints and for a response to return.

It is commonly measured in milliseconds.

**2. Packet Loss**

The percentage of packets that do not reach their expected destination or are not observed as expected.

**3. Throughput**

The amount of data successfully transferred over a period of time.

It is commonly measured in bits per second.

**4. Bandwidth**

The maximum theoretical or configured data-carrying capacity of a network link.

**5. Jitter**

Variation in packet delay over time.

**6. Retransmissions**

Packets sent again because the sender did not receive the expected acknowledgment.

**7. Interface Errors and Drops**

Packets that are received or transmitted incorrectly or discarded by network interfaces or processing components.

These metrics provide different views of network performance.

#### Understanding Latency

Latency measures how long communication takes.

Use `ping` to estimate round-trip time:

```bash
ping -c 10 8.8.8.8
```

Example:

```text
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=24.5 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=117 time=25.1 ms
```

The `time` field represents the observed round-trip time.

High latency may be caused by:

- Long physical distances.
- Congested network links.
- Wireless interference.
- Routing inefficiencies.
- Queueing delays.
- Overloaded systems.
- VPN or tunnel overhead.

Compare latency to multiple destinations to identify where delays may be introduced.

A high RTT to one destination does not necessarily indicate that the local network is slow.

#### Measuring Packet Loss

Packet loss occurs when packets fail to reach their intended destination or are not successfully observed by the receiving endpoint.

Use:

```bash
ping -c 100 192.168.1.1
```

Example:

```text
100 packets transmitted, 98 received, 2% packet loss
```

This indicates that two percent of the transmitted probes did not receive replies.

Possible causes include:

- Network congestion.
- Wireless interference.
- Faulty cables.
- Interface errors.
- Overloaded routers.
- Firewall policies.
- ICMP rate limiting.
- Problems along the network path.

ICMP probe loss does not always mean that application traffic is experiencing the same loss rate.

Compare multiple destinations and use application-level tests where possible.

#### Understanding Jitter

Jitter is the variation in packet delay.

For example:

```text
Packet 1: 20 ms
Packet 2: 22 ms
Packet 3: 85 ms
Packet 4: 24 ms
Packet 5: 90 ms
```

These varying delays may cause problems for real-time applications.

Jitter is particularly important for:

- Voice over IP.
- Video conferencing.
- Online gaming.
- Real-time media streaming.

Use tools such as `mtr` and appropriate UDP performance tests to investigate delay variation.

Ping output can provide basic observations, but it is not a complete standardized jitter measurement.

#### Measuring Network Throughput with iperf3

`iperf3` is a network performance testing tool used to measure throughput between two systems.

Install it on Debian and Ubuntu:

```bash
sudo apt install iperf3
```

On Fedora:

```bash
sudo dnf install iperf3
```

On Arch Linux:

```bash
sudo pacman -S iperf3
```

Start the server:

```bash
iperf3 -s
```

Run a client test from another system:

```bash
iperf3 -c 192.168.1.20
```

The output reports transfer volume and throughput.

Run a reverse-direction test:

```bash
iperf3 -c 192.168.1.20 -R
```

Use multiple parallel streams:

```bash
iperf3 -c 192.168.1.20 -P 4
```

Use UDP testing:

```bash
iperf3 -c 192.168.1.20 -u -b 10M
```

UDP testing can provide information about:

- Datagram throughput.
- Jitter estimates.
- Datagram loss.

The test rate should be selected carefully to avoid overwhelming the network.

`iperf3` normally uses TCP port 5201 unless configured otherwise. Firewall rules must permit the test traffic.

Use iperf3 only between systems and networks where you have authorization.

#### Monitoring Interface Throughput

Inspect interface counters:

```bash
ip -s link show eth0
```

The RX and TX byte counters are cumulative.

To estimate throughput, take two readings separated by a known time interval.

For example:

```bash
cat /sys/class/net/eth0/statistics/rx_bytes
```

Wait 5 seconds, then run it again.

Calculate the approximate receive rate:

```text
Throughput (bits/s) =
    (New Bytes - Old Bytes) * 8
    --------------------------------
              Time (seconds)
```

Example:

If the counter increases by 10,000,000 bytes in 5 seconds:

```text
10,000,000 * 8 / 5 = 16,000,000 bits/s
```

The estimated rate is 16 Mbps.

This measures interface-level traffic, not necessarily application-level useful throughput.

#### Monitoring Real-Time Network Usage

Several Linux tools can display network usage.

**1. nload**

Displays incoming and outgoing traffic rates.

Install:

```bash
sudo apt install nload
```

Run:

```bash
nload
```

Select a specific interface where supported:

```bash
nload eth0
```

**2. iftop**

Displays bandwidth usage by network connections.

Install:

```bash
sudo apt install iftop
```

Run:

```bash
sudo iftop -i eth0
```

**3. bmon**

Provides an interface-oriented bandwidth monitor.

Install:

```bash
sudo apt install bmon
```

Run:

```bash
bmon
```

**4. vnstat**

Tracks network traffic over time.

Install:

```bash
sudo apt install vnstat
```

Display traffic statistics:

```bash
vnstat
```

Display daily statistics:

```bash
vnstat -d
```

Display monthly statistics:

```bash
vnstat -m
```

Historical data requires the vnStat service to be running and collecting statistics.

Package names and installation methods may vary by distribution.

#### Inspecting Network Interface Errors

Display detailed interface counters:

```bash
ip -s link show eth0
```

Inspect driver-specific statistics:

```bash
sudo ethtool -S eth0
```

Possible indicators include:

- RX errors.
- TX errors.
- CRC errors.
- Dropped packets.
- Missed packets.
- Carrier errors.
- Queue-related drops.

Driver-specific counters vary between network devices.

An increasing CRC error count may suggest physical-layer problems, such as cable or transceiver issues.

A growing drop count may indicate congestion, buffer pressure, or resource limitations.

Always compare counter values over time.

#### Inspecting TCP Performance

TCP provides reliability through sequence numbers, acknowledgments, retransmissions, and flow control.

Inspect active TCP sockets:

```bash
ss -ti
```

Display TCP connection statistics:

```bash
ss -s
```

Inspect TCP retransmission counters:

```bash
nstat | grep TcpRetransSegs
```

Inspect TCP socket memory:

```bash
ss -tm
```

These commands can help identify:

- High retransmission activity.
- Socket buffer pressure.
- Large numbers of connections.
- Unusual TCP states.
- Connection resource usage.

A high retransmission count may indicate packet loss or congestion, but it should be evaluated over a time interval and in relation to traffic volume.

#### Understanding TCP Window Size

TCP uses a receive window to control how much unacknowledged data a sender can transmit.

The advertised window represents the receiver's available capacity for incoming data, subject to TCP window scaling and other protocol behavior.

A small receive window may limit throughput in some situations.

Inspect TCP socket information:

```bash
ss -ti
```

Look for fields such as:

- `rtt`
- `rto`
- `cwnd`
- `pacing_rate`
- `delivery_rate`
- `bytes_acked`

The exact fields depend on kernel version and socket state.

These values help investigate congestion control and TCP performance.

#### Understanding MTU and Fragmentation Problems

The Maximum Transmission Unit determines the maximum packet size supported by a link at a particular layer.

A common Ethernet MTU is 1500 bytes.

Incorrect MTU configuration can cause:

- Fragmentation.
- Packet drops.
- Slow connections.
- VPN connectivity problems.
- Websites that load partially or not at all.
- Applications that work only with smaller payloads.

Inspect the interface MTU:

```bash
ip link show eth0
```

Test IPv4 Path MTU behavior:

```bash
ping -M do -s 1472 192.168.1.1
```

The `-M do` option requests that IPv4 packets not be fragmented.

For a typical 1500-byte IPv4 MTU, 1472 bytes of ICMP payload plus the 28 bytes of IPv4 and ICMP headers equals 1500 bytes.

The test destination and network path must support the probe for the result to be meaningful.

For IPv6, routers do not fragment packets on behalf of the sender. Path MTU Discovery relies on ICMPv6 Packet Too Big messages.

Blocking these messages can cause serious connectivity problems.

#### Checking Network Congestion

Congestion occurs when the amount of traffic exceeds the available capacity of a network path or processing component.

Possible symptoms include:

- Increased latency.
- Packet loss.
- TCP retransmissions.
- Reduced throughput.
- Unstable application response times.

Inspect interface traffic:

```bash
ip -s link show
```

Monitor bandwidth:

```bash
iftop -i eth0
```

Inspect active connections:

```bash
ss -tunap
```

Inspect route performance:

```bash
mtr -r -c 20 example.com
```

Compare traffic volume, interface counters, latency, and packet loss to identify possible congestion points.

#### Investigating Slow DNS as a Performance Problem

Sometimes the network itself is healthy, but applications appear slow because DNS queries take too long.

Measure DNS query time:

```bash
dig example.com
```

Inspect the `Query time` field.

Compare two DNS servers:

```bash
dig @192.168.1.1 example.com
dig @1.1.1.1 example.com
```

Check system name resolution:

```bash
time getent hosts example.com
```

Slow DNS resolution may result from:

- Unresponsive DNS servers.
- Incorrect resolver configuration.
- Repeated search-domain attempts.
- Network latency.
- DNS timeouts.
- Resolver service problems.

Do not change DNS servers without considering the network's DNS policies and requirements.

#### Investigating Slow HTTP and HTTPS Connections

Use `curl` to measure different stages of an HTTP request.

Example:

```bash
curl -o /dev/null -s -w '
DNS Lookup:       %{time_namelookup}s
TCP Connection:   %{time_connect}s
TLS Handshake:    %{time_appconnect}s
First Byte:       %{time_starttransfer}s
Total Time:       %{time_total}s
' https://example.com
```

Important measurements include:

| Metric | Meaning |
|---|---|
| `time_namelookup` | Time required for name resolution. |
| `time_connect` | Time until the TCP connection is established. |
| `time_appconnect` | Time until TLS connection establishment is complete. |
| `time_starttransfer` | Time until the first response byte is received. |
| `time_total` | Total request duration. |

These measurements help separate DNS delays, TCP connection delays, TLS delays, and server response delays.

The timings are cumulative milestones, so they should not all be added together.

#### Monitoring Network Statistics Over Time

The `sar` command can collect and display system performance statistics.

Install the `sysstat` package if necessary:

```bash
sudo apt install sysstat
```

Display network device statistics:

```bash
sar -n DEV 1 5
```

Display TCP statistics:

```bash
sar -n TCP,ETCP 1 5
```

These reports can provide information about:

- Interface throughput.
- Packet rates.
- TCP activity.
- Network errors.
- Retransmission behavior.

Historical statistics require the relevant sysstat collection service to be configured and running.

#### Understanding Common Network Performance Problems

| Symptom | Possible Cause | Useful Tools |
|---|---|---|
| High latency | Congestion, routing, or overloaded systems | `ping`, `mtr` |
| Packet loss | Link errors, congestion, interference | `ping`, `ip -s link`, `tcpdump` |
| Low throughput | TCP limitations, congestion, bandwidth limits | `iperf3`, `ss`, `iftop` |
| High retransmissions | Packet loss or delayed acknowledgments | `ss -ti`, `nstat`, `tshark` |
| Slow DNS | Resolver or DNS server problems | `dig`, `getent`, `tcpdump` |
| Slow HTTPS | DNS, TCP, TLS, or server response delays | `curl`, `tcpdump` |
| Interface errors | Cable, transceiver, driver, or hardware issues | `ethtool`, `ip -s link` |
| High jitter | Variable queueing delay or unstable wireless links | `mtr`, `iperf3` |
| MTU-related failures | Incorrect MTU or blocked PMTUD messages | `ping`, `tracepath`, `tcpdump` |

#### Building a Network Performance Monitoring Script

The following script gathers basic network information for a selected interface.

```bash
#!/usr/bin/env bash

set -u

interface="${1:-eth0}"

if ! ip link show dev "$interface" >/dev/null 2>&1; then
    printf 'Error: Interface not found: %s\n' "$interface" >&2
    exit 1
fi

printf '%s\n' "======================================"
printf '%s\n' " Linux Network Performance Report"
printf '%s\n' "======================================"

printf '\n--- Interface Information ---\n'
ip -details link show dev "$interface"

printf '\n--- IP Addresses ---\n'
ip addr show dev "$interface"

printf '\n--- Interface Statistics ---\n'
ip -s link show dev "$interface"

printf '\n--- Routing Table ---\n'
ip route show

printf '\n--- Network Socket Summary ---\n'
ss -s

printf '\n--- Active TCP Connections ---\n'
ss -tn

printf '\n--- Listening TCP and UDP Sockets ---\n'
sudo ss -tuln

printf '\n--- Neighbor Information ---\n'
ip neigh show

printf '\n--- TCP Statistics ---\n'
if command -v nstat >/dev/null 2>&1; then
    nstat -az
else
    printf '%s\n' "nstat is not installed."
fi

printf '\n======================================\n'
printf '%s\n' "Network report completed."
printf '%s\n' "======================================"
```

Save the script:

```text
network-report.sh
```

Make it executable:

```bash
chmod +x network-report.sh
```

Run it:

```bash
./network-report.sh eth0
```

The default interface is `eth0`, but modern Linux systems may use names such as `enp0s3`, `ens33`, or `wlan0`.

Provide the correct interface name when running the script.

The script provides a snapshot of the system's network state. For actual performance monitoring, collect multiple samples over time and compare the results.

#### Establishing a Network Troubleshooting Baseline

A baseline is a record of normal network behavior.

It helps administrators determine whether current performance is unusual.

A useful baseline may include:

- Normal round-trip latency.
- Typical packet loss.
- Average interface throughput.
- Expected DNS response time.
- Normal TCP retransmission rate.
- Typical number of active connections.
- Interface error and drop counters.
- Normal application response time.

For example, if a server normally responds in 15 ms but suddenly requires 200 ms, the difference may indicate a performance problem.

However, baseline values must account for normal variations in traffic, time of day, destination, and workload.

#### Best Practices for Network Troubleshooting

1. Start with the simplest possible tests.
2. Investigate one network layer at a time.
3. Verify interface state and IP configuration.
4. Inspect the routing table before changing routes.
5. Distinguish connectivity problems from DNS problems.
6. Check whether the application is actually listening.
7. Inspect firewall rules before changing them.
8. Use packet captures when ordinary tests are insufficient.
9. Compare measurements over time.
10. Correlate network information with application and system logs.
11. Avoid changing multiple configuration settings simultaneously.
12. Record the original configuration before making changes.
13. Verify the result after every corrective action.
14. Use authorized test environments for network diagnostics.
15. Avoid exposing production systems through unnecessary firewall changes.

#### A Complete Network Troubleshooting Checklist

When investigating a Linux network problem, use the following checklist:

**Network Interface**

- [ ] Is the interface present?
- [ ] Is the interface administratively enabled?
- [ ] Is the physical or wireless link operational?
- [ ] Are there interface errors or dropped packets?

**IP Configuration**

- [ ] Does the interface have the expected IP address?
- [ ] Is the subnet prefix correct?
- [ ] Is the address configured through the expected method?
- [ ] Are there duplicate-address symptoms?

**Routing**

- [ ] Is the default route present?
- [ ] Is the correct gateway configured?
- [ ] Does `ip route get` select the expected route?
- [ ] Are static routes and routing rules correct?

**Connectivity**

- [ ] Does loopback communication work?
- [ ] Can the system reach a local host?
- [ ] Can the system reach its gateway?
- [ ] Can the system reach an external destination?
- [ ] Is ICMP filtering affecting diagnostic results?

**DNS**

- [ ] Is resolver configuration correct?
- [ ] Can the configured DNS server be reached?
- [ ] Do DNS queries receive responses?
- [ ] Does system name resolution work?
- [ ] Are the expected DNS records returned?

**Ports and Firewalls**

- [ ] Is the application running?
- [ ] Is the application listening on the expected port?
- [ ] Is it bound to the correct address?
- [ ] Are firewall rules allowing the required traffic?
- [ ] Are NAT and port-forwarding rules correct?
- [ ] Can the client establish the required connection?

**Performance**

- [ ] Is latency within the expected range?
- [ ] Is packet loss occurring?
- [ ] Is throughput sufficient?
- [ ] Are TCP retransmissions increasing?
- [ ] Are interface errors or drops increasing?
- [ ] Is DNS or application response time unusually high?

**Packet Analysis**

- [ ] Is the correct interface being captured?
- [ ] Are capture filters appropriate?
- [ ] Are requests leaving the source?
- [ ] Are responses returning?
- [ ] Are there unexpected TCP resets or retransmissions?
- [ ] Have sensitive capture files been protected?


---


## Practical Exercises

### Exercise 1: Inspecting Network Interfaces

**Objective:** Identify network interfaces and inspect their configuration.

**Tasks:**

1. Display all available network interfaces.
2. Identify the active network interfaces.
3. Display the IPv4 and IPv6 addresses assigned to each interface.
4. Inspect the MAC address of your primary network interface.
5. Display interface statistics, including received and transmitted packets.
6. Identify interfaces that are administratively down or operationally inactive.

**Commands:**

```bash
ip link show
ip addr show
ip -br addr
ip -s link
```

**Questions:**

- What is the difference between an interface being administratively down and operationally down?
- Which command displays the MAC address?
- What information can you obtain from interface statistics?

---

### Exercise 2: Testing Network Connectivity with ping

**Objective:** Test network reachability and analyze packet loss and latency.

**Tasks:**

1. Test connectivity to the loopback address.
2. Ping your default gateway.
3. Test connectivity to a public IP address.
4. Test connectivity to a domain name.
5. Send a limited number of ICMP Echo Requests.
6. Display a summary of transmitted and received packets.
7. Compare the latency of multiple destinations.

**Commands:**

```bash
ping 127.0.0.1
ping -c 4 <gateway-ip>
ping -c 4 1.1.1.1
ping -c 4 example.com
ping -i 0.5 -c 10 8.8.8.8
```

**Questions:**

- What does `Destination Host Unreachable` indicate?
- What does packet loss mean?
- Why might a server reject ICMP requests while still providing other network services?
- What is the difference between minimum, average, and maximum round-trip time?

---

### Exercise 3: Analyzing Packet Loss and Latency

**Objective:** Investigate network quality using ICMP diagnostics.

**Tasks:**

1. Ping your default gateway several times.
2. Record the average round-trip time.
3. Repeat the test against a public IP address.
4. Compare packet loss between the two destinations.
5. Identify whether latency is consistent or fluctuating.
6. Repeat the test at different times and compare the results.

**Commands:**

```bash
ping -c 20 <gateway-ip>
ping -c 20 1.1.1.1
ping -c 20 8.8.8.8
```

**Questions:**

- What is the difference between latency and packet loss?
- What might cause high latency on a local network?
- Why can packet loss occur even when the destination is reachable?
- Does high latency always indicate a network failure?

---

### Exercise 4: Tracing Network Routes

**Objective:** Discover the path packets take to reach remote destinations.

**Tasks:**

1. Trace the route to a public IP address.
2. Trace the route to a domain name.
3. Identify the first hop, intermediate routers, and destination.
4. Compare routes to two different destinations.
5. Identify hops that do not respond to probes.
6. Compare the output of `traceroute` and `tracepath`.

**Commands:**

```bash
traceroute 1.1.1.1
traceroute example.com

tracepath 8.8.8.8
```

**Questions:**

- What does each hop represent?
- Why might some hops display `* * *`?
- What is the difference between `traceroute` and `tracepath`?
- Does a non-responsive router necessarily indicate packet loss?

---

### Exercise 5: Inspecting Network Connections with ss

**Objective:** Inspect active network connections and listening sockets.

**Tasks:**

1. Display all TCP connections.
2. Display all UDP sockets.
3. Display listening TCP sockets.
4. Display listening TCP and UDP sockets with numeric addresses and port numbers.
5. Identify the processes associated with listening sockets.
6. Find established TCP connections.
7. Inspect connections associated with a specific port.

**Commands:**

```bash
ss -t
ss -u
ss -ltn
ss -tuln
sudo ss -tulnp
ss -tan state established
ss -ltnp 'sport = :22'
```

**Questions:**

- What is the difference between a listening socket and an established connection?
- What does the `-p` option display?
- Why might process information be unavailable without elevated privileges?
- What does the `LISTEN` state represent?

---

### Exercise 6: Working with netstat

**Objective:** Practice inspecting network connections and statistics using `netstat`.

**Tasks:**

1. Display all active network connections.
2. Display listening TCP ports.
3. Display listening UDP ports.
4. Display routing table information.
5. Display network interface statistics.
6. Display TCP and UDP protocol statistics.
7. Compare the output of `netstat` with `ss`.

**Commands:**

```bash
netstat -a
netstat -tuln
netstat -r
netstat -i
netstat -s
```

**Questions:**

- Why is `netstat` considered a legacy tool on many Linux distributions?
- Which modern command can replace `netstat -r`?
- Which command can replace `netstat -i`?
- What additional information can `ss` provide?

---

### Exercise 7: Identifying Listening Ports and Processes

**Objective:** Identify applications listening on network ports.

**Tasks:**

1. List all listening TCP and UDP ports.
2. Identify the process listening on port 22, if available.
3. Identify the process listening on port 80 or 443, if available.
4. Inspect the local addresses on which these processes are listening.
5. Use `lsof` to inspect network-related processes.
6. Identify whether a service listens on localhost or all available IPv4 interfaces.

**Commands:**

```bash
sudo ss -tulnp

sudo ss -ltnp 'sport = :22'

sudo lsof -i -n -P

sudo lsof -iTCP:22 -sTCP:LISTEN
```

**Questions:**

- What is the difference between `127.0.0.1` and `0.0.0.0`?
- Why is a service bound to `127.0.0.1` generally inaccessible directly from another machine?
- How can you identify which process owns a listening port?
- What could cause a port conflict?

---

### Exercise 8: Analyzing Network Statistics

**Objective:** Monitor network interface and protocol statistics.

**Tasks:**

1. Display received and transmitted packet counters.
2. Inspect interface error and drop counters.
3. Display a summary of socket statistics.
4. Inspect TCP and UDP protocol counters.
5. Identify interfaces with unusually high error or drop counts.
6. Observe how counters change while generating network traffic.

**Commands:**

```bash
ip -s link

ss -s

netstat -s

nstat

watch -n 2 'ip -s link'
```

**Questions:**

- What is the difference between received errors and dropped packets?
- Why should network counters be monitored over time?
- What might cause an increasing number of interface errors?
- Why do cumulative counters not necessarily indicate a current problem?

---

### Exercise 9: Understanding ICMP Messages

**Objective:** Understand how ICMP helps diagnose network problems.

**Tasks:**

1. Generate ICMP Echo Requests using `ping`.
2. Inspect ICMP traffic using `tcpdump`.
3. Identify ICMP Echo Request and Echo Reply messages.
4. Identify Destination Unreachable messages when they occur.
5. Observe how TTL expiration can generate ICMP Time Exceeded messages.
6. Compare successful and unsuccessful connectivity tests.

**Commands:**

```bash
ping -c 4 1.1.1.1

sudo tcpdump -ni any icmp

sudo tcpdump -ni any 'icmp and host 1.1.1.1'
```

**Questions:**

- Which ICMP message types are commonly used by `ping`?
- What does Destination Unreachable indicate?
- What is the purpose of Time Exceeded?
- Why is ICMP important for network troubleshooting?

---

### Exercise 10: Capturing Network Traffic with tcpdump

**Objective:** Capture and inspect network packets.

**Tasks:**

1. List available capture interfaces.
2. Capture traffic on your primary network interface.
3. Capture only a limited number of packets.
4. Display numeric IP addresses and port numbers.
5. Capture traffic associated with a specific host.
6. Capture TCP traffic only.
7. Capture UDP traffic only.
8. Stop the capture and inspect the output.

**Commands:**

```bash
sudo tcpdump -D

sudo tcpdump -i eth0

sudo tcpdump -i eth0 -c 20

sudo tcpdump -i eth0 -nn

sudo tcpdump -i eth0 host 1.1.1.1

sudo tcpdump -i eth0 tcp

sudo tcpdump -i eth0 udp
```

**Note:** Replace `eth0` with the actual interface name on your system. You can also use `any` to capture from multiple interfaces where supported.

**Questions:**

- What does the `-i` option specify?
- What is the purpose of `-c`?
- Why is `-nn` useful during packet analysis?
- What is the difference between capturing TCP and UDP traffic?

---

### Exercise 11: Capturing and Filtering Network Traffic

**Objective:** Use packet filters to capture only relevant network traffic.

**Tasks:**

1. Capture traffic associated with a specific host.
2. Capture traffic from a specific source IP address.
3. Capture traffic destined for a specific IP address.
4. Capture traffic using a specific TCP port.
5. Capture DNS traffic.
6. Capture HTTP traffic.
7. Capture traffic from a specific network.
8. Combine multiple filters using logical operators.

**Commands:**

```bash
sudo tcpdump -ni any host 192.168.1.10

sudo tcpdump -ni any src host 192.168.1.10

sudo tcpdump -ni any dst host 192.168.1.10

sudo tcpdump -ni any tcp port 443

sudo tcpdump -ni any port 53

sudo tcpdump -ni any tcp port 80

sudo tcpdump -ni any net 192.168.1.0/24

sudo tcpdump -ni any 'tcp and port 443'

sudo tcpdump -ni any 'host 192.168.1.10 and (port 22 or port 443)'
```

**Questions:**

- What is the difference between `src` and `dst`?
- What is the purpose of `and`, `or`, and `not`?
- What is a Berkeley Packet Filter (BPF)?
- Why are packet filters useful when analyzing large amounts of traffic?

---

### Exercise 12: Saving and Reading Packet Captures

**Objective:** Save packet captures for later inspection.

**Tasks:**

1. Capture network traffic and save it to a PCAP file.
2. Limit the capture to a specific number of packets.
3. Read the saved capture file using `tcpdump`.
4. Display packet contents in ASCII format.
5. Display packet contents in hexadecimal and ASCII formats.
6. Capture traffic using a limited snapshot length.
7. Compare the results of reading a capture with different display options.

**Commands:**

```bash
sudo tcpdump -ni any -c 100 -w network_capture.pcap

tcpdump -nn -r network_capture.pcap

tcpdump -A -r network_capture.pcap

tcpdump -X -r network_capture.pcap

sudo tcpdump -ni any -s 96 -w limited_capture.pcap
```

**Questions:**

- What is a PCAP file?
- What is the difference between `-w` and `-r`?
- What does the snapshot length control?
- Why might a packet capture not contain the complete application payload?

---

### Exercise 13: Analyzing DNS Traffic

**Objective:** Investigate DNS queries and responses through packet analysis.

**Tasks:**

1. Generate a DNS query by resolving a domain name.
2. Capture DNS traffic using `tcpdump`.
3. Identify DNS query packets.
4. Identify DNS response packets.
5. Inspect the source and destination addresses.
6. Identify the queried domain and returned records when visible.
7. Compare DNS traffic over UDP and TCP where applicable.

**Commands:**

```bash
getent hosts example.com

dig example.com

sudo tcpdump -ni any -nn port 53

sudo tcpdump -ni any -vv 'udp port 53'
```

**Questions:**

- Which transport protocols can DNS use?
- What is the difference between a DNS query and a DNS response?
- Why might DNS use TCP instead of UDP?
- Can encrypted DNS traffic be inspected like ordinary DNS traffic?

---

### Exercise 14: Inspecting TCP Connections and the Three-Way Handshake

**Objective:** Understand TCP connection establishment through packet captures.

**Tasks:**

1. Capture TCP traffic while establishing a connection to a remote service.
2. Identify the SYN packet.
3. Identify the SYN-ACK response.
4. Identify the final ACK packet.
5. Inspect TCP source and destination ports.
6. Observe TCP connection termination when possible.
7. Identify retransmissions if they occur.

**Commands:**

```bash
sudo tcpdump -ni any -nn 'tcp port 443'

curl -I https://example.com

sudo tcpdump -ni any -nn 'tcp[tcpflags] & (tcp-syn|tcp-ack) != 0'
```

**Questions:**

- What are the three steps of the TCP handshake?
- What does the SYN flag indicate?
- What does the ACK flag indicate?
- What might repeated SYN packets without SYN-ACK responses indicate?
- Why can a TCP connection fail even when the destination IP is reachable?

---

### Exercise 15: Inspecting Network Traffic with Wireshark

**Objective:** Analyze packet captures using the Wireshark graphical interface.

**Tasks:**

1. Install Wireshark if it is not already available.
2. Open Wireshark.
3. Select an available network interface.
4. Start a packet capture.
5. Generate traffic by visiting a website or resolving a domain.
6. Stop the capture.
7. Inspect Ethernet, IP, TCP, UDP, and DNS protocol layers.
8. Apply display filters to find specific packets.
9. Save the capture as a PCAPNG file.

**Useful display filters:**

```text
icmp
dns
tcp
udp
http
tls
ip.addr == 192.168.1.10
tcp.port == 443
tcp.flags.syn == 1
tcp.analysis.retransmission
```

**Questions:**

- What is the difference between a capture filter and a display filter?
- What information is available in the packet details pane?
- How can you identify a TCP retransmission?
- Why is packet analysis easier when protocols are displayed in decoded layers?

---

### Exercise 16: Working with tshark

**Objective:** Perform command-line packet analysis using `tshark`.

**Tasks:**

1. List available capture interfaces.
2. Capture a limited number of packets.
3. Read an existing PCAP file.
4. Filter packets using a capture filter.
5. Filter packets using a display filter.
6. Display selected fields such as source IP, destination IP, protocol, and ports.
7. Export selected packet fields into a structured format.

**Commands:**

```bash
tshark -D

sudo tshark -i eth0 -c 50

tshark -r network_capture.pcap

sudo tshark -i eth0 -f "tcp port 443"

tshark -r network_capture.pcap -Y "dns"

tshark -r network_capture.pcap \
  -T fields \
  -e ip.src \
  -e ip.dst \
  -e tcp.srcport \
  -e tcp.dstport \
  -e _ws.col.Protocol

tshark -r network_capture.pcap -T json
```

**Questions:**

- What is the difference between `-f` and `-Y`?
- When would you use `tshark` instead of Wireshark?
- How can packet fields be extracted for automated analysis?
- Why is command-line packet analysis useful in remote environments?

---

### Exercise 17: Troubleshooting DNS Problems

**Objective:** Diagnose DNS resolution failures.

**Tasks:**

1. Check whether a domain resolves successfully.
2. Query a domain using `dig`.
3. Query a domain using a specific DNS server.
4. Inspect the configured DNS servers.
5. Compare DNS resolution with direct IP connectivity.
6. Check whether the problem affects one domain or multiple domains.
7. Inspect DNS-related traffic using `tcpdump`.

**Commands:**

```bash
getent hosts example.com

dig example.com

dig @1.1.1.1 example.com

resolvectl status

cat /etc/resolv.conf

ping -c 4 1.1.1.1

sudo tcpdump -ni any port 53
```

**Questions:**

- What does `NXDOMAIN` mean?
- What does a DNS timeout indicate?
- Why might an IP address be reachable while its hostname cannot be resolved?
- How can you determine whether a DNS issue is local or external?

---

### Exercise 18: Troubleshooting Routing Problems

**Objective:** Diagnose incorrect or missing network routes.

**Tasks:**

1. Display the current routing table.
2. Identify the default gateway.
3. Inspect the route selected for a public destination.
4. Test connectivity to the gateway.
5. Trace the route to a remote destination.
6. Inspect whether a specific destination has a valid route.
7. Compare the routing table before and after a controlled configuration change.

**Commands:**

```bash
ip route show

ip route get 1.1.1.1

ip route get 192.168.1.10

ping -c 4 <gateway-ip>

traceroute 1.1.1.1
```

**Questions:**

- What is the purpose of a default route?
- What happens when no matching route exists?
- How does an incorrect gateway affect connectivity?
- How can `ip route get` help identify routing decisions?

---

### Exercise 19: Troubleshooting Port and Firewall Issues

**Objective:** Identify connectivity problems caused by listening services and firewall rules.

**Tasks:**

1. List all listening TCP and UDP ports.
2. Identify whether a target service is running.
3. Check whether the service is listening on the expected address.
4. Test connectivity to a known service port.
5. Inspect firewall rules using the available firewall manager.
6. Determine whether traffic is blocked locally or remotely.
7. Review firewall logs if logging is enabled.

**Commands:**

```bash
sudo ss -tulnp

systemctl status ssh

nc -vz <server-ip> 22

sudo nft list ruleset

sudo iptables -L -n -v

sudo ufw status verbose

sudo firewall-cmd --list-all
```

**Questions:**

- What is the difference between `Connection refused` and `Connection timed out`?
- Why can a service be running but inaccessible remotely?
- How can a firewall block traffic to a listening port?
- Why should firewall changes be tested carefully on remote systems?

**Safety Note:** Do not flush firewall rules or modify remote SSH access rules on a production system or remote machine without a recovery plan and alternative access method.

---

### Exercise 20: Analyzing Network Performance

**Objective:** Identify possible network performance problems.

**Tasks:**

1. Measure round-trip latency using `ping`.
2. Trace the route to a remote destination.
3. Inspect interface packet and error counters.
4. Monitor network traffic in real time.
5. Identify active connections and their states.
6. Inspect TCP retransmissions in a packet capture.
7. Compare network performance across different destinations.
8. Record the observations and identify possible causes.

**Commands:**

```bash
ping -c 20 1.1.1.1

traceroute example.com

ip -s link

ss -s

sudo tcpdump -ni any tcp

watch -n 2 'ip -s link'
```

If `iftop`, `nload`, or `vnstat` is installed, use it to inspect network usage:

```bash
sudo iftop

nload

vnstat
```

**Questions:**

- What can cause high network latency?
- How can packet retransmissions affect application performance?
- What is the difference between bandwidth and throughput?
- Why should network performance be measured from multiple perspectives?

---

### Exercise 21: Building a Network Diagnostic Report

**Objective:** Create a Bash script that collects essential network diagnostic information.

**Tasks:**

1. Create a script named `network_report.sh`.
2. Display the current date and hostname.
3. Display network interfaces and IP addresses.
4. Display the routing table.
5. Display listening TCP and UDP sockets.
6. Display interface statistics.
7. Test connectivity to a configurable destination.
8. Save the output to a report file.
9. Handle missing commands or failed connectivity tests gracefully.

**Example Script:**

```bash
#!/usr/bin/env bash

set -u

TARGET="${1:-1.1.1.1}"
REPORT="network_report_$(date +%Y%m%d_%H%M%S).txt"

{
    echo "======================================"
    echo "        LINUX NETWORK REPORT"
    echo "======================================"

    echo
    echo "Date: $(date)"
    echo "Hostname: $(hostname)"

    echo
    echo "========== Network Interfaces =========="
    ip -br addr || echo "Unable to inspect interfaces"

    echo
    echo "========== Routing Table =========="
    ip route show || echo "Unable to inspect routes"

    echo
    echo "========== Listening Sockets =========="
    if command -v ss >/dev/null 2>&1; then
        ss -tuln
    else
        echo "ss command is not installed"
    fi

    echo
    echo "========== Interface Statistics =========="
    ip -s link || echo "Unable to read interface statistics"

    echo
    echo "========== Connectivity Test =========="
    echo "Target: $TARGET"

    if ping -c 4 -W 2 "$TARGET"; then
        echo "Connectivity test completed successfully"
    else
        echo "Connectivity test failed or received no replies"
    fi

    echo
    echo "======================================"
    echo "          END OF REPORT"
    echo "======================================"

} 2>&1 | tee "$REPORT"

echo
echo "Report saved to: $REPORT"
```

**Execution:**

```bash
chmod +x network_report.sh

./network_report.sh

./network_report.sh 8.8.8.8
```

**Questions:**

- Why is `"$TARGET"` quoted?
- What is the purpose of `command -v`?
- Why should diagnostic scripts handle missing commands?
- How could you extend the script to include DNS and traceroute tests?

---

### Exercise 22: Comprehensive Network Troubleshooting Challenge

**Objective:** Investigate a simulated network failure and identify its root cause using Linux diagnostic tools.

**Scenario:**

A Linux server is unable to communicate with a remote application. Some network services appear to be running, but users report intermittent connection failures.

You must investigate the issue systematically instead of randomly changing network settings.

**Tasks:**

1. Inspect all network interfaces and identify the active interface.
2. Verify the server's IP address and subnet configuration.
3. Inspect the default gateway and routing table.
4. Test connectivity to the local gateway.
5. Test connectivity to a public IP address.
6. Check DNS resolution for the application hostname.
7. Trace the route to the remote application.
8. Inspect active connections and listening ports.
9. Identify the process associated with the application port.
10. Inspect firewall rules and identify potentially blocked traffic.
11. Capture relevant network traffic using `tcpdump`.
12. Analyze the captured packets to identify connection failures, retransmissions, or DNS problems.
13. Use Wireshark or `tshark` to inspect the capture when available.
14. Collect network statistics and look for errors or packet drops.
15. Prepare a troubleshooting report containing the findings and recommended corrective actions.

**Suggested Commands:**

```bash
ip -br addr

ip route show

ip route get 1.1.1.1

ping -c 4 <gateway-ip>

ping -c 4 1.1.1.1

dig <application-domain>

traceroute <application-domain>

ss -tulnp

sudo nft list ruleset

ip -s link

sudo tcpdump -ni any -nn host <application-ip>
```

**Expected Deliverables:**

- A summary of the network configuration.
- The results of connectivity tests.
- DNS resolution findings.
- Routing and traceroute observations.
- Listening ports and process information.
- Relevant firewall findings.
- A packet capture and its analysis.
- Identified symptoms and the most likely root cause.
- Recommended corrective actions.

**Important:** Do not assume that every failed ping, unanswered traceroute hop, or missing packet indicates a network failure. Correlate multiple diagnostic results before reaching a conclusion.

---

### Exercise 23: Knowledge Check

Answer the following questions to evaluate your understanding of Linux network troubleshooting.

1. What is ICMP, and how is it used in network diagnostics?
2. What is the difference between an ICMP Echo Request and an Echo Reply?
3. Which command is commonly used to test network connectivity?
4. What do packet loss and round-trip time represent?
5. What is the purpose of `traceroute`?
6. Why might some traceroute hops not respond?
7. What is the difference between `ss` and `netstat`?
8. How can you identify listening TCP ports?
9. What is the difference between a listening socket and an established connection?
10. How can you identify the process using a specific port?
11. What is the purpose of `tcpdump`?
12. What is a Berkeley Packet Filter?
13. What is the difference between `tcpdump -w` and `tcpdump -r`?
14. What is the difference between a capture filter and a display filter?
15. How can Wireshark help identify TCP retransmissions?
16. What is the difference between `tshark -f` and `tshark -Y`?
17. Why might DNS resolution fail while direct IP connectivity works?
18. What is the purpose of a default gateway?
19. What is the difference between `Connection refused` and `Connection timed out`?
20. Why should network troubleshooting follow a systematic methodology?

---

**Goal:** Develop advanced Linux network troubleshooting skills by diagnosing connectivity failures, analyzing ICMP messages and network routes, inspecting sockets and listening ports, monitoring network statistics, capturing and filtering packets with tcpdump, analyzing traffic using Wireshark and tshark, troubleshooting DNS, routing, and firewall issues, and identifying network performance problems through systematic investigation and practical diagnostic exercises.

<p align="right">
  <a href="../Day-13/README.md">← Day 13</a>
  &nbsp; | &nbsp;
  <a href="../Day-15/README.md">Day 15 →</a>
  &nbsp; | &nbsp;
  <a href="#day-14--network-troubleshooting">Back to top ↑</a>
</p>
