## Context/Problem:​
To process high traffic volumes, you need high-specification sip and media servers, but Scaling Up in processing power can increase cost and reduce availability in case of failure.​
​
## Solution:​
Benchmark and select an instance type that suits each component workload’s requirements.  ​
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/scaleout.png)

## Implementation examples:​
*  Opensips provides detailed memory and dialog stats through the MI interface.​
*  T-Shirt sizes of each component's type in a vendor/cloud agnostic way: small, medium, large, etc.​
*  If the traffic volumes follow a pattern, you can turn off instances when traffic decreases. i.e. we have more intensive outbound dialing campaigns by end of month.​
* Don't abuse Auto-scaling. Do a semi-manual or human verified escalation instead.​

## Reference:​
http://en.clouddesignpattern.org/index.php/CDP:Scale_Out_Pattern​
http://en.clouddesignpattern.org/index.php/CDP:Scheduled_Scale_Out_Pattern​
​