## Peer to Peer Configuration
- Also considered as embedded geode solution
- It provides geode server within your application process. 
- It is a NoSQL solution
- Introduces transactional layer that will only communicate with your database when a transaction needs to placed into the back end database as the source of record.
- In the embedded mode you have the ability to share and exchange data between the nodes of embedded Geode, but you must either know of the other nodes, or use the Multicast protocol to discover the other embedded nodes.

## Client/Server Configuration
-  Client/Server approach is an In Memory Data Grid (IMDG) that employs a horizontal scaling and failover approach.
-  The additional Geode component when compared to the embedded topology is the Geode Locator. Locators keep track of the nodes within the IMDG and coordinate queries. 
- This enables Geode clients in applications to access an abstraction for the “location” of where the Geode nodes are on the network and their exact topology implementation.


## Multi-site (WAN) Configuration



