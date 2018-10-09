## About Apache Geode 
Apache Geode is a distributed in memory data management caching solution which provides a database-like consistency model, reliable transaction processing and a shared-nothing architecture to maintain very low latency performance with high concurrency processing.

## Concepts and Components
- Geode is a distributed hash-map in memory across multiple processes/nodes. 
- A node can be cache or locator server.
- Each cache node carries one or more regions. 
- Each region is collection of key/value pair. A region is analogous to table in RDMS.
- Each locator node provides clients with both discovery and server load balancing services.
- Clients are configured with locator information, and the locators maintain a dynamic list of member servers. The locators provide clients with connection information to a server.
- It uses dynamic replication and data partitioning techniques to implement high availability, improved performance, scalability, and fault tolerance. 
- It Pools memory, CPU, network resources and optionally local disk across multiple processes to manage application objects and behavior.
- **CAP Theorem**: Geode guaranties **P**artition tolerant and tunable **C**onsistency and **A**vailability. 
- Along with caching solution, Geode also provides as


References:
- http://geode.apache.org/docs/guide/17/getting_started/geode_overview.html
- 