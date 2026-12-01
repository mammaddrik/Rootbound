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
    - [Understanding ICMP Message Types](#understanding-icmp-message-types)
    - [Using ICMP for Network Troubleshooting](#using-icmp-for-network-troubleshooting)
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

### Understanding ICMP

### Understanding ICMP Message Types

### Using ICMP for Network Troubleshooting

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
