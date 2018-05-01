## Context/Problem:  
There are scenarios where a load balancer does not meet your requirements For example: Agent leg audio requires client devices to maintain a connection to a specific server for prolonged periods of time.

## Solution: 
if you control the code that runs on the client, use client-side load balancing. This adds extra complexity but can be useful for Multi-Data Center Resilience. 
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/dr.png)

## Implementation examples:
* Keep the endpoints to a limited subset of client programs that can be controlled for provisioning and upgrades. Use client auto provisioning tools to push changes to SIP user-agents.
* AnyCast IP for Geographic
* DNS-SRV records for UDP/TLS
* HTTP load balancing for WSS
* Use a short TTL and DNS flush to force updates on the client side

## Reference:
http://en.clouddesignpattern.org/index.php/CDP:Multi-Datacenter_Pattern