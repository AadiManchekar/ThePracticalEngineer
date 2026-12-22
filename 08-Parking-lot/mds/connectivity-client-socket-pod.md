# Connections: From a Client Socket to a Kubernetes Pod

**Breadcrumbs:** [Home](../../README.md) / [Parking Lot](../README.md) / mds / Connections: From a Client Socket to a Kubernetes Pod

This note explains TCP connections on Linux, using a server listening on port `8080`. HTTP can run on top of TCP, and HTTPS usually adds TLS between TCP and HTTP. HTTP/3 is different: it uses QUIC over UDP, so its connection setup and resource behavior are not the TCP flow described here.

---

## 1. Start with the mental model

A connection is **state maintained by the endpoints**, not a dedicated wire, CPU core, thread, or reserved portion of the network. For TCP, that state includes addresses and ports, sequence numbers, timers, and buffers. Routers forward packets; they do not normally maintain TCP endpoint state. Firewalls, NAT devices, load balancers, and proxies may maintain their own state for the flow.

Keep these concepts separate:

| Concept | What it represents |
| --- | --- |
| IP address | Identifies a network interface or endpoint for routing. |
| Port | A 16-bit number used with an IP address and transport protocol to identify a transport endpoint. TCP and UDP have separate port spaces. |
| Socket | An operating-system abstraction for network communication. A listening socket and an accepted connection socket serve different purposes. |
| File descriptor (FD) | A small integer in a process's descriptor table that refers to an open object, such as a socket, file, or pipe. The number itself is not a port or the socket's memory. |
| TCP connection | TCP state for a flow between two endpoints. It provides an ordered, reliable byte stream, not message boundaries. |
| Thread | An independently scheduled execution context. It may read or write a socket, but a TCP connection does not inherently require a dedicated thread. |
| HTTP request | Application-level work sent over a connection. Depending on the HTTP version, a connection can carry multiple requests, including concurrent streams with HTTP/2. |

For example, `8080` identifies the server's listening TCP port. It does not mean the server has only one connection, one thread, or 8,080 connection slots.

---

## 2. What happens when a client connects?

Assume the client reaches `api.example.com:8080` directly over TCP. An HTTPS proxy, Kubernetes Service, or NAT device can add or change steps; those are covered later.

### Before the client connects: the server listens

1. The application creates a TCP socket with `socket()`. Linux returns an FD, for example `3`.
2. The application calls `bind()` to associate the socket with a local address and port, such as `0.0.0.0:8080`. This address means all applicable local IPv4 interfaces in that network namespace, not a public IP address.
3. It calls `listen(fd, backlog)`. The socket becomes a listening socket. Linux maintains queues for connection setup and for completed connections awaiting acceptance.
4. The application calls `accept()` or `accept4()` on the listener, often through a framework. Each accepted connection produces a **new FD**, for example `4`; the listener remains available to accept other clients.

Binding rules depend on the protocol, IP address, network namespace, and socket options. Without an appropriate sharing mechanism such as `SO_REUSEPORT`, two independent listeners generally cannot bind the same conflicting TCP address and port in the same namespace.

### The client initiates the connection

1. The client resolves the hostname to an IP address, unless it already has an address or a cached result. DNS resolution is separate from TCP and may itself require network requests.
2. The client creates a TCP socket and calls `connect()`. If it has not explicitly bound a source port, the OS normally selects an available ephemeral source port.
3. Packets are routed toward the destination. On the way they may pass through NAT, firewalls, load balancers, or proxies. The addresses visible at the server can therefore differ from those on the original client.
4. The TCP endpoints perform the three-way handshake:

   ```text
   Client                                      Server
     | -------- SYN, client sequence ---------> |
     | <---- SYN + ACK, server sequence ------- |
     | -------- ACK --------------------------> |
   ```

5. On Linux, pending handshakes and fully established connections waiting for `accept()` are managed separately. A successful client-side `connect()` does not guarantee that the server application has already accepted the socket or is ready to serve a request.
6. The server calls `accept()` and receives a connected socket FD. The application can now read and write bytes. The exact timing of the final handshake packet and `accept()` depends on the network and kernel.
7. For HTTPS, the endpoints then perform a TLS handshake, unless TLS is terminated by an intermediary. Only after the relevant transport and security setup can HTTP requests be exchanged.

