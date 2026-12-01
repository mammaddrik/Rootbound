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
    - [Understanding Packet Loss and Latency](#understanding-packet-loss-and-latency)
    - [Testing Network Reachability](#testing-network-reachability)
  - [Tracing Network Routes](#tracing-network-routes)
    - [Understanding Traceroute](#understanding-traceroute)
    - [Working with traceroute](#working-with-traceroute)
    - [Understanding Tracepath and MTR](#understanding-tracepath-and-mtr)
    - [Analyzing Network Hops](#analyzing-network-hops)
  - [Inspecting Network Connections](#inspecting-network-connections)
    - [Understanding Network Sockets](#understanding-network-sockets)
    - [Working with netstat](#working-with-netstat)
    - [Inspecting Listening Ports and Connections](#inspecting-listening-ports-and-connections)
    - [Analyzing Network Statistics](#analyzing-network-statistics)
  - [Network Packet Analysis](#network-packet-analysis)
    - [Understanding Packet Analysis](#understanding-packet-analysis)
    - [Working with tcpdump](#working-with-tcpdump)
    - [Capturing and Filtering Network Traffic](#capturing-and-filtering-network-traffic)
    - [Analyzing Packet Captures](#analyzing-packet-captures)
    - [Understanding Wireshark and tshark](#understanding-wireshark-and-tshark)
  - [Network Troubleshooting Scenarios](#network-troubleshooting-scenarios)
    - [Troubleshooting Connectivity Issues](#troubleshooting-connectivity-issues)
    - [Troubleshooting DNS Problems](#troubleshooting-dns-problems)
    - [Troubleshooting Routing Problems](#troubleshooting-routing-problems)
    - [Troubleshooting Port and Firewall Issues](#troubleshooting-port-and-firewall-issues)
    - [Analyzing Network Performance Problems](#analyzing-network-performance-problems)
  - [Practical Exercises](#practical-exercises)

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

### Working with ping

### Understanding Packet Loss and Latency

### Testing Network Reachability

---

## Tracing Network Routes

### Understanding Traceroute

### Working with traceroute

### Understanding Tracepath and MTR

### Analyzing Network Hops

---

## Inspecting Network Connections

### Understanding Network Sockets

### Working with netstat

### Inspecting Listening Ports and Connections

### Analyzing Network Statistics

---

## Network Packet Analysis

### Understanding Packet Analysis

### Working with tcpdump

### Capturing and Filtering Network Traffic

### Analyzing Packet Captures

### Understanding Wireshark and tshark

---

## Network Troubleshooting Scenarios

### Troubleshooting Connectivity Issues

### Troubleshooting DNS Problems

### Troubleshooting Routing Problems

### Troubleshooting Port and Firewall Issues

### Analyzing Network Performance Problems

---

## Practical Exercises

---

**Goal:**

<p align="right">
  <a href="../Day-13/README.md">← Day 13</a>
  &nbsp; | &nbsp;
  <a href="../Day-15/README.md">Day 15 →</a>
  &nbsp; | &nbsp;
  <a href="#day-14--network-troubleshooting">Back to top ↑</a>
</p>
