Well explained by Joshua Davis in [this wiki page](https://cwiki.apache.org/confluence/display/GEODE/Running+in+Embedded+Mode)


In summary:
- This is peer to peer topology(verify please)
- It provides geode server within your application process. 
- It is a NoSQL solution
- Introduces transactional layer that will only communicate with your database when a transaction needs to placed into the back end database as the source of record.
- In the embedded mode you have the ability to share and exchange data between the nodes of embedded Geode, but you must either know of the other nodes, or use the Multicast protocol to discover the other embedded nodes.


Reference:

