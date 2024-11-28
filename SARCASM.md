# Networking Doctrine
I've been putting off writing this documentation since College. Here is how I build and scale networks. SARCASM (Sire Admin's Reasonably Configurable Address Space Multiplexer) was a framework I drafted in college to help bring some predictability to the homelab networks we were building witht he intent to introduce structure and reduce collisions, and it worked well enough that I never really considered revising it. It started as an Excel doc dividing 10.0.0.0/8, and grew from there, moving towards a limited-scope dual of IPv6, which I stress, solves *all* of these problems.

One key requirement of SARCASM was to allow two previously disconnected networks within its administrative scope to seamlessly connect without any NAT-tricks. 

# General Ranges
SARCASM "eats" all 3 major network ranges, giving each one a scope.

* `10.0.0.0/8` are "global routed" networks, and _must_ be unique across the entire administrative scope. SARCASM-compliant routers _must_ route these to their destination.
* `172.16.0.0/16` are "local routed" networks, they _must_ be unique to a Microsite and _may_ be unique to an entity. SARCASM-compliant routers _may_ route these at the discretion of the site administrator.
* `192.168.0.0/16` are "not routed" networks. SARCASM-compliant routers _should_ be able to discard these.