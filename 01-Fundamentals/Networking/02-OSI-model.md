# OSI Model

**Breadcrumbs:** [Home](../../README.md) > [Fundamentals](../README.md) > [Networking](README.md) > OSI Model

1. [Core Idea](#core-idea)
2. [Seven Layers](#seven-layers)
3. [Data Flow](#data-flow)
4. [Stateful and Stateless](#stateful-and-stateless)
5. [Questions and Answers](#questions-and-answers)

---

## Core Idea

The **Open Systems Interconnection (OSI) model** divides network communication into seven layers. Each layer has a different job.

- A layer uses the service of the layer directly below it. That layer can use the layers below it in turn.
- A layer follows communication rules, called a **protocol**, that the corresponding layer on the other system can understand.
- A layer can change without changing other layers when the services and interfaces between them stay compatible.

---

## Seven Layers

| Layer | Name | What does it do? | Examples | Data unit |
| --- | --- | --- | --- | --- |
| 7 | Application | Provides network services used by applications. | HTTP, gRPC, FTP | Data |
| 6 | Presentation | Handles how data is represented so it can be understood. | Text encoding, serialization | Data |
| 5 | Session | Organizes and manages a conversation between applications. | Session establishment and recovery | Data |
| 4 | Transport | Delivers data between applications on different devices. | TCP, UDP | TCP segment or UDP datagram |
| 3 | Network | Addresses and routes data across networks. | IP, routers | Packet |
| 2 | Data Link | Transfers data over a link between neighboring devices. | Ethernet frames, MAC addresses, switches | Frame |
| 1 | Physical | Sends bits as signals over a medium. | Fiber-optic light, electrical signals, radio waves | Bits |

TCP provides reliable, ordered delivery. UDP sends datagrams without guaranteeing delivery or ordering. An IP address identifies a network destination. A MAC address identifies an interface for communication on a local link.

**TLS** secures communication through encryption and authentication. It is often associated with layers 5 or 6, but it does not fit neatly into a single OSI layer. In common internet applications, it operates between the application and transport layers.

---

## Data Flow

When sending data, the sender passes it down the layers. Layers can add information needed for their work. At the receiver, data moves up the layers, and each layer processes the information intended for it.

```text
Sender:   Data -> TCP segment -> IP packet -> Ethernet frame -> Bits
Receiver: Bits -> Ethernet frame -> IP packet -> TCP segment -> Data
```

This example uses TCP, IP, and Ethernet. With UDP, the transport-layer unit is a datagram instead of a TCP segment.

For more detail, see [The OSI Reference Model](../../05-Research-Papers/OSI-Model.md).

---

## Stateful and Stateless

**State** is information remembered from earlier communication. Protocols at different layers can handle state differently:

- A **stateful** protocol remembers information needed to continue an exchange. TCP keeps connection state, including information about which data has been sent and acknowledged.
- A **stateless** protocol does not require each request to depend on the server remembering previous requests. Each HTTP request contains the information needed to understand it.

This describes a protocol's behavior, not an entire layer. A layer can contain protocols or implementations that manage state differently.

---

## Questions and Answers

### How can HTTP be stateless when TCP is stateful?

They manage different things. TCP remembers the state of a connection so it can deliver data in order. HTTP does not require the server to remember earlier requests to understand a new request. For example, two HTTP requests can use the same TCP connection, but each request is understood on its own.

### Does HTTP always use TCP?

No. HTTP/1.1 and HTTP/2 commonly use TCP. HTTP/3 uses QUIC, a transport protocol built on UDP.

### How do Ethernet frames and IP packets change at a router?

An Ethernet **frame** carries an IP **packet** over a local link. The frame has source and destination MAC addresses for that link. Inside it, the IP packet has source and destination IP addresses for the end-to-end journey.

Consider a packet travelling from a sender through router A and router B to a receiver. If the links between them use Ethernet:

1. The sender puts the IP packet in a frame addressed from the sender's MAC address to router A's MAC address.
2. Router A receives the frame and removes it. It reads the IP destination to choose the next link.
3. Router A updates the IP packet's **time to live (TTL)**, a counter that limits how many routers the packet can pass. It then puts the packet in a new frame, addressed from router A's outgoing MAC address to router B's MAC address.
4. Router B repeats the process for the next link.

The Ethernet frame and its source and destination MAC addresses are replaced at each router. The IP source and destination addresses normally stay the same during forwarding, but the IP packet is not completely untouched: each router decreases its TTL. An IPv4 router also updates the IP header checksum, a value used to check the header for errors.

This example uses Ethernet on each link. Other link technologies use their own frames and may not use MAC addresses. A switch between routers normally forwards the Ethernet frame without replacing its source and destination MAC addresses. See [Data Link](01-Basic-terminologies.md#data-link).

Try this in [Packet Tracer](Cisco-Packet-Tracer/02-Router-Frame-and-Packet.md).

### Why do we need TCP if the data link layer can detect or recover from errors?

Data link recovery means retrying a frame that was corrupted or lost while crossing a local link. Whether this happens depends on the link technology:

- **Ethernet:** The receiver checks the frame for corruption and discards it if the check fails. Ethernet does not normally retransmit the frame.
- **Wi-Fi:** For many data frames, the receiver sends an acknowledgement when a frame arrives successfully. If the sender does not receive it, the sender can retransmit the frame, up to a retry limit. This can recover from temporary radio interference or a lost frame.

Neither can fix a cut cable or a connection that stays down. Retries need a working link.

TCP works between the two endpoints across the entire path. It uses acknowledgements and retransmits missing data, including data lost after an Ethernet frame was discarded. TCP also delivers data in order. If the path remains broken, TCP cannot deliver the data and the connection eventually fails.
