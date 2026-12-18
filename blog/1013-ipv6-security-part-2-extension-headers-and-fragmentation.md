---
wordpress_id: 1013
title: "IPv6 Security – Part 2: Extension Headers and Fragmentation"
date: "2026-12-17T23:32:50"
url: "https://networkpuzzles.com/2026/12/17/ipv6-security-part-2-extension-headers-and-fragmentation/"
---

In the first part of this series, I introduced some of the fundamental security considerations of IPv6 and explained why securing an IPv6 network requires more than simply applying existing IPv4 security policies.

One of the topics that I found particularly interesting while studying IPv6 Security through the RIPE NCC Academy was how IPv6 handles optional protocol information and packet fragmentation.

At first glance, Extension Headers may seem like a relatively small implementation detail. However, they can have significant implications for firewalls, intrusion detection systems, and network devices responsible for inspecting traffic.

### Understanding IPv6 Extension Headers

Unlike IPv4, where optional information can be included in the IP header itself, IPv6 uses a fixed-size 40-byte base header.

Additional information is carried in separate Extension Headers, which may appear between the IPv6 header and the upper-layer protocol.

Each header identifies the next header in the sequence through its Next Header field.

For example, an IPv6 packet might contain:

**IPv6 Header → Destination Options Header → TCP Header → Application Data**

This design makes the IPv6 base header simpler and allows optional functionality to be handled separately.

However, it also introduces an important consideration for security devices.

A firewall cannot always assume that the TCP or UDP header immediately follows the IPv6 base header.

Instead, it may need to examine the Extension Header chain to identify the upper-layer protocol and apply the appropriate filtering policy.

