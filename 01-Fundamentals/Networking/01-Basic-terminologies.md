# Basic Networking Terminologies

**Breadcrumbs:** [Home](../../README.md) > [Fundamentals](../README.md) > [Networking](README.md) > Basic Networking Terminologies

1. [Basic Terminologies](#basic-terminologies)
2. [Data Flow](#data-flow)
3. [Network Devices](#network-devices)
4. [Data Link](#data-link)
5. [Network Topology](#network-topology)

---

## Basic Terminologies

- **Packets:** When a device sends data over a network, it can divide the data into smaller pieces called packets. The receiving device uses the information in those packets to process the data.

- **Delay**, also called **latency**, is the time data takes to travel from sender to receiver. For example, if a packet takes 40 milliseconds to reach the receiver, its one-way delay is 40 milliseconds.

- **Jitter:** The variation in packet delay. If packets take 40, 45, and 90 milliseconds, their delays vary, so the connection has jitter. A steady delay is not itself jitter. High jitter can make a voice or video call uneven because packets arrive at less predictable times.

- **Throughput:** The amount of data successfully delivered in a given time. It is often measured in bits per second. For example, delivering 50 million bits each second is a throughput of 50 megabits per second (Mbps).

- **Congestion:** When devices try to send more traffic through a link than it can handle, packets can wait in a queue. As the queue grows, delay can increase, and packets may be dropped if the queue fills. Higher throughput does not always mean higher delay: adding link capacity can increase throughput without increasing delay.

---

## Data Flow

A **channel** is a path used to carry data between devices. Data flow describes which direction devices can send data over that path.

### Simplex

In **simplex** communication, data travels in one direction only. One side sends and the other receives. The channel's capacity is used for that one direction.

For example, a traditional keyboard sends input to a computer, and a traditional monitor receives output from a computer. These examples describe the main data flow. Modern devices may also send control or status information in the opposite direction.

### Half Duplex

In **half duplex** communication, both devices can send and receive, but not at the same time. While one device sends, the other receives.

For example, people using walkie-talkies take turns speaking. If both speak at the same time on the same channel, they can interfere with each other.

### Full Duplex

In **full duplex** communication, both devices can send and receive at the same time. It is also called **duplex**.

For example, during a phone call, both people can speak and hear each other simultaneously.

---

## Network Devices

- **Switch:** Connects devices within a local network and forwards data to the appropriate device. For example, a switch can connect several computers in an office.
- **Router:** Connects different networks and forwards packets between them. For example, a home router connects the home network to an internet service provider's network.
- **Modem:** Short for **modulator-demodulator**. It converts digital data into signals suitable for a communication medium and converts received signals back into digital data. For example, a cable modem communicates over a cable provider's network.

One physical device can combine several of these functions. For example, a home internet device may include both a modem and a router.

---

## Data Link

A **data link** is the local connection used to transfer data between network devices. It can use a cable or a wireless signal; it is not the cable alone. The data link layer defines how devices use that local connection to exchange data.

For example, a computer can connect to a switch with an Ethernet cable, and the switch can connect to a router with another cable. Each cable is a physical link. The switch forwards Ethernet **frames**, which are units of data used on the local network, between its ports. The computer can send a frame addressed to the router through the switch; the switch normally forwards it without changing its source or destination MAC address.

---

## Network Topology

A **network topology** describes how devices and their connections are arranged. A **link** is a connection between two devices. A **port** is a connection point on a device.

### Mesh Topology

In a **full mesh**, every device has a direct link to every other device. If there are $N$ devices and each link supports full duplex communication:

- Each device needs $N - 1$ links and $N - 1$ ports.
- The network needs $N(N - 1) / 2$ links in total. Divide by two because each link connects two devices and would otherwise be counted twice.

For example, four devices need three links and three ports each, for a total of six links.

[Mesh topology image placeholder](Images/mesh-topology.png)

**Advantages**

- Each pair has its own link, so its traffic does not share that link with other pairs. The devices can use the link in both directions at the same time when it is full duplex.
- A failed link affects that direct connection, and troubleshooting can focus on the affected link. Other links remain available.

**Disadvantages**

- Each device needs many ports and cables. Cost and complexity grow quickly as devices are added.
- A dedicated link avoids sharing that particular link, but it does not prevent congestion elsewhere in the network or inside a device.

Because a full mesh is expensive, a network may use a **partial mesh**, where only some pairs have direct links. For a real-world virtual-network example, [AWS Transit Gateway peering](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-peering.html) lets customers connect pairs of transit gateways. A customer can create a full mesh among a small set of gateways by peering every pair. These are virtual connections, so the physical port and cable counts above do not apply directly.

### Star Topology

In a **star**, every device connects to one central device, such as a switch or hub. A hub repeats incoming signals to its other ports, while a switch can forward data to the appropriate port.

Each connected device needs one link to the center and normally one network port for that link. The central device needs enough ports for all connected devices.

[Star topology image placeholder](Images/star-topology.png)

- If one device's link fails, the other devices can still use their links.
- If the central switch or hub fails, devices connected through it cannot communicate through that star.
- Each device needs its own cable to the center, which increases cabling as the network grows.

### Bus Topology

In a **bus**, devices share one main cable, called the **backbone**. A device sends data onto that shared cable, where the other connected devices can receive it. They share the cable's capacity.

In some older coaxial cable networks, a connector called a **tap** pierced the cable's outer covering to make electrical contact with its metallic core. Other bus networks used different connectors, so not every bus connection requires piercing the cable. The ends of the cable need **terminators** to prevent signals from reflecting back along it.

[Bus topology image placeholder](Images/bus-topology.png)

- A bus can use less cable than separate links to a central device.
- A fault in the main cable or an improperly terminated end can disrupt communication for multiple devices.
- Because devices share the cable, simultaneous transmissions can interfere, and traffic can slow communication.

### Ring Topology

In a **ring**, each device connects to neighboring devices to form a closed loop. Data travels around the ring until it reaches its destination. The direction and rules for sending depend on the ring network's design.

A **repeater** receives a weakened signal and regenerates it so it can continue along the network. A ring device can perform this role as it passes a signal onward.

[Ring topology image placeholder](Images/ring-topology.png)

- A ring can control access to the shared path so devices take turns sending.
- In a simple ring, a device or link failure can interrupt the ring. Designs with a second ring or a bypass can provide an alternative path.