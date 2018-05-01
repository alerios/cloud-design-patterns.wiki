## Context/Problem:​
Single points of failure can be removed by introducing redundancy, which is having multiple resources for the same task.​
​
## Solution:​
Since Call center calls are mostly composed of short call interactions, resiliency is more important than HA: so redundancy can be active instead of standby.​
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/lb.png)

## Implementation examples:​
* Opensips “dispatcher” module allows the definition of weights for the destination,​
* The “load_balancer” module can be preconfigured with the maximum load accepted by each of the destination pools.​
* Also both modules probe the health of the destination members to disable or enable them on recovery.​
* If a pool member keeps failing, instead of repairing it, take it out of the pool, and replace it by a fresh new instance.​

## Reference:​
http://en.clouddesignpattern.org/index.php/CDP:Multi-Server_Pattern​
http://en.clouddesignpattern.org/index.php/CDP:Scale_Out_Pattern​
​