The TCP handshake establishes transport state. It does not authenticate the application user, run business logic, or guarantee that the server has available database capacity.

---

## 3. How can port 8080 serve thousands of connections?

For an established TCP connection, the kernel distinguishes the flow by its local and remote IP addresses and ports, within the relevant network namespace. The transport protocol is also relevant when comparing TCP with UDP. This is commonly called the TCP **4-tuple**:

```text
(source IP, source port, destination IP, destination port)

(192.0.2.10, 51001, 203.0.113.20, 8080)
(192.0.2.10, 51002, 203.0.113.20, 8080)
(192.0.2.11, 51001, 203.0.113.20, 8080)
```

All three connections reach the same server IP and port, but their tuples are different. The listening socket receives new connection attempts; after acceptance, each connection has separate TCP state and an FD in the accepting process. The kernel uses the packet's tuple to deliver bytes to the correct connection socket.

A port is not a thread. A server may handle 10,000 mostly idle connections with a small number of event-loop threads, or it may use a thread per connection. The first is not automatically unlimited: both approaches still consume socket memory, FDs, CPU, and application resources. Some runtimes use lightweight virtual threads or coroutines rather than one OS thread per connection; they still have scheduling and memory costs.

### Are there only 65,535 connections?

No. Port numbers range from `0` to `65535`; an available source port is just one part of a tuple. For one client source IP connecting repeatedly to one fixed destination IP and port, the usable ephemeral source-port range can limit simultaneous connections. The actual limit depends on the OS, existing sockets, address selection, and NAT behavior. Other source IPs or destination tuples expand the space. The server's single destination port `8080` does not itself impose a 65,535-connection total.

Outbound connections from a server can hit a similar limit, especially when many pods share a node's NAT source IP. Connection churn and sockets in states such as `TIME_WAIT` can affect port reuse. Do not assume every `TIME_WAIT` socket consumes an application FD, or change reuse settings without understanding their correctness implications.

---

## 4. File descriptors, buffers, and threads

### File descriptors are handles

The process has a table mapping FD numbers to open objects. A listener might be FD `3`; accepted clients might be FDs `4`, `5`, and `6`. The application uses these handles with calls such as `read()`, `write()`, and `close()`. The same integer can mean something different in another process, and closed FD numbers can be reused.

Each accepted socket normally consumes one FD in the process that owns it. A reverse proxy maintaining one client connection and one separate upstream connection typically consumes an FD for each socket it owns. The process also needs FDs for logs, files, pipes, event notification, database connections, and its listener. Descriptor duplication and sharing across processes make a simple one-FD-per-connection count an approximation.

Linux enforces per-process descriptor limits such as `RLIMIT_NOFILE`, as well as system-wide constraints. Hitting a process limit can make `accept()` or `socket()` fail with `EMFILE`; system-wide exhaustion can produce `ENFILE`. Raising the limit is useful only if memory, CPU, and other limits also support the target.

### Buffers hold bytes while producers and consumers run at different speeds

Each TCP socket has kernel-managed receive and send buffering, plus TCP metadata. Applications, TLS libraries, proxies, and runtimes may allocate additional buffers. Configured buffer limits are not necessarily memory eagerly allocated to every idle connection; actual usage varies with traffic and kernel behavior.

- If the application reads slowly, receive-side buffers fill. TCP flow control advertises less available receive window, eventually slowing the sender.
- If the remote peer or network is slow, outbound data can accumulate. A nonblocking write may report `EAGAIN`, or a blocking write may wait. Applications should bound their own queues and react to backpressure.
- Flow control and congestion control are different: flow control protects the receiver, while congestion control reacts to network capacity and congestion.

For a rough memory estimate, multiply **measured average incremental memory per connection** by the target number of connections, then leave headroom for traffic variation and the rest of the application. Do not simply multiply maximum configured buffer sizes and present the result as actual resident memory.

### Threads perform work, not connection identity

An OS thread running application code occupies CPU time only while it is runnable and scheduled. A thread blocked waiting for network I/O generally does not continuously consume a core, but still has a stack and scheduling overhead. With many runnable threads, scheduling and context switching can reduce useful work. Kernel network processing, interrupts, softirqs, encryption, garbage collection, and application code also consume CPU.

