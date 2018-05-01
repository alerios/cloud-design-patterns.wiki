## Context/Problem:​
Managing upstream software provider versions independent from static application configuration changes. Provide clean source to auditors and partners.​
​
## Solution:​
Keep code/binaries separate from static configuration​

![](https://github.com/alerios/cloud-design-patterns/blob/master/img/sidekick.png)

## Implementation examples:​
* Use a separate version control system for code and static configuration.​
* Package custom scripts and properties as a separate .rpm or .deb file (domains, ports, dynamic data endpoints), specifying the upstream OpenSIPS RPMs as dependencies of our RPM.​
* Use a service registration and discovery method to allow retrieval of the endpoint IP addresses and to pull dynamic configuration from the central Component Manager​

## Reference:​
https://docs.microsoft.com/en-us/azure/architecture/patterns/sidecar​
https://www.opensips.org/Documentation/Generating-Configs-2-4​