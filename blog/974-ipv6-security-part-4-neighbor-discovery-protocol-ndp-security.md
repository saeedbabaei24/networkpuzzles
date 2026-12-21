---
wordpress_id: 974
title: "IPv6 Security – Part 4: Neighbor Discovery Protocol (NDP) Security"
date: "2026-12-19T10:23:50"
url: "https://networkpuzzles.com/2026/12/19/ipv6-security-part-4-neighbor-discovery-protocol-ndp-security/"
---

In the previous post, I explored ICMPv6 security and explained why ICMPv6 plays such an important role in normal IPv6 operation.

One of the most interesting examples of this dependency is the Neighbor Discovery Protocol (NDP).

NDP is responsible for several fundamental functions that IPv4 networks typically handle through a combination of ARP, ICMP, and other mechanisms.

While studying IPv6 Security through the RIPE NCC Academy, I found NDP particularly interesting because it demonstrates how essential network functions can also introduce security risks when they are not properly protected.

For this part of the series, I want to explore how Neighbor Discovery works, how attackers may abuse it, and what network engineers can do to reduce these risks.

### Understanding Neighbor Discovery

Neighbor Discovery is defined in RFC 4861 and uses ICMPv6 messages to support communication between devices on the same IPv6 link.

It performs several important functions, including discovering neighboring devices, identifying routers, resolving link-layer addresses, and detecting whether neighbors remain reachable.

Unlike IPv4 ARP, NDP is built directly on ICMPv6.

This means that security policies affecting ICMPv6 can also influence basic IPv6 connectivity.

For example, when an IPv6 host wants to communicate with another device on the same subnet, it needs to determine the destination’s link-layer address.

Instead of sending an ARP Request, the host sends an ICMPv6 Neighbor Solicitation message.

The destination responds with a Neighbor Advertisement containing the relevant information.

This process allows the host to populate its Neighbor Cache and forward packets to the correct destination.

### Important NDP Messages

Neighbor Discovery uses five primary ICMPv6 message types.

| ICMPv6 Type | Message | Purpose |
| --- | --- | --- |
| 133 | Router Solicitation (RS) | Requests information from IPv6 routers |
| 134 | Router Advertisement (RA) | Advertises routers, prefixes, and configuration information |
| 135 | Neighbor Solicitation (NS) | Performs address resolution and reachability checks |
| 136 | Neighbor Advertisement (NA) | Provides address resolution information |
| 137 | Redirect | Informs a host about a better first-hop path |

These messages are fundamental to IPv6 operation.

However, because they are exchanged on local network segments, an attacker with access to the same Layer 2 network may attempt to manipulate them.

This creates security challenges that are particularly relevant in enterprise campus networks, wireless environments, and shared access networks.

### Rogue Router Advertisement Attacks

One of the most well-known NDP attacks involves unauthorized Router Advertisements.

In a normal IPv6 network, routers send RA messages to advertise information such as the default router, available IPv6 prefixes, and certain address configuration parameters.

Hosts use this information to configure their IPv6 connectivity.

Now imagine an attacker connecting a laptop to an enterprise VLAN and sending malicious Router Advertisements.

The attacker may advertise itself as an IPv6 default router.

Depending on the host configuration and the advertised router preferences, some hosts may begin forwarding traffic through the attacker’s device.

This could allow the attacker to intercept traffic, disrupt connectivity, or redirect communication.

Another possibility is advertising incorrect network prefixes or configuration information, causing hosts to generate unintended IPv6 addresses.

These attacks are particularly interesting because they may occur even in networks where administrators have not intentionally deployed IPv6.

If IPv6 is enabled on endpoints and the access layer does not restrict unauthorized Router Advertisements, an attacker may still be able to influence host behavior.

