# The OSI Reference Model

**Breadcrumbs:** [Home](../README.md) > [Research Papers](README.md) > The OSI Reference Model

- **Paper:** [The OSI Reference Model (PDF)](https://inf.ufes.br/~zegonc/material/Redes_de_Computadores/The%20OSI%20Reference%20Model.pdf)
- **Authors:** John D. Day and Hubert Zimmermann
- **Published:** Proceedings of the IEEE, December 1983, vol. 71, no. 12, pp. 1334-1340

1. [Problem](#problem)
2. [Core Idea](#core-idea)
3. [How It Works](#how-it-works)
4. [Trade-offs](#trade-offs)
5. [Key Takeaways](#key-takeaways)

---

## Problem

In the 1970s, computer networks were growing, but computers from different vendors did not necessarily communicate in the same way. A computer needed to know how another system expected data to be sent and understood.

In 1978, the International Organization for Standardization (ISO) began work on standards for **Open Systems Interconnection (OSI)**. The goal was to help different systems communicate by following shared standards.

---

## Core Idea

The OSI reference model divides communication into seven **layers**. A layer is a group of related communication responsibilities. For example, one layer handles moving bits over a physical medium, while another handles delivery between the two communicating computers.

The model gives each layer a role and describes how layers work together. It provides a structure for developing communication standards. It does not require every computer to organize its internal code into seven separate pieces.

### Service and protocol

A **service** is what one layer offers to the layer above it on the same system. For example, a layer may offer to deliver data reliably. The layer above can use that service without needing to manage every detail of delivery itself.

A **protocol** is a set of rules used by communicating systems. It describes what messages to send and how to respond. For example, the receiver may send a confirmation after receiving data. If the sender does not receive that confirmation, it may send the data again.

The service is the capability offered locally. The protocol is the set of rules used to help provide it across the network. A layer can use the service of the layer below it to exchange protocol messages with the matching layer on another system.

---

## How It Works

### A message travels through the layers

Imagine one computer sending a message to another. In the model, the message moves down through the sender's layers, crosses the network, and moves up through the receiver's layers:

```text
Sender                                      Receiver
Application                                 Application
Presentation                                Presentation
Session                                     Session
Transport                                   Transport
Network                                     Network
Data Link                                   Data Link
Physical  ---- physical network ----        Physical
	Message moves down                 Message moves up
```

As data moves down, a layer can add information needed by the matching layer on the receiver. For example, that information might help the receiver recognize the order of pieces of data. As data moves up at the receiver, each layer processes the information intended for it and passes the relevant data upward.

Matching layers follow the same protocol, but they do not pass data directly to each other. The sender uses the layers below it to send data across the network. The receiver's lower layers then pass the data up to the matching layer.

### The seven layers

Read this table from top to bottom to follow the sender. The receiver processes the data in the opposite direction.

| Layer | What it does |
| --- | --- |
| 7. Application | Gives applications access to communication services. |
| 6. Presentation | Handles how data is represented so that the receiving system can interpret it. |
| 5. Session | Organizes the conversation between the communicating systems, including points where work can resume after an interruption. |
| 4. Transport | Handles delivery between the two communicating endpoints. It can provide reliable delivery when needed. |
| 3. Network | Handles the path data takes across networks, including forwarding through intermediate systems. |
| 2. Data Link | Handles data transfer over one link, including detecting or recovering from errors on that link. |
| 1. Physical | Transmits bits over a physical medium and defines the characteristics of the physical interface. |

For example, the sender's presentation layer prepares the message in a form the receiver can interpret. The transport layer handles delivery between the two computers. The network layer handles the path between them. The data link and physical layers handle transfer over each individual link along that path.

A **link** is a connection between neighboring devices. If data passes through an intermediate device, it travels over one link to reach that device and another link to leave it. Link-level work applies to each link. Transport-level work applies between the two communicating endpoints.

### Terms used in the paper

- An **entity** is an active part of a layer. Two entities at the same layer on different systems are called **peers**. They follow a protocol to communicate using the services of lower layers.
- A **service access point** is where an entity uses the service offered by the layer below it. An **address** identifies such a point. The paper also distinguishes an entity's **title**, which identifies the entity, from a **connection endpoint identifier**, which identifies a local endpoint of a connection.
- A **service data unit** is data passed from one layer to the layer below for transfer. A **protocol data unit** is the data a layer exchanges with its peer, including information needed by their protocol. A layer may split data into smaller units or combine units before passing them on.

### Connections and data transfer

A **connection** is a logical association between users of a service. In the connection-oriented approach described by the paper, the users establish a connection, transfer data, and then release it. A connection is a way to organize communication; it does not mean there is a separate physical cable between the users.

Depending on the service it provides, a layer may keep data in order, regulate how quickly it is sent, or recover from errors. Multiple higher-layer connections can share a lower-layer connection. A higher-layer connection can also use more than one lower-layer connection.

---

## Trade-offs

Dividing responsibilities into layers makes it easier to describe and develop parts of a communication system separately. A clear boundary lets a layer use a service without depending on every detail of how the layer below provides it.

Layers also introduce boundaries that must be defined and coordinated. The model aims to separate distinct responsibilities without creating more layers than necessary.

The paper also records work still open in 1983. These were gaps or questions at the time, not claims about the limits of modern networks:

- **Transfer and addressing:** sending data without first establishing a connection, improving naming, and delivering data to multiple recipients.
- **Other requirements:** security, voice and image traffic, relationships to other models, and precise descriptions of services and protocols.
- **Further standards:** fitting different networks into the lower layers, refining middle-layer services, and developing upper-layer and management standards.

---

## Key Takeaways

- The OSI model divides communication into seven groups of responsibilities.
- A service is offered to the layer above on the same system. A protocol defines rules for communication between peers.
- Data travels down the sender's layers, across the network, and up the receiver's layers.
- Data link work concerns one link. Transport work concerns delivery between endpoints across the path.
- The paper describes a framework for developing standards and records questions that remained open in 1983.