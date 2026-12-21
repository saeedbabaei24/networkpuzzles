---
wordpress_id: 980
title: "IPv6 Security – Part 5: SLAAC and DHCPv6 Security"
date: "2026-12-20T11:33:00"
url: "https://networkpuzzles.com/2026/12/20/ipv6-security-part-5-slaac-and-dhcpv6-security/"
---

In the previous post, I explored Neighbor Discovery Protocol (NDP) security, including rogue Router Advertisements, Neighbor Advertisement spoofing, Duplicate Address Detection attacks, and Neighbor Cache Exhaustion.

For this part of my IPv6 Security series, I want to focus on how IPv6 hosts obtain their addresses and other network configuration parameters, and what can go wrong when these mechanisms are not properly secured.

Unlike IPv4, where DHCP is commonly responsible for assigning addresses and providing most network configuration information, IPv6 offers several different approaches.

A host may configure its own address through Stateless Address Autoconfiguration (SLAAC), obtain an address from a DHCPv6 server, or use a combination of both mechanisms.

This flexibility is one of the interesting aspects of IPv6, but it also creates security considerations that network engineers need to understand.

![](https://i0.wp.com/networkpuzzles.com/wp-content/uploads/2026/11/image-10.png?resize=742%2C669&ssl=1)
### Understanding SLAAC

Stateless Address Autoconfiguration allows an IPv6 host to configure an address without requiring a DHCPv6 server to assign it.

The process begins with Neighbor Discovery.

When an IPv6 host connects to a network, it can send a Router Solicitation message to discover available routers.

A router responds with a Router Advertisement containing information about the network.

Depending on the advertised Prefix Information Options, the host may generate its own IPv6 address using the advertised prefix.

For example, a router might advertise:

**2001:db8:100:10::/64**

A host can then generate an address within that prefix.

Before using the address, the host normally performs Duplicate Address Detection to check whether another device is already using it.

Once the address is configured and considered usable, the host can begin communicating over IPv6.

What makes SLAAC particularly interesting is that the router does not need to maintain a database of assigned addresses.

However, this also means that administrators cannot assume every IPv6 address was explicitly allocated by a central DHCP server.

### Security Risks of SLAAC

The most important security consideration with SLAAC is its dependency on Router Advertisements.

Hosts use information received through RA messages to determine which prefixes are available for autoconfiguration and which routers may serve as default gateways.

If an attacker gains access to the same Layer 2 segment, they may attempt to send unauthorized Router Advertisements.

For example, an attacker could advertise a different IPv6 prefix.

Depending on the host configuration, devices may begin generating addresses from that prefix.

An attacker could also advertise itself as a default router, potentially redirecting traffic through an unauthorized device.

These attacks do not require the attacker to compromise the legitimate router.

They exploit the fact that hosts rely on Router Advertisement information received on the local network.

This is why RA Guard and appropriate access-layer security policies are important in networks using SLAAC.

### Understanding DHCPv6

DHCPv6 provides another method for delivering IPv6 configuration information.

Unlike DHCPv4, DHCPv6 does not provide the default gateway through a standard DHCPv6 option.

IPv6 hosts normally learn about default routers through Router Advertisements.

This distinction is important because deploying DHCPv6 does not eliminate the need for Neighbor Discovery or Router Advertisement processing.

DHCPv6 can operate in different modes depending on the network design.

In stateful DHCPv6, the server assigns IPv6 addresses and maintains information about those assignments.

In stateless DHCPv6, hosts typically obtain their IPv6 addresses through SLAAC while using DHCPv6 to retrieve additional configuration parameters, such as DNS server information.

DHCPv6 also supports Prefix Delegation, which allows a router to request an IPv6 prefix for use on downstream networks.

This is particularly common in service provider environments.

### Router Advertisement Flags

Router Advertisements include two important flags associated with DHCPv6 behavior.

The Managed Address Configuration flag (M flag) indicates that hosts may use stateful DHCPv6 address configuration.

The Other Configuration flag (O flag) indicates that additional configuration information is available through DHCPv6.

However, these flags should not be interpreted as universal commands that force every operating system to behave identically.

Host implementations may differ in how they respond to RA flags and which DHCPv6 features they support.

For example, some operating systems do not support stateful DHCPv6 address assignment in the same way as others.

From a network engineering perspective, this means that DHCPv6 design should account for the actual endpoint operating systems in the environment.

Simply enabling the M flag does not guarantee that every client will obtain its IPv6 address through DHCPv6.

### Rogue DHCPv6 Server Attacks

One of the most important DHCPv6 security risks is the presence of an unauthorized DHCPv6 server.

Imagine an attacker connecting a device to an enterprise VLAN and running a DHCPv6 service.

When legitimate clients request configuration information, the attacker may attempt to respond with malicious parameters.

For example, the rogue server could provide unauthorized DNS resolver addresses.

If a client accepts this configuration, its DNS queries may be directed toward infrastructure controlled by the attacker.

This could create opportunities for traffic redirection, monitoring, or phishing.

However, the attacker cannot simply use DHCPv6 to advertise a default gateway in the same way that a rogue DHCPv4 server might.

In IPv6, default router discovery is handled through Router Advertisements.

An attacker attempting to influence both DNS configuration and default gateway selection may therefore combine rogue DHCPv6 responses with malicious Router Advertisements.

![](https://i0.wp.com/networkpuzzles.com/wp-content/uploads/2026/11/image-11.png?resize=751%2C631&ssl=1)
### DHCPv6 Guard

DHCPv6 Guard is an access-layer security mechanism designed to restrict unauthorized DHCPv6 server messages.

The general idea is similar to DHCP Snooping in IPv4 environments.

Switch ports connected to legitimate DHCPv6 infrastructure or relay devices may be permitted to receive server-side DHCPv6 messages.

Ports connected to ordinary endpoints should not be allowed to originate unauthorized DHCPv6 server responses.

This can reduce the risk of rogue DHCPv6 servers influencing client configuration.

However, DHCPv6 Guard does not replace RA Guard.

The two mechanisms protect different aspects of IPv6 configuration.

RA Guard focuses on unauthorized Router Advertisements, while DHCPv6 Guard focuses on unauthorized DHCPv6 server messages.

In enterprise environments, these mechanisms are often most effective when deployed together as part of a broader First-Hop Security design.

### DHCPv6 Prefix Delegation

Prefix Delegation is one of the most useful features of DHCPv6, particularly in ISP and service provider environments.

Instead of assigning only a single IPv6 address, a DHCPv6 server can delegate an entire prefix to a requesting router.

For example, an ISP may delegate the following prefix to a customer router:

**2001:db8:200:1000::/56**

The customer router can then divide this allocation into multiple /64 subnets for its internal networks.

This allows customers to use IPv6 across multiple LAN segments without requiring manual prefix configuration for each network.

However, Prefix Delegation also introduces security considerations.

Service providers need to ensure that delegated prefixes are associated with authorized customers and that routing policies prevent customers from advertising or using prefixes they do not own.

For example, a provider should not blindly accept traffic from a customer using arbitrary IPv6 source addresses outside the prefixes legitimately assigned or delegated to that customer.

Source Address Validation and appropriate subscriber binding mechanisms can help enforce these restrictions.

DHCPv6 authentication and authorization controls may also be relevant depending on the provider architecture, although their availability and deployment models vary.

### IPv6 Address Privacy

Another interesting aspect of IPv6 address configuration is privacy.

Historically, some IPv6 implementations generated interface identifiers using modified EUI-64, which could incorporate information derived from the interface’s MAC address.

This created privacy concerns because a stable interface identifier could potentially be used to correlate activity across networks.

Modern IPv6 implementations commonly support more privacy-conscious address generation methods.

RFC 7217 describes a mechanism for generating stable but semantically opaque interface identifiers.

These identifiers can remain stable within a particular network prefix without directly exposing the device’s MAC address.

RFC 8981 describes temporary IPv6 addresses intended to reduce the ability of external observers to correlate a device’s activity over time.

These addresses are particularly relevant for client devices that initiate outbound connections.

However, temporary addresses also introduce operational considerations.

For example, a single endpoint may use multiple IPv6 addresses over time.

This can make it more difficult to correlate firewall logs, flow records, and security events with a specific device.

From an enterprise security perspective, address privacy and operational visibility need to be considered together.

### Address Allocation and Network Monitoring

In IPv4 networks, administrators often rely on DHCP lease information to associate IP addresses with endpoints.

In IPv6 networks, this approach may not provide a complete picture.

A host using SLAAC may configure its own IPv6 addresses without receiving an address lease from a DHCPv6 server.

It may also use multiple addresses simultaneously, including link-local, stable global, and temporary global addresses.

As a result, security monitoring systems should not assume that DHCPv6 lease records contain every active IPv6 address.

Depending on the environment, information from Neighbor Discovery tables, switch bindings, endpoint management systems, authentication infrastructure, and network telemetry may be needed to identify devices accurately.

This becomes especially important during incident response.

If a security alert identifies a suspicious IPv6 address, administrators need a reliable way to determine which endpoint was using that address at the relevant time.

### Practical Security Considerations

When designing SLAAC and DHCPv6 security, I would focus on a few important principles.

First, Router Advertisements should originate only from authorized infrastructure.

Second, DHCPv6 server messages should be restricted to legitimate DHCPv6 servers and relay paths.

Third, address configuration mechanisms should be selected according to the requirements of the network and the capabilities of the endpoints.

For example, a campus network containing a mixture of operating systems may require a different configuration strategy from a controlled server environment.

Finally, security monitoring should account for the fact that IPv6 addresses are not always centrally assigned.

A well-designed IPv6 deployment should provide both reliable address configuration and sufficient visibility to support troubleshooting and incident response.

### Final Thoughts

SLAAC and DHCPv6 provide flexible mechanisms for configuring IPv6 networks.

SLAAC allows hosts to generate their own addresses using information received through Router Advertisements, while DHCPv6 can provide stateful address assignment, additional configuration parameters, and Prefix Delegation.

However, these mechanisms also create security considerations.

Rogue Router Advertisements can influence address configuration and default gateway selection, while unauthorized DHCPv6 servers may distribute malicious DNS or other configuration information.

Prefix Delegation requires appropriate authorization and source validation, particularly in service provider environments.

Privacy addressing introduces another important trade-off between reducing device tracking and maintaining operational visibility.

From my perspective, the most important lesson is that IPv6 address configuration should be treated as part of the security architecture rather than simply a connectivity feature.

In the next post, I will explore IPv6 First-Hop Security in more detail, including RA Guard, DHCPv6 Guard, IPv6 Snooping, and Source Guard.