![](https://i0.wp.com/networkpuzzles.com/wp-content/uploads/2026/11/image-8.png?resize=753%2C628&ssl=1)
![](https://i0.wp.com/networkpuzzles.com/wp-content/uploads/2026/11/image-9.png?resize=742%2C583&ssl=1)
### Mitigating Rogue Router Advertisements

One of the most common defenses is RA Guard.

RA Guard allows switches to identify ports where Router Advertisements are expected and restrict RA messages received from unauthorized ports.

For example, ports connected to legitimate routers may be trusted, while ordinary access ports connected to workstations should not be allowed to originate Router Advertisements.

However, RA Guard is not a complete solution by itself.

Historically, attackers have attempted to bypass certain RA Guard implementations using IPv6 Extension Headers or fragmentation.

RFC 7113 provides implementation guidance to address these concerns.

For this reason, it is important to verify that the switching platform correctly inspects IPv6 packets and enforces the intended policy.

### Neighbor Advertisement Spoofing

Another important attack involves forged Neighbor Advertisements.

In IPv6, devices maintain a Neighbor Cache containing information about neighboring IPv6 addresses and their corresponding link-layer addresses.

An attacker may attempt to manipulate these entries by sending forged Neighbor Advertisements.

For example, an attacker could claim that the IPv6 address of a legitimate gateway is associated with the attacker’s MAC address.

If the receiving host accepts the forged information, traffic intended for the gateway may be redirected toward the attacker.

This creates the possibility of a man-in-the-middle attack.

Alternatively, the attacker may advertise incorrect link-layer information to disrupt communication.

The underlying concept is similar to ARP spoofing in IPv4 networks, but the mechanism is based on ICMPv6 Neighbor Discovery messages.

### Mitigating Neighbor Advertisement Spoofing

Protecting against this type of attack requires mechanisms that validate the relationship between IPv6 addresses, MAC addresses, and network attachment points.

Depending on the switching platform, IPv6 snooping, source validation, and Neighbor Discovery inspection features may help identify or restrict unauthorized address bindings.

However, the exact capabilities and feature names vary between vendors.

It is also important to understand that simply enabling RA Guard does not prevent every Neighbor Advertisement spoofing attack.

RA Guard focuses on Router Advertisements, while other First-Hop Security mechanisms may be needed to protect additional Neighbor Discovery functions.

### Duplicate Address Detection Attacks

Duplicate Address Detection (DAD) is another important part of IPv6 address configuration.

Before assigning a unicast IPv6 address to an interface, a host normally checks whether that address is already in use on the local link.

It does this by sending a Neighbor Solicitation message for the tentative address.

If another device indicates that the address is already being used, the host should not assign it.

This mechanism helps prevent duplicate IPv6 addresses.

However, it can also be abused.

An attacker may respond to DAD probes and falsely claim that the requested address is already in use.

As a result, a legitimate host may fail to configure its IPv6 address.

This can create a denial-of-service condition, particularly if the attacker repeatedly interferes with address configuration.

DAD attacks demonstrate how an attacker can disrupt IPv6 connectivity without necessarily intercepting user traffic.

### Neighbor Cache Exhaustion

Neighbor Cache Exhaustion is another important IPv6 security concern.

IPv6 routers maintain Neighbor Cache entries for directly connected destinations.

When a router needs to forward traffic toward an IPv6 address on a connected subnet and does not already know the destination’s link-layer address, it may initiate Neighbor Discovery.

Now consider a router connected to the following subnet:

**2001:db8:100::/64**

An attacker sends packets toward a large number of randomly selected IPv6 addresses within that subnet.

Most of these addresses may not exist.

Nevertheless, the router may attempt to resolve them by sending Neighbor Solicitation messages and maintaining incomplete Neighbor Cache entries.

Because a /64 subnet contains an enormous number of possible addresses, the attacker can continuously generate new destinations.

This may consume CPU resources, memory, or Neighbor Cache capacity.

In some situations, legitimate devices may experience connectivity problems because the router is spending resources attempting to resolve nonexistent destinations.

What makes this attack particularly interesting is that it may be triggered remotely if the targeted subnet is reachable through the network.

RFC 6583 discusses the operational implications of this behavior.

### Mitigating Neighbor Cache Exhaustion

Mitigation depends on the capabilities of the routing platform and the network architecture.

Routers may support limits on incomplete Neighbor Cache entries, rate limiting of Neighbor Discovery processing, or other mechanisms to protect control plane resources.

Addressing design can also help.

For example, routing large unused address ranges toward a directly connected network may expose the router to unnecessary address resolution attempts.

More-specific routing and discard routes for unused portions of the address space can reduce this exposure in appropriate designs.

However, these controls need to be implemented carefully to avoid affecting legitimate hosts.

### Secure Neighbor Discovery (SEND)

Secure Neighbor Discovery (SEND), defined in RFC 3971, was developed to provide cryptographic protection for certain Neighbor Discovery operations.

SEND introduces mechanisms such as Cryptographically Generated Addresses (CGAs) and digital signatures to help authenticate Neighbor Discovery messages.

In theory, this can reduce the risk of spoofed Neighbor Discovery information.

However, SEND has seen limited deployment in typical enterprise networks.

One reason is the complexity of implementing and managing the required cryptographic mechanisms.

Another is the limited support across common operating systems and network devices.

As a result, most enterprise environments rely more heavily on access-layer security controls, segmentation, and platform-specific First-Hop Security features.

SEND remains an important part of the IPv6 security architecture, but it is not commonly the primary defense in production networks.

### First-Hop Security in Enterprise Networks

From an enterprise network perspective, Neighbor Discovery security should be considered part of access-layer design.

A traditional perimeter firewall cannot necessarily protect hosts from malicious NDP traffic originating on the same VLAN.

This is why access switches play an important role.

Depending on the platform, features such as RA Guard, DHCPv6 Guard, IPv6 snooping, and source validation can help reduce the risk of unauthorized control traffic.

However, these features should be implemented according to the actual network topology.

For example, a port connected to a legitimate router has different requirements from a port connected to an ordinary workstation.

Similarly, hypervisors, downstream switches, and other infrastructure devices may require additional consideration.

Blindly applying the same security policy to every switch port can cause operational problems.

### Final Thoughts

Neighbor Discovery is one of the most important components of IPv6.

It supports essential functions such as address resolution, router discovery, neighbor reachability detection, and Duplicate Address Detection.

At the same time, its reliance on local-link ICMPv6 messages creates opportunities for attackers who gain access to a network segment.

Rogue Router Advertisements can influence default gateway selection, forged Neighbor Advertisements can manipulate address resolution, and DAD attacks can prevent legitimate hosts from configuring addresses.

Neighbor Cache Exhaustion demonstrates another important risk: even normal protocol operations can become a denial-of-service vector when an attacker forces network devices to consume excessive resources.

From my perspective, the most important lesson is that IPv6 security must extend beyond the network perimeter.

Access-layer controls, appropriate segmentation, and a clear understanding of Neighbor Discovery behavior are essential for protecting enterprise IPv6 networks.

In the next post, I will explore SLAAC and DHCPv6 security, including rogue DHCPv6 servers, address configuration attacks, and the privacy implications of different IPv6 address allocation methods.
