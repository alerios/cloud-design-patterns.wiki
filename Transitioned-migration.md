## Context/Problem:  
Completely replacing a complex system or transferring the system as a whole can be a huge undertaking, every time a feature or service is migrated, clients need to be updated to point to the new location.

## Solution: 
Incrementally migrate a legacy system by gradually replacing specific pieces of functionality with new applications and services.
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/transition.png)

## Implementation examples:
* Keep a range of IPs that can be used to be whitelisted by customers, and give space for new servers.
* Add/remove members to the load balancing pool with a low weight (for example, 1%), then increase over the next few days and monitor. 
* Embed Opensips load balancers into the Media Servers for greater granularity of pool routing.

## Reference:
https://docs.microsoft.com/en-us/azure/architecture/patterns/strangler
http://en.clouddesignpattern.org/index.php/CDP:Weighted_Transition_Pattern