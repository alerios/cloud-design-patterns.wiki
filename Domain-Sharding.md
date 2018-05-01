## Context/Problem:  
A large number of requests originating from one client may exhaust available resources in the service. Other consumers are no longer able to consume the service, causing a cascading failure effect.

## Solution: 
Add a fault-isolating mechanism to horizontal scaling, instead of spreading traffic from all customers across every node, you can group the instances into “shards” or SIP domains.

![](https://github.com/alerios/cloud-design-patterns/blob/master/img/domain.png)

## Implementation examples:
* Use Opensips TLS domain/port separation to serve different domains, and different certificate settings, for customers with different security requirements.
* Create separate specialized pools of servers: i.e. a pool of media servers with higher CPU specs to handle  heavier transcoding.

## Reference:
https://docs.microsoft.com/en-us/azure/architecture/patterns/sharding
https://docs.microsoft.com/en-us/azure/architecture/patterns/bulkhead
http://en.clouddesignpattern.org/index.php/CDP:Multi_Load_Balancer_Pattern