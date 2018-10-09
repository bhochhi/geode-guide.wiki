## About Apache Geode 
Apache Geode is a distributed in memory data management caching solution which provides a database-like consistency model, reliable transaction processing and a shared-nothing architecture to maintain very low latency performance with high concurrency processing.

## Concepts and Components
- Geode is a distributed hash-map in memory across multiple processes/nodes. 
- A node can be cache or locator server.
- Each cache node carries one or more regions. 
- Each region is collection of key/value pair. A region is analogous to table in RDMS.
- A replicated region stores identical copies of the data on each cache member of a cluster. 
- A partitioned region spreads the data among cache members. 
- Clients are configured with locator information, and the locators maintain a dynamic list of member servers. The locators provide clients with connection information to a server.
- After the system is configured, client applications can access the distributed data in regions without knowledge of the underlying system architecture.
- Each locator node provides clients with both discovery and server load balancing services.  You configure clients with a list of locator services and the locators maintain a dynamic list of member servers.
- Geode Pools memory, CPU, network resources and optionally local disk across multiple processes to manage application objects and behavior.
- **CAP Theorem**: Geode guaranties **P**artition tolerant and tunable **C**onsistency and **A**vailability. 

- Can provide Asynchronous and synchronous cache update propagation.
- Delta propagation distributes only the difference between old and new versions of an object (delta) instead of the entire object, resulting in significant distribution cost savings.
- Reliable asynchronous event notifications and guaranteed message delivery through optimized, low latency distribution layer. You can define listeners to create notifications about when data has changed, and you can define expiration criteria to delete obsolete data in a region.
- Cluster-wide configurations that can be persisted and exported to other clusters.
- JTA compliant transaction support.
- Integration with Spring Framework to speed and simplify the development of scalable, transactional enterprise applications.
- Remote cluster management through HTTP.
- REST APIs for REST-enabled application development.


References:
- http://geode.apache.org/docs/guide/17/getting_started/geode_overview.html