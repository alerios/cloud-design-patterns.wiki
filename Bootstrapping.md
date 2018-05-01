## Context/Problem:  ​
How to quickly create server instances for executing installation, startup, and setup of system data​
​
## Solution: ​
Start up the virtual server, either from scratch or from a template image, and set up the basic system data​

![Bootstraping](https://github.com/alerios/cloud-design-patterns/blob/master/img/bootstraping.png)

## Implementation examples:​
* Puppet recipes for setting up Opensips module configuration parameters, i.e. TLS certificates, hostname, IP addresses, security profiles (firewall, remote access), etc.​

## Reference:​
http://en.clouddesignpattern.org/index.php/CDP:Bootstrap_Pattern​
http://en.clouddesignpattern.org/index.php/CDP:Stack_Deployment_Pattern​
​
​