Common server designs:

| Design | How waiting works | Main trade-off |
| --- | --- | --- |
| Thread per connection | A thread can block while its connection waits for I/O. | Straightforward, but large thread counts cost memory and scheduling capacity. |
| Event loop with nonblocking I/O | A small set of threads waits for readiness, commonly through Linux `epoll`, and handles sockets that can make progress. | Many idle sockets are practical, but blocking or CPU-heavy work on an event-loop thread delays other sockets. |
| Event loop plus worker pool | Event loops handle network I/O and dispatch selected work to bounded workers. | Isolates blocking work, but worker queues and downstream pools can saturate. |
| Virtual threads or coroutines | The runtime schedules many lightweight tasks over fewer OS threads. | Easier concurrency for some workloads, but CPU, memory, blocking integration, and downstream limits still apply. |

The appropriate architecture depends on the workload. An event loop does not make CPU-bound work free, and a large thread pool does not create additional cores.

---

## 5. How many connections can a server handle?

There is **no universal maximum**. The first exhausted resource determines the practical limit, and the answer differs for idle connections, active requests, and new connections per second.

| Limit or bottleneck | What to check |
| --- | --- |
| Process FDs | `RLIMIT_NOFILE`, existing FD usage, and FDs required per connection. |
| Kernel and application memory | TCP state, actual socket buffers, TLS state, application objects, thread stacks, and container memory limits. |
| CPU | Handshakes, TLS, encryption, packet processing, parsing, business logic, garbage collection, and scheduling overhead. |
| Network | NIC bandwidth, packet rate, retransmissions, and network path capacity. |
| Queues | SYN and accept queues, application queues, worker pools, and downstream connection pools. |
| Runtime and downstream services | Web server connection limits, event-loop lag, database capacity, external API limits, and timeouts. |
| Infrastructure | Load balancer connection or rate quotas, NAT source ports, firewall/conntrack capacity, node resources, and pod limits. |

An illustrative capacity budget for a single process:

```text
FD limit                                  50,000
FDs reserved for listener, files, etc.      2,000
Approximate FD ceiling for client sockets 48,000

Memory budget for incremental connections  3 GiB
Measured average cost per connection       64 KiB
Approximate memory ceiling                 49,152 connections
```

If each client connection consumes one FD, these two simplified budgets suggest fewer than `48,000` client connections before safety margin. That is **not a guaranteed safe capacity**: the 64 KiB is an example, the budget must exclude the application's baseline and other memory needs, peak usage can exceed the average, and CPU, bandwidth, downstream services, or a proxy may impose a much lower limit. Measure under representative traffic and failures.

Also distinguish:

1. **Concurrent open connections**: mostly idle keep-alive connections can be cheap in CPU but still consume memory and FDs.
2. **New connections per second**: connection churn costs TCP and possibly TLS handshakes, even if concurrent count stays modest.
3. **Requests per second**: one connection can carry many requests; request cost varies.
4. **Concurrent in-flight requests**: long latency increases the amount of outstanding work.

Little's Law gives a useful steady-state approximation: `average concurrency = arrival rate x average time in system`. At 2,000 requests/second and 0.1 seconds average time in the system, average in-flight requests are about 200. If latency rises to 1 second at the same admitted rate, they rise to about 2,000. This is an average for a stable system, not a promise about peaks or a way to calculate connection count when connections are reused.

---

## 6. What changes in Kubernetes?

First, correct the infrastructure model: **a Kubernetes cluster is not necessarily one machine containing multiple VMs**. A cluster has control-plane components and one or more worker nodes. A node can be a VM or a physical machine; in local development, several nodes may be VMs or containers on one physical host. Each node can run multiple pods, subject to resource and scheduling constraints.

```text
Kubernetes cluster
  Worker node A (VM or physical machine)
    Pod A1: application container [+ optional sidecar]
    Pod A2: application container
  Worker node B (VM or physical machine)
    Pod B1: application container
```

Usually each pod has its own network namespace and cluster IP. Containers in the same pod share that network namespace and can talk over `localhost`; they also share its port space. Different pods can normally each listen on `:8080` because their network namespaces and IPs differ. `hostNetwork` pods are an important exception: they share the node's network namespace and can have port conflicts.

