OSI Model
The OSI Model is a 7-layer conceptual model that standardizes how data is transmitted, with each layer performing a specific function in communication.
Layers 1–4 (Physical, Data Link, Network, Transport) handle data transmission from raw bit transfer to reliable end-to-end delivery using addressing and error control.

Devices
A hub operates at Layer 1 and blindly broadcasts incoming electrical signals to all ports without any addressing or filtering.
A switch operates at Layer 2 and intelligently forwards frames using MAC address tables to send data only to the intended device.
A multilayer switch operates at both Layer 2 and Layer 3, enabling it to perform switching and routing for VLAN traffic within a network.
A router operates at Layer 3 and routes packets between different networks using IP addresses and routing tables.

Addresses & Configuration
A MAC address is a 48-bit hexadecimal identifier (e.g., 00:1A:2B:3C:4D:5E) assigned to a network interface card for local communication.
The first 24 bits of a MAC address represent the OUI (manufacturer), while the last 24 bits uniquely identify the device.
An IPv4 address is a 32-bit logical address written in dotted decimal format (e.g., 192.168.1.1) used for network identification.
The network ID identifies the network portion of an IP address, while the host ID identifies the specific device within that network.
Private IP address ranges are reserved for internal use and are not routable on the public internet.
Subnet masks define how many bits are used for the network versus host portion and allow VLSM to allocate IP space efficiently.
A wildcard mask is the inverse of a subnet mask and is commonly used in routing protocols and access control lists.

Switches & Routers
Network topologies describe physical or logical layouts such as star, bus, and mesh, affecting performance and fault tolerance.
A MAC address table dynamically stores learned MAC addresses and associated ports to optimize frame forwarding.
A routing table stores destination networks and next-hop paths used by routers to forward packets.
The default gateway is the IP address of a router interface used to send traffic outside the local network.
Static routing requires manual route configuration, while dynamic routing uses protocols to automatically learn and update routes.
Wireless routing allows devices to connect through radio signals using a wireless router instead of physical cabling.
VLANs logically segment a network into separate broadcast domains to improve security and reduce traffic.

Wireless Networking Terms
SSID is the broadcasted name of a wireless network that users select to connect their devices.
An access point is a networking device that connects wireless clients to a wired network infrastructure.
A channel is a specific frequency band used by wireless signals, and overlapping channels can cause interference.
WPA2 is a secure wireless encryption standard that protects network data using AES encryption.
DHCP automatically assigns IP addresses, subnet masks, gateways, and DNS servers to devices on a network.

Commands
ipconfig displays a device’s current IP address, subnet mask, and default gateway information.
ipconfig /all provides detailed configuration including MAC address, DHCP server, and lease information.
ping uses ICMP echo requests to test connectivity and measure response time between devices.
tracert maps the path packets take to a destination by showing each hop along the route.
nslookup queries DNS servers to resolve domain names into IP addresses for network communication.

Protocols
ICMP is used for diagnostic and error reporting functions such as ping and unreachable messages.
ARP resolves IP addresses into MAC addresses so devices can communicate on a local network.
DHCP automates IP address assignment and reduces manual configuration errors.
HTTP is an application-layer protocol used for transferring web content between clients and servers.
RIPv2 is a dynamic routing protocol that uses hop count as a metric and supports classless routing.
OSPF is a link-state routing protocol that calculates the shortest path using cost and builds a complete network map.
IGP operates within a single autonomous system, while EGP operates between different autonomous systems.

Security
The CIA triad (Confidentiality, Integrity, Availability) forms the foundation of information security practices.
A firewall monitors and filters network traffic based on predefined security rules.
IDS detects and alerts on suspicious activity, while IPS actively blocks or prevents detected threats.
Packet Tracer Skills
PCs are connected to switches using Ethernet straight-through cables for standard network communication.
Switches connect to routers to allow communication between different networks or VLANs.
Routers connect to other routers using serial or Ethernet links to form larger networks.
Router interfaces must be enabled and configured with an IP address and subnet mask to function properly.
PCs must be configured with an IP address, subnet mask, and default gateway to communicate beyond their network.
A PDU simulation visually shows packet flow, while ping verifies real network connectivity.
Switch ports can be configured as access ports for a single VLAN or trunk ports to carry multiple VLANs.
A wireless router must be configured with an SSID and security settings before devices can join the network.
Troubleshooting
Start by identifying the problem and gathering details about what is not working.
Check the physical connections first, including cables, ports, power, and link lights.
Verify the device’s IP address, subnet mask, and default gateway settings.
Use ping to test whether devices can communicate with each other.
Use ipconfig or ipconfig /all to check the device’s network configuration.
Use tracert to see where traffic stops when trying to reach another network.
Check switch ports, VLAN assignments, and trunk/access port settings.
Check router interfaces to make sure they are enabled and configured correctly.
Review routing tables to confirm the network has a path to the destination.
Test one change at a time so you know what fixed the issue.
After fixing the problem, verify the network works and document what was changed.

