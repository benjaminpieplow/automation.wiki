# Networking Doctrine
I've been putting off writing this documentation since College; Here is how I build and scale networks.

SARCASM (Sire Admin's Reasonably Configurable Address Space Multiplexer) was a framework I drafted in college to help bring some predictability to the homelab networks we were building, with the intent to introduce structure and reduce collisions. It worked well enough that I never really considered revising it and have continued building on this standard. It started as an Excel doc dividing 10.0.0.0/8, and grew from there, moving towards a limited-scope dual-stack of IPv6, which (I stress), solves *all* the problems that lead to the creation of SARCASM.

The key requirements of SARCASM are:
* allow two previously disconnected networks within its administrative scope to seamlessly connect without any NAT-tricks
* 3 administrative tiers; Supersite, Subsite, Network (previously Entity, Microsite, Subnet)

# General Ranges
SARCASM "eats" all 3 major network ranges, giving each one a scope.

* `10.0.0.0/8` are "global routed" networks, and _must_ be unique across the entire administrative scope. SARCASM-compliant routers _must_ route these to their destination.
* `172.16.0.0/16` are "local routed" networks, they _must_ be unique to a Microsite and _may_ be unique to an entity. SARCASM-compliant routers _may_ route these at the discretion of the site administrator.
* `192.168.0.0/16` are "not routed" networks. SARCASM-compliant routers _should_ be able to discard these.

# Administrative Tiers
Each tier delegates administration of its networks, outlying responsibilities and providing guidelines to ensure easy collaboration. Of the 32 bit address 10.0.0.0,
* 8 bits are consumed by the "10"
* 6 bits define the Supersite
* 4 bits define the Subsite
* 4 bits define the Network

## Supersites
The `/8` network is split into 64 `/14` ranges, each assignable to an organization or autonomous system called a Supersite. Each Supersite has a local administrator, responsible for the organization of Subsites within their Supersite. The Supersite must be able to route traffic to all (accessible) endpoints inside the supersite's sub-sites, and must be able to route to other supersites through gateway routers using a mesh protocol.

## Subsites
The `/14` Supersite is split into 16 `/18` Subsites. Subsites may have a dedicated administrator, or may fall into the domain of the Supersite admin. Subsites target physical locations within an organization, or staging environments with easily mirrored (firewall, routing) infrastructure. Subsites are typically connected via a hub-and-spoke architecture.

## Networks
A `/18` Subsite is split into 16 `/18` Networks. Networks define predictable ranges of devices within sites where certain client types can be found (note: they are not to be confused with link-layer broadcast domains, and may span/combine multiple broadcast domains). Relative to their position in the site, these clients are,

0. Routers, P2P links, Loopbacks, etc.
1. Infrastructure control plane elements (Hypervisor, NAS, SDN controller)
2. Servers
3. Internal Clients
4. Guest Clients
5. IoT devices
6. Mobile/VPN clients
7. Miscellaneous

The remaining 8 Networks are also available for the jurisdictional administrator to configure as needed.