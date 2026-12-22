**Breadcrumbs:** [Home](../../README.md) > [Fundamentals](../README.md) > [Networking](README.md) > Networking Devices

- **Hub: Layer 1**
	- A hub repeats a signal received on one port to all its other ports. It does not read MAC addresses or choose a destination.
	- Connected devices share the same communication medium and use half duplex. If two devices transmit at the same time, their signals can collide.
- **Switch: Layer 2**
	- A switch connects devices on a local network. It reads a frame's destination MAC address and checks its MAC address table to decide which port should receive the frame. This is called **forwarding**, not routing.
	- The switch learns the table by recording source MAC addresses and the ports on which frames arrive. If it does not know the destination port, it sends the frame out the other ports in the same local network. Broadcast frames are also sent to the other ports in that network.
	- A switch port is where you plug in a cable. It can connect to a computer or to another switch. A computer connects using its network interface card (NIC). A switch port is also called an interface.
	- You can connect two switches using ordinary ports if you only need one local network. You do not need to configure VLANs for this. A **trunk port** is useful when the connection must carry multiple virtual LANs (VLANs), which are separate local networks on the same switches.
- **Router: Layer 3**
	- A router connects different IP networks. For each packet, it checks the destination IP address against its **routing table**, which tells it where to send traffic for different networks. The next hop might be another router or the destination device itself.
	- Devices on the same local network normally exchange frames directly through a switch, without routing through the router. A home router may include a built-in switch; its switch ports handle that local traffic at Layer 2, while its routing function operates at Layer 3.
	- Some routers can also inspect TCP or UDP port numbers for features such as filtering and port translation. Those features use Layer 4 information, but a router's main forwarding function is Layer 3.

---

## Questions

### Are a router, gateway, and default gateway the same?

Not exactly. A **router** forwards packets between IP networks. A **gateway** provides a path to another network or system. A **default gateway** is the router a device normally sends packets to when the destination is outside its local network and it has no more specific route. The default gateway is usually configured as the IP address of the router's local interface.

**A router can act as a gateway or a default gateway.**

### Do routers and gateways change ports when they perform NAT?

Yes. A router or gateway can use **port address translation (PAT)** to let multiple devices share one public IP address. PAT changes the outgoing packet's source IP address and, when needed, its source TCP or UDP port number. A port number identifies an application endpoint; it is not a physical port on the router.

For example, two computers can each use source port `50000` to connect to the same website on destination port `443`. The gateway gives both connections its public IP address, but can give them different source ports, such as `40001` and `40002`. It records the changes in a translation table. When replies arrive, it uses that table to send each reply to the correct computer and original port.

The website's destination port `443` stays the same in this example. The source port is not a universal number shared by every device, and changing it is not primarily about hiding it. PAT helps the gateway tell connections apart while they share a public IP address.

PAT is a form of **network address translation (NAT)**. NAT can also change an IP address without changing the port. These are configured features, not something every router or gateway does.
