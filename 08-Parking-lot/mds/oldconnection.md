# Connections

**Breadcrumbs:** [Home](../../README.md) / [Parking Lot](../README.md) / mds / Connections

---

## Index

1. [IP address and port](#1-ip-address-and-port)
2. [Socket and file descriptor](#2-socket-and-file-descriptor)
3. [How a server waits](#3-how-a-server-waits)
4. [How a client connects](#4-how-a-client-connects)
5. [How many clients use one port](#5-how-many-clients-use-one-port)
6. [Socket and thread](#6-socket-and-thread)

---

## 1. IP address and port

An **IP address** tells the network which machine to reach.

A **port** is a number that helps the machine deliver network data to the right program.

For example, `203.0.113.20:8080` means:

- `203.0.113.20` is the server's IP address.
- `8080` is the port number where the server waits for TCP connections.

---

## 2. Socket and file descriptor

A **socket** is a resource the operating system creates for a program to send and receive network data.

In Linux, the program asks the operating system to create a socket. The operating system creates and manages it, then gives the program a **file descriptor**: a number the program uses when asking the operating system to read or write data through that socket.

For example:

```text
Socket:          the communication resource managed by Linux
File descriptor: the number the program uses to access that socket
```

The socket is managed by Linux. It is not a C++ or Java class instance created inside the program.

---

## 3. How a server waits

The server asks the operating system to:

1. Create a TCP socket.
2. Use port `8080` for that socket.
3. Wait for clients to connect.

The socket waiting for clients is called the **listening socket**. In Linux, the operations used for these steps are named `socket()`, `bind()`, and `listen()`.

When a client connects, the server gets another socket for communicating with that client. The listening socket stays open so the server can accept more clients.

---

## 4. How a client connects

The client also asks its operating system to create a TCP socket. The client's operating system gives this connection a temporary port number.

TCP starts the connection with three messages:

```text
Client                                  Server
  | -------- SYN: start connection ----> |
  | <------ SYN-ACK: ready -------------- |
  | -------- ACK: confirm --------------> |
```

The message names mean:

- **SYN**: the client asks to start a connection.
- **SYN-ACK**: the server says it received the request and is ready.
- **ACK**: the client confirms it received the server's reply.

After these messages, the server accepts the client and uses the new socket to exchange data with it. Its listening socket remains ready for other clients.

---

## 5. How many clients use one port

Each TCP connection has a client IP address and port, and a server IP address and port.

For example:

```text
Client 192.0.2.10:51001 -> Server 203.0.113.20:8080
Client 192.0.2.10:51002 -> Server 203.0.113.20:8080
Client 192.0.2.11:51001 -> Server 203.0.113.20:8080
```

All three clients connect to server port `8080`. Their client addresses or client ports differ, so Linux can tell their connections apart.

The server keeps its listening socket on port `8080`. It gets a separate connected socket for each client.

---

## 6. Socket and thread

A **thread** is work that a program can run on a CPU. A **socket** is a resource the operating system uses for network communication.

The program decides how its threads handle sockets. It can use one thread for each client, or have a smaller number of threads handle many clients. Creating a socket does not create a thread.
