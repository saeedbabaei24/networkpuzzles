---
wordpress_id: 969
title: "IPv6 Security – Part 3: ICMPv6 Security"
date: "2026-12-18T22:20:00"
url: "https://networkpuzzles.com/2026/12/18/ipv6-security-part-3-icmpv6-security/"
---

In the previous post, I explored IPv6 Extension Headers and fragmentation, including how they can introduce challenges for firewalls and network devices responsible for inspecting traffic.

For this part of my IPv6 Security series, I want to focus on one of the most important protocols in IPv6: ICMPv6.

While studying IPv6 Security through the RIPE NCC Academy, one point stood out to me. Unlike ICMP in IPv4, ICMPv6 is not simply a protocol used for troubleshooting or reporting errors. It is a fundamental part of how IPv6 networks operate.

This makes ICMPv6 security particularly interesting because blocking too much traffic can be just as problematic as allowing too much.

### Why ICMPv6 Is So Important

In IPv4 networks, ICMP is commonly associated with tools such as ping and traceroute.

Although ICMP also supports important network functions in IPv4, many administrators are accustomed to restricting it heavily at network boundaries.

Applying the same approach to IPv6 can create serious problems.

ICMPv6 supports several essential mechanisms, including Neighbor Discovery, Router Discovery, Stateless Address Autoconfiguration, Duplicate Address Detection, Path MTU Discovery, and Multicast Listener Discovery.

For example, when an IPv6 host needs to discover its default gateway, it relies on Router Advertisement messages.

When it needs to resolve the link-layer address of another device, it uses Neighbor Solicitation and Neighbor Advertisement messages.

And when a packet is too large for a particular network path, ICMPv6 Packet Too Big messages help the source determine an appropriate packet size.

These are not optional troubleshooting features. They are part of normal IPv6 operation.

### Important ICMPv6 Message Types

ICMPv6 messages are identified by their Type and Code fields.

Some message types report errors, while others support informational or control-plane functions.

| Type | Message | Purpose |
| --- | --- | --- |
| 1 | Destination Unreachable | Reports unreachable destinations |
| 2 | Packet Too Big | Supports Path MTU Discovery |
| 3 | Time Exceeded | Reports Hop Limit expiration or fragment reassembly timeout |
| 4 | Parameter Problem | Reports errors in packet processing |
| 128 | Echo Request | Used by ping |
| 129 | Echo Reply | Response to Echo Request |
| 130 | Multicast Listener Query | Used by MLD |
| 131 | MLDv1 Listener Report | Reports multicast group membership |
| 132 | MLDv1 Listener Done | Indicates multicast group departure |
| 133 | Router Solicitation | Requests Router Advertisements |
| 134 | Router Advertisement | Advertises routers and network configuration |
| 135 | Neighbor Solicitation | Used for address resolution and DAD |
| 136 | Neighbor Advertisement | Used for address resolution and neighbor reachability |
| 137 | Redirect | Indicates a better first-hop path |
| 143 | MLDv2 Listener Report | Reports multicast listener state |

What I find interesting about this list is how many different network functions depend on the same protocol.

A firewall rule that simply blocks ICMPv6 may affect much more than ping or traceroute.

### ICMPv6 and Network Reconnaissance

One of the most common security concerns associated with ICMP is reconnaissance.

Attackers may use ICMPv6 messages to identify active hosts, discover network infrastructure, or gather information about network behavior.

For example, ICMPv6 Echo Requests can be used to determine whether a particular IPv6 address is reachable.

However, IPv6 introduces some differences compared to IPv4.

Because IPv6 subnets commonly use a /64 prefix, scanning every possible address sequentially is generally impractical.

This does not mean that IPv6 networks are immune to reconnaissance.

Attackers may discover addresses through DNS records, predictable addressing schemes, application logs, multicast communication, or other sources of information.

On a local network, multicast addresses such as FF02::1 can also be used to discover responsive IPv6 nodes, depending on endpoint behavior and security policies.

This is another reason why relying on the size of the IPv6 address space as a security mechanism is not sufficient.

### ICMPv6 Echo Requests and Replies

ICMPv6 Echo Requests and Echo Replies are commonly used for connectivity testing.

From an operational perspective, they are extremely useful.

For example, when troubleshooting an IPv6 routing issue, ping can help determine whether a destination is reachable and whether packets are being returned correctly.

However, unrestricted Echo Requests may also be used for reconnaissance or traffic flooding.

This creates a familiar security trade-off.

Blocking all Echo Requests may reduce some reconnaissance opportunities, but it also makes troubleshooting more difficult.

Allowing them without any restrictions may expose hosts or infrastructure devices to unnecessary traffic.

In practice, the appropriate policy depends on the network environment.

For infrastructure devices, Control Plane Policing can help limit excessive ICMPv6 traffic destined for the device itself.

For servers and endpoints, host-based firewall policies can restrict Echo Requests according to operational requirements.

I generally prefer selective filtering and rate limiting rather than treating all ICMPv6 Echo traffic as inherently dangerous.

### Path MTU Discovery and Packet Too Big

One of the most important ICMPv6 messages is Packet Too Big, Type 2.

Unlike IPv4, intermediate IPv6 routers do not fragment packets.

If a router receives an IPv6 packet that is too large for the outgoing interface MTU, it discards the packet and sends an ICMPv6 Packet Too Big message back to the source.

The source can then reduce its packet size.

This mechanism is essential for Path MTU Discovery.

Imagine a client communicating with a server across a network path that contains a link with a smaller MTU than the source initially expects.

If Packet Too Big messages are allowed, the source can learn about the limitation and adjust its packet size.

But what happens if a firewall blocks those messages?

The source may continue transmitting packets that are too large for the path.