A pod is not a VM with its own separate kernel. On a Linux node, containers use the node's kernel, with namespaces and cgroups providing isolation and resource accounting. Pods on the same node therefore share node CPU, RAM, network capacity, and parts of the kernel networking infrastructure. Effective FD limits apply to processes; CPU and memory limits apply through the relevant cgroups.

### A possible path from client to pod

```text
Client
  -> external load balancer or gateway, if configured
  -> Kubernetes Service data plane
  -> one ready backend pod IP:8080
  -> pod's application socket
```

This is a conceptual path, not a mandatory sequence. An ingress or gateway may proxy directly to pod endpoints; some deployments have no external load balancer, while others have extra proxies or service-mesh sidecars. The CNI provides pod networking. A Service has a stable virtual address or name and selects backend endpoints; kube-proxy or another data-plane implementation programs forwarding rules. The Service is not inherently a separate application process that accepts every TCP connection.

Two important cases:

- **Packet forwarding or NAT:** a data plane forwards packets to a backend without terminating TCP. The client and pod remain TCP endpoints, even if addresses and ports are translated. NAT or connection tracking can still consume state at intermediate nodes.
- **TCP or HTTP proxy:** the proxy terminates a downstream connection and creates or reuses a separate upstream connection. Each leg has its own TCP state, FDs, buffers, timeouts, and potentially TLS session. A proxy may multiplex requests or pool upstream connections, so client and backend connection counts need not match.

Service load balancing commonly selects a backend for a connection or flow, not independently for every request on a reused connection. Exact behavior depends on the proxy and data plane. Long-lived connections can therefore leave pods unevenly loaded, and adding replicas does not automatically redistribute existing connections. A layer 7 proxy can make different routing decisions per HTTP request or stream.

### Limits at pod and node level

- **Pod CPU limit:** under a Linux CPU quota, the container can be throttled after using its allotted CPU time. Handshakes, accepting connections, and request processing can slow even if another node still has spare CPU.
- **Pod memory limit:** socket and application memory can contribute to cgroup memory usage, depending on kernel and configuration. Exceeding the limit can trigger an OOM kill; check the actual cgroup and runtime metrics rather than assuming all node networking memory is charged identically.
- **Node resources:** multiple pods can collectively saturate node CPU, memory, network bandwidth, packet processing, or connection-tracking capacity. Scaling replicas onto the same saturated node may not help.
- **Proxies and shared infrastructure:** ingress, sidecars, NAT gateways, and databases have their own limits. More app replicas do not remove a shared bottleneck.
- **Scaling and termination:** new pods need scheduling, startup, and readiness time. Removing a pod from new traffic does not instantly drain existing long-lived connections; graceful shutdown, endpoint propagation, proxy behavior, and termination deadlines all matter.

---

## 7. What happens during a huge spike?

The exact failure point depends on traffic and configuration. A typical progression is:

1. **Packets arrive faster.** The NIC, kernel packet processing, firewall, NAT, or load balancer may become saturated. Packet drops lead to TCP retransmissions and increased latency. An intermediary might reject connections or hit its own state limits before packets reach the pod.
2. **Handshake work accumulates.** Incomplete handshakes consume resources in the SYN handling path. On Linux, `tcp_max_syn_backlog` and SYN cookies influence behavior. SYN cookies can help during SYN queue pressure, but are not a substitute for capacity or a general solution to application overload.
3. **Completed connections wait for acceptance.** The `listen()` backlog controls the queue of established connections awaiting `accept()` on Linux, capped by `net.core.somaxconn`. When the queue is full, connections may be retried, delayed, dropped, or fail depending on the stack and configuration. A bigger backlog absorbs a short burst; it cannot fix a sustained arrival rate above the accept rate.
4. **Accepted sockets consume resources.** FDs, socket memory, TLS state, and application objects rise. FD exhaustion causes accept failures; memory pressure can cause allocation failures or OOM kills.
5. **Application work queues grow.** Workers, event loops, or database pools cannot keep up. Waiting increases latency and the number of in-flight requests. Slow readers and writers keep buffers and connections occupied longer.
6. **CPU and scheduling pressure rise.** More runnable work, TLS handshakes, packet processing, and context switching reduce headroom. In a CPU-limited container, throttling can worsen queueing even before the whole node is busy.
7. **Timeouts and retries amplify the spike.** Clients may retry while original work is still running, adding load. Without deadlines, retry limits, exponential backoff, jitter, and idempotency-aware behavior, recovery can become slower.

Not every spike passes through these stages in order. A database pool, proxy, or client NAT can fail first. A large number of idle connections may exhaust memory or FDs with relatively little CPU, while a smaller number of expensive requests can saturate CPU.

### A practical response

1. **Find the bottleneck before tuning.** Correlate new and active connections, accept failures, queue occupancy, FD usage, memory, CPU throttling, packet drops, request latency, and downstream saturation.
2. **Bound work.** Set appropriate connection, request concurrency, queue, and timeout limits. Reject excess work early with protocol-appropriate errors instead of building unbounded queues.
3. **Reduce connection churn where appropriate.** Use HTTP keep-alive, HTTP/2 multiplexing, and bounded connection pools. These trade handshake cost for longer-lived state and can create uneven load; measure both sides.
4. **Protect downstream dependencies.** Limit concurrent database and external-service calls, propagate deadlines, and apply controlled retries with backoff and jitter.
5. **Scale the actual bottleneck.** Add pod replicas and node capacity when appropriate, but also check ingress, NAT, database, and load balancer limits. Autoscaling has delay and may not save an immediate burst.
6. **Tune with evidence.** Adjust FD limits, backlog, and buffer settings only after identifying the bottleneck and checking the memory and system-wide consequences. Load-test burst, steady-state, slow-client, and recovery scenarios.

---

## 8. Inspecting a Linux workload

These are diagnostic examples. Availability, permissions, container images, kernel versions, and metric names vary. Run commands in the relevant network namespace and, for process limits, against the actual application PID.

```sh
# List listening TCP sockets and their queue information.
ss -ltn

# Summarize TCP states in the current network namespace.
ss -s

# Inspect the process's descriptor limit and count its currently open FDs.
cat /proc/<pid>/limits
ls /proc/<pid>/fd | wc -l

# Inspect Linux TCP and listen queue settings.
sysctl net.core.somaxconn
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv4.ip_local_port_range

# Inspect selected TCP counters, if nstat is installed.
nstat -a | grep -E 'ListenOverflows|ListenDrops|TCPBacklogDrop'
```

For a listening socket, Linux `ss -ltn` commonly shows the current accept-queue length in `Recv-Q` and the configured effective backlog in `Send-Q`. Counters are cumulative and may be namespace-specific; compare rates over time and confirm semantics for the kernel in use. These commands do not show every possible infrastructure limit.

In Kubernetes, use `kubectl top pods`, `kubectl top nodes`, and your metrics system to correlate pod and node pressure. `kubectl top` requires the metrics API and does not by itself show CPU throttling, socket memory, or queue pressure. Check container restarts and OOM events with `kubectl describe pod <pod>`. For deeper network diagnosis, use appropriate node or namespace tooling; a minimal application container may not include `ss`, `sysctl`, or a shell.

---

## 9. Summary

- One TCP listening port can serve many connections because the kernel distinguishes connection tuples.
- A connection uses kernel state and usually an application FD, but does not inherently require one OS thread.
- Capacity is the minimum of multiple budgets, not a fixed port count. Measure idle connections, connection rate, request rate, and active work separately.
- Kubernetes pods share a node's kernel and node resources. Services, NAT, and proxies introduce additional routing behavior and potentially separate state and bottlenecks.
- During a spike, pressure can build at any queue or shared resource. Bounded work, backpressure, measured scaling, and controlled retries are more reliable than only increasing backlog or thread counts.

---

## References

- [Linux `listen(2)` manual](https://man7.org/linux/man-pages/man2/listen.2.html)
- [Linux `accept(2)` manual](https://man7.org/linux/man-pages/man2/accept.2.html)
- [Linux `tcp(7)` manual](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [Linux `socket(7)` manual](https://man7.org/linux/man-pages/man7/socket.7.html)
- [Kubernetes services, load balancing, and networking](https://kubernetes.io/docs/concepts/services-networking/)
- [Kubernetes resource management for pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
