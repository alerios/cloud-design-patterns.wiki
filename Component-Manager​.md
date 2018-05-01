## Context/Problem:​
It's challenging to manage changes to local configurations across multiple running instances of the application components​
​
## Solution:​
A single place to describe and provision all components and resources.​

![](https://github.com/alerios/cloud-design-patterns/blob/master/img/compmngr.png)

## Implementation examples:​
* Move dynamic configuration out of the deployment package to a centralized location.​
* Keep a central service for provisioning of routing rules and pool management, then use the opensips MI command interface to order a reload of data to all instances.​

## Reference:​
https://docs.microsoft.com/en-us/azure/architecture/patterns/external-configuration-store​