As a result, some connections may appear to work initially but fail when larger packets are transmitted.

This is commonly referred to as a Path MTU black hole.

From a troubleshooting perspective, these issues can be particularly frustrating because basic connectivity tests may succeed while application traffic fails.

This is why ICMPv6 Packet Too Big messages should not be indiscriminately blocked.

![](https://i0.wp.com/networkpuzzles.com/wp-content/uploads/2026/11/image-20.png?resize=704%2C1024&ssl=1)
### Forged Packet Too Big Messages

Although Packet Too Big messages are necessary, they can also be abused.

An attacker may attempt to send forged ICMPv6 Packet Too Big messages to convince a host that the available path MTU is smaller than it actually is.

If the host accepts the message, it may reduce the size of subsequent packets.

This can potentially degrade performance or cause unnecessary packetization overhead.

However, IPv6 includes an important limitation: the reported MTU must not be used to reduce the IPv6 path MTU below 1280 bytes.

In addition, implementations should validate ICMPv6 error messages against the communication they refer to.

For example, an ICMPv6 error message normally includes part of the packet that triggered the error.

This information can help the receiving host determine whether the message corresponds to an existing communication flow.

The security objective is to prevent forged messages from unnecessarily influencing legitimate traffic while preserving the functionality of Path MTU Discovery.

### Router Advertisements and Neighbor Discovery

Another important group of ICMPv6 messages is used by Neighbor Discovery.

Router Solicitation, Router Advertisement, Neighbor Solicitation, Neighbor Advertisement, and Redirect messages all belong to ICMPv6.

These messages support essential local network operations, but they also introduce security risks when an attacker has access to the same Layer 2 segment.

For example, an unauthorized device may send Router Advertisements and attempt to influence the default gateway selection of other hosts.

Similarly, forged Neighbor Advertisements may be used to manipulate address resolution information.

These attacks are especially relevant because they can occur within a VLAN, where traditional perimeter firewalls may not inspect the traffic.

I will explore these threats in more detail in the next post, which focuses specifically on Neighbor Discovery security.

For now, the important point is that ICMPv6 filtering needs to account for the role of these messages in local network operation.

### ICMPv6 Redirect Messages

ICMPv6 Redirect messages are another interesting example.

A router may send a Redirect message to inform a host that a better first-hop path exists for a particular destination.

Under legitimate circumstances, this can improve forwarding efficiency.

However, forged Redirect messages may be used to influence a host’s forwarding behavior.

An attacker on the local network may attempt to convince a host to send traffic through an unintended next hop.

IPv6 implementations perform several validity checks before accepting Redirect messages, but the feature still deserves consideration in security policies.

In environments where Redirect messages are not required, administrators may choose to disable their generation or acceptance where supported.

The correct decision depends on the network design and the behavior of the operating systems involved.

### ICMPv6 Filtering at Network Boundaries

One of the most important lessons from this topic is that ICMPv6 filtering should be based on message type, scope, and operational purpose.

For example, Packet Too Big messages are important for communication across routed networks.

Neighbor Discovery messages, on the other hand, are primarily relevant to local-link communication and should not be forwarded across routers as ordinary Internet traffic.

A firewall should therefore distinguish between ICMPv6 messages that are necessary for end-to-end communication and those that are only meaningful within a local network.

RFC 4890 provides useful recommendations for filtering ICMPv6 traffic at network boundaries.

The following table summarizes some general considerations.

| ICMPv6 Message | General Security Consideration |
| --- | --- |
| Destination Unreachable | Permit legitimate error reporting |
| Packet Too Big | Essential for Path MTU Discovery |
| Time Exceeded | Useful for diagnostics and error reporting |
| Parameter Problem | Supports reporting of packet processing errors |
| Echo Request/Reply | Apply policy-based filtering or rate limiting |
| Router Advertisement | Restrict to authorized routers on local links |
| Neighbor Solicitation/Advertisement | Permit legitimate local-link operation |
| Redirect | Evaluate whether required by the network design |
| MLD Messages | Handle according to multicast requirements |

These are general principles rather than universal firewall rules.

The appropriate policy depends on whether the device is a host firewall, an enterprise perimeter firewall, an access switch, or a router protecting its own control plane.

### Control Plane Protection

Routers and switches may process certain ICMPv6 packets directly on their CPUs.

Under normal conditions, this is necessary for protocol operation.

However, an attacker generating excessive ICMPv6 traffic may attempt to consume control plane resources.

Control Plane Policing (CoPP) can help protect network infrastructure by limiting the rate of selected traffic classes.

For example, a router may apply rate limits to excessive Echo Requests destined for its own addresses.

However, rate limiting essential Neighbor Discovery messages too aggressively can cause connectivity problems.

This is why CoPP policies should distinguish between different ICMPv6 functions rather than treating all ICMPv6 traffic as a single category.

From an operational perspective, I would also monitor control plane counters and dropped packet statistics to verify that protection policies are not interfering with legitimate communication.

### Final Thoughts

ICMPv6 is one of the clearest examples of why IPv6 security requires an understanding of the protocol rather than simply copying IPv4 security practices.

The same protocol that supports troubleshooting also provides essential functions such as Neighbor Discovery, Router Discovery, and Path MTU Discovery.

Blocking ICMPv6 indiscriminately can break normal network operation, while allowing all messages without appropriate controls may introduce unnecessary risks.

From my perspective, the correct approach is selective filtering, appropriate rate limiting, and a clear understanding of which messages are required in different parts of the network.

In the next post, I will explore Neighbor Discovery Protocol security in more detail, including rogue Router Advertisements, Neighbor Advertisement spoofing, Duplicate Address Detection attacks, and Neighbor Cache Exhaustion.
