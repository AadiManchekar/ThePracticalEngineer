# 02 - Ethernet Frames and IP Packets Through Routers

**Breadcrumbs:** [Home](../../../README.md) / [Fundamentals](../../README.md) / [Networking](../README.md) / [Cisco Packet Tracer](README.md) / Ethernet Frames and IP Packets Through Routers

1. [Goal](#goal)
2. [Topology](#topology)
3. [Configuration](#configuration)
4. [Observe the Packet](#observe-the-packet)
5. [What Changes at Each Router?](#what-changes-at-each-router)

---

## Goal

Send a ping from one PC to another through two routers. Follow the request to see how each router replaces the Ethernet frame while forwarding the IP packet.

---

## Topology

Use two PCs and two Cisco 2911 routers. Connect the PCs to the routers with copper straight-through cables and connect the routers to each other with a copper crossover cable. Packet Tracer's automatic connection option can also select the cables.

```text
PC A              Router A                  Router B              PC B
192.168.10.10 --- G0/0  |  G0/1 -------- G0/0  |  G0/1 --- 192.168.30.10
                 192.168.10.1  192.168.20.1  192.168.20.2  192.168.30.1
```

Each connection uses a different IPv4 network. `/24` means the subnet mask is `255.255.255.0`.

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
| --- | --- | --- | --- | --- |
| PC A | FastEthernet0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| Router A | GigabitEthernet0/0 | `192.168.10.1` | `255.255.255.0` | Not needed |
| Router A | GigabitEthernet0/1 | `192.168.20.1` | `255.255.255.0` | Not needed |
| Router B | GigabitEthernet0/0 | `192.168.20.2` | `255.255.255.0` | Not needed |
| Router B | GigabitEthernet0/1 | `192.168.30.1` | `255.255.255.0` | Not needed |
| PC B | FastEthernet0 | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` |

A **default gateway** is the router a PC uses to reach a destination outside its local network.

![Topology with two PCs and two routers](images/router-frame-topology.png)

---

## Configuration

On each PC, open **Desktop > IP Configuration** and enter its address, subnet mask, and default gateway from the table.

On router A, open the **CLI** tab and enter:

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
ip route 192.168.30.0 255.255.255.0 192.168.20.2
end
```

On router B, enter:

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.20.2 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.30.1 255.255.255.0
no shutdown
exit
ip route 192.168.10.0 255.255.255.0 192.168.20.1
end
```

`no shutdown` enables an interface. Each `ip route` command adds a **static route**, telling a router which neighboring router to use to reach the remote PC's network. Both routes are needed so the ping request and reply can travel in opposite directions.

Wait for the connection indicators to turn green. From **Desktop > Command Prompt** on PC A, run `ping 192.168.30.10`. The first ping can time out while devices learn the MAC addresses they need. Repeat it and confirm that PC B replies.

---

## Observe the Packet

1. Switch to **Simulation** mode. In the event filters, select **ICMP**, the protocol used by ping. You can also select **ARP** to see how devices learn local MAC addresses.
2. Send another `ping 192.168.30.10` from PC A. Use **Capture/Forward** to move through the events.
3. Open an ICMP event at each device and inspect its inbound and outbound PDU details. A **PDU** is the data shown at a particular layer, such as an Ethernet frame or an IP packet.
4. Follow the request from PC A to PC B, not the reply in the opposite direction. Compare the Ethernet source and destination MAC addresses, IP source and destination addresses, and IPv4 TTL at each hop.

The actual MAC addresses are assigned to the interfaces in your simulation. Use `show interfaces` on each router and `ipconfig /all` on each PC to identify them.

![Simulation view of the ping request at router A](images/router-frame-inbound-outbound.png)

---

## What Changes at Each Router?

An Ethernet **frame** is the local envelope carrying the IP **packet**. The frame has MAC addresses for delivery on the current link. The packet inside has the IP addresses of PC A and PC B.

| Request link | Ethernet source MAC | Ethernet destination MAC | IP source | IP destination |
| --- | --- | --- | --- | --- |
| PC A to router A | PC A | Router A G0/0 | `192.168.10.10` | `192.168.30.10` |
| Router A to router B | Router A G0/1 | Router B G0/0 | `192.168.10.10` | `192.168.30.10` |
| Router B to PC B | Router B G0/1 | PC B | `192.168.10.10` | `192.168.30.10` |

Router A receives the first frame and removes its Ethernet envelope. It reads the destination IP address, chooses router B as the next hop, and puts the packet in a new Ethernet frame. Router B does the same for its link to PC B. The MAC addresses describe each local link, while the IP source and destination stay the same in this example.

The IP packet is not completely unchanged. Each router decreases its IPv4 **time to live (TTL)** by one. TTL limits how many routers a packet can pass. Each router also updates the IPv4 header checksum, which checks the IP header for errors. Compare the inbound and outbound TTL at each router. Packet Tracer may not show every field in every view.

![Inbound and outbound Ethernet and IP details](images/router-frame-comparison.png)