# Learning Order

**Breadcrumbs:** [Home](../README.md) > [Parking Lot](README.md) > Learning Order

Each iteration is 2 hours. Continue the same course in each iteration until you finish it, then start the next one.

---

## Courses

1. [Master Java: Fundamentals, Collections, Multithreading](https://www.udemy.com/course-dashboard-redirect/?course_id=5786976)
2. [Master Spring Boot 3: Fundamentals, JPA, Security](https://www.udemy.com/course-dashboard-redirect/?course_id=5918252)
3. [Fundamentals of Database Engineering](https://www.udemy.com/course-dashboard-redirect/?course_id=2722880)
4. [Fundamentals of Backend Engineering](https://www.udemy.com/course-dashboard-redirect/?course_id=4953660)
5. [Fundamentals of Network Engineering](https://www.udemy.com/course-dashboard-redirect/?course_id=4574556)
6. [The Complete Networking Fundamentals Course: Your CCNA Start](https://www.udemy.com/course-dashboard-redirect/?course_id=751094)
7. [Fundamentals of Operating Systems](https://www.udemy.com/course-dashboard-redirect/?course_id=5666148)
8. [Java 26: Virtual Threads, Concurrency Masterclass](https://www.udemy.com/course-dashboard-redirect/?course_id=5652328)
9. [Modern Java: Data Oriented Programming Masterclass](https://www.udemy.com/course-dashboard-redirect/?course_id=6597391)
10. [Modern Event-Driven Spring Boot: Kafka & Spring Cloud Stream](https://www.udemy.com/course-dashboard-redirect/?course_id=5237788)
11. [Kafka Streams API For Developers using Java/SpringBoot 3.X](https://www.udemy.com/course-dashboard-redirect/?course_id=4992564)
12. [Mastering Java Reactive Programming](https://www.udemy.com/course-dashboard-redirect/?course_id=3788696)
13. [Realtime Backend System Design with WebSockets](https://www.udemy.com/course-dashboard-redirect/?course_id=6752077)
14. [System Design (LLD + HLD) from Basics to Advanced](https://www.udemy.com/course-dashboard-redirect/?course_id=5776816)
15. [Ultimate DevOps Project Implementation](https://www.udemy.com/course-dashboard-redirect/?course_id=6416543)

---

## Other Design Resources

1. Arpit Bhayani's system design primer
2. Gaurav Sen's system design material
3. [YouTube playlist 1](https://youtube.com/playlist?list=PLjTveVh7FakLdTmm42TMxbN8PvVn5g4KJ&si=QhO1nCSDqFTTMPUM)
4. [YouTube playlist 2](https://youtube.com/playlist?list=PLjTveVh7FakJOoY6GPZGWHHl4shhDT8iV&si=RkhECX-55jECBHVg)
5. [YouTube playlist 3](https://youtube.com/playlist?list=PLjTveVh7FakLGZ36GbWAk_DMf_0xBZpGv&si=dSNZVQ0qonBYAo_W)

---

## Protocols and Papers

1. [UDP: RFC 768](https://www.rfc-editor.org/rfc/rfc768)
2. [TCP: RFC 9293](https://www.rfc-editor.org/rfc/rfc9293)
3. [HTTP Semantics: RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
4. [HTTP/1.1: RFC 9112](https://www.rfc-editor.org/rfc/rfc9112)
5. [HTTP/2: RFC 9113](https://www.rfc-editor.org/rfc/rfc9113)
6. [Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
7. [Cassandra](https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf)
8. [Bigtable](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
9. [The Google File System](https://research.google/pubs/the-google-file-system/)
10. [Kafka](https://notes.stephenholiday.com/Kafka.pdf)

### reasseach paper

- Databases (LSM trees, indexing, transactions)
- Message brokers (Kafka internals, delivery semantics)
- Distributed systems (CAP theorem, consensus)
- Algorithms (Bloom filters, consistent hashing)
- Research papers (Dynamo, Bigtable)

---

## Books Last

1. Designing Data-Intensive Applications
2. System Design Interview, Volume 1 by Alex Xu
3. System Design Interview, Volume 2 by Alex Xu

---

## Projects to Build

Build these in order, alongside the courses or before the books. All three run locally on Ubuntu with Docker Compose; no paid cloud services are needed. Practice LLD, HLD, and Java coding for each.

1. **Delivery Order Service**: Build a Spring Boot and PostgreSQL API for creating, claiming, and completing orders. Handle concurrent claims, idempotent requests, transactions, indexes, security, and tests.
2. **Live Driver Dispatch**: Extend the service with driver simulators and long-lived bidirectional gRPC connections. Route traffic through a local load balancer and NGINX to multiple gateway instances; handle connection ownership, heartbeats, reconnects, and gateway failures.
3. **Event-Driven Dispatch**: Add Kafka and a tracking or notification service. Implement a transactional outbox, idempotent consumers, retries, failure recovery, monitoring, and local load tests.