![](https://i0.wp.com/networkpuzzles.com/wp-content/uploads/2026/11/image-21.png?resize=742%2C654&ssl=1)
### Common IPv6 Extension Headers

Several Extension Headers are defined for IPv6, each serving a different purpose.

| Extension Header | Next Header Value | Purpose |
| --- | --- | --- |
| Hop-by-Hop Options | 0 | Information that may require processing by nodes along the path |
| Routing Header | 43 | Carries IPv6 routing-related information |
| Fragment Header | 44 | Supports source fragmentation |
| Authentication Header (AH) | 51 | Provides IPsec integrity and authentication services |
| Encapsulating Security Payload (ESP) | 50 | Provides IPsec security services |
| Destination Options | 60 | Carries information for designated destination nodes |

Not all of these headers are commonly encountered in ordinary enterprise traffic.

For example, many applications operate without any Extension Headers, while other environments may rely on them for specific networking functions.

From a security perspective, the challenge is determining which headers are necessary and how network devices should handle packets containing them.

### Security Challenges with Extension Headers

One of the main concerns with IPv6 Extension Headers is that they can complicate packet inspection.

Imagine a firewall configured to permit TCP port 443 while denying other traffic.

With a simple IPv6 packet, the firewall can locate the TCP header immediately after the IPv6 base header.

However, if the packet contains several Extension Headers, the firewall must process the header chain before it can identify the TCP destination port.

Some network devices have hardware limitations on how deeply they can inspect packets or how many Extension Headers they can process.

An attacker may attempt to exploit these limitations by constructing packets with unusually long or complex Extension Header chains.

Depending on the device and its configuration, such packets may be dropped, punted to the CPU, or handled differently from ordinary traffic.

This creates potential opportunities for inspection evasion or resource exhaustion.

The important point is that the presence of an Extension Header is not automatically malicious. The security concern comes from how the network infrastructure processes it.

### Hop-by-Hop Options Header

The Hop-by-Hop Options Header deserves particular attention because it is associated with information that may need to be examined by nodes along the packet’s path.

Historically, processing this header has created performance challenges for some routers.

While ordinary packets can often be forwarded entirely in hardware, certain packets containing Hop-by-Hop Options may require additional processing.

If an attacker generates large amounts of traffic containing such headers, the result could be excessive CPU utilization on affected devices.

However, modern IPv6 specifications do not require every router to process Hop-by-Hop Options in every packet. Processing behavior depends on implementation and configuration.

From an operational perspective, I would avoid assuming that Hop-by-Hop Options are either universally supported or universally blocked.

Instead, their handling should be understood and tested on the actual network platforms being used.

### Routing Headers

IPv6 Routing Headers allow certain routing-related information to be carried within a packet.

One historical example is the Type 0 Routing Header (RH0).

RH0 allowed a sender to specify intermediate destinations, but its design introduced security concerns, including the possibility of traffic amplification through repeated traversal of selected nodes.

Because of these risks, RH0 was deprecated by RFC 5095.

However, this does not mean that every IPv6 Routing Header is obsolete or insecure.

Other Routing Header types are used for legitimate purposes, including Segment Routing over IPv6 (SRv6).

The correct security approach is therefore to distinguish between supported, required Routing Header types and those that are deprecated or unauthorized.

### IPv6 Fragmentation

Fragmentation is another area where IPv6 behaves differently from IPv4.

In IPv4, routers may fragment packets when necessary, unless fragmentation is prohibited.

In IPv6, intermediate routers do not fragment packets.

Instead, fragmentation is performed by the source node, using the IPv6 Fragment Header.

When a packet is too large for the path, an intermediate router discards it and sends an ICMPv6 Packet Too Big message to the source.

The source can then adjust the packet size, typically through Path MTU Discovery.

This makes ICMPv6 an essential part of normal IPv6 operation.

Blocking Packet Too Big messages can interfere with Path MTU Discovery and cause legitimate communication to fail.

### How IPv6 Fragmentation Works

When an IPv6 source needs to fragment a packet, it divides the fragmentable portion into smaller fragments.

Each fragment carries a Fragment Header containing information such as the Fragment Offset, Identification value, and More Fragments flag.

The destination uses this information to reassemble the original packet.

Unlike IPv4, intermediate IPv6 routers do not perform reassembly.

Although this design simplifies forwarding behavior, fragmentation introduces additional challenges for security devices.

For example, a firewall may receive fragments that do not individually contain enough information to identify the upper-layer protocol.

If the firewall cannot properly associate fragments with the original packet, applying consistent filtering policies becomes more difficult.

### Fragmentation-Based Security Attacks

One concern involves attackers attempting to hide transport-layer information from security devices.

For example, an attacker might construct fragmented packets so that the information required for filtering is not available where the firewall expects it.

Historically, such techniques have been used to bypass poorly implemented packet inspection mechanisms.

RFC 7112 addresses an important part of this problem by requiring the complete IPv6 header chain to appear in the first fragment.

Another concern is overlapping fragments.

In an overlapping-fragment attack, multiple fragments contain overlapping portions of the original packet.

Different interpretations of the overlapping data could potentially allow a firewall and destination host to reconstruct different packet contents.

IPv6 addresses this issue by requiring overlapping fragments to be rejected rather than reassembled.

These rules reduce opportunities for fragmentation-based evasion, but security devices still need to implement them correctly.

### Fragmented Neighbor Discovery Packets

Fragmentation also has implications for Neighbor Discovery security.

As discussed in the previous post, IPv6 depends on ICMPv6 for several essential local network functions.

Historically, attackers could attempt to use fragmented Neighbor Discovery messages to bypass certain implementations of Router Advertisement Guard.

The idea was to hide the relevant ICMPv6 message information from devices that inspected only part of the packet.

RFC 6980 addresses this problem by prohibiting the use of IPv6 fragmentation with Neighbor Discovery messages covered by that specification.

RFC 7113 also provides implementation guidance for RA Guard, including handling packets that attempt to evade inspection through Extension Headers or fragmentation.

This is a good example of why security mechanisms must understand the protocol they are protecting.

Simply matching a particular ICMPv6 message type is not always sufficient if the device cannot reliably locate that message within the packet.

### Filtering Extension Headers and Fragments

When designing IPv6 security policies, I would avoid treating all Extension Headers as inherently dangerous.

Some are necessary for legitimate networking functions, while others may be unnecessary in a particular environment.

A practical approach is to understand which Extension Headers are expected, verify that the network devices can process them correctly, and apply filtering policies accordingly.

For example, a network that does not use SRv6 may have no operational reason to accept certain Routing Header types across specific security boundaries.

Similarly, a firewall should be able to identify malformed header chains and reject packets that violate IPv6 fragmentation requirements.

The following table summarizes some important considerations.

| Security Concern | Recommended Approach |
| --- | --- |
| Excessive Extension Header chains | Apply platform-supported inspection limits and filtering |
| Deprecated Routing Header types | Reject unsupported or prohibited types |
| Hop-by-Hop processing overload | Evaluate hardware behavior and apply appropriate protection |
| Overlapping fragments | Reject overlapping fragments |
| Incomplete header chain in first fragment | Enforce RFC 7112 requirements |
| Fragmented Neighbor Discovery | Enforce RFC 6980 requirements |
| Fragment-based inspection evasion | Use IPv6-aware firewalls and validate fragment handling |

One thing I would pay particular attention to is the difference between hardware forwarding and CPU processing.

A device may support IPv6 Extension Headers according to its documentation, but that does not necessarily mean every possible header combination is processed at line rate.

For production networks, it is worth understanding these limitations before introducing policies that depend on deep packet inspection.

### Final Thoughts

IPv6 Extension Headers and fragmentation demonstrate how protocol flexibility can introduce additional security considerations.

The fixed-size IPv6 base header simplifies certain aspects of packet forwarding, but optional headers and fragmentation can make traffic inspection more complex.

What I find particularly important is that many of these risks are related to implementation behavior rather than fundamental weaknesses in IPv6 itself.

A correctly implemented firewall or router should be able to handle supported Extension Headers and enforce the relevant fragmentation rules.

However, differences in hardware capabilities, inspection depth, and security policies can still create operational challenges.

From a network architecture perspective, I believe the best approach is to understand which IPv6 features are actually required, apply appropriate filtering, and verify how the infrastructure behaves when it receives unusual or malformed packets.

In the next post, I will explore ICMPv6 Security and explain why filtering ICMPv6 requires a different approach from traditional ICMP filtering in IPv4 networks.
