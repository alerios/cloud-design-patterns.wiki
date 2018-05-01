## Context/Problem:​
A big challenge when constantly updating and deploying component versions and instances in a cloud platform is to achieve speed without sacrificing quality.​
​
## Solution:​
This patter helps define test levels, track test case coverage and using automated tools as part of the continuous integration process.​

![](https://github.com/alerios/cloud-design-patterns/blob/master/img/monitoring.png)

## Implementation examples:​
* Define at least 3 levels of testing:  unit, integration, load​
* Should be designed to run cleanly and unattended in a repeatable, parameterizable way​
* Use sipp scenarios for unit/component testing​
* Browser or desktop apps automation tools for user-agent testing​
* Make the cloud platform to test itself end-to-end:  i.e. generate lookback load tests with auto-answer IVRs​

## Reference:​
https://docs.microsoft.com/en-us/azure/architecture/patterns/health-endpoint-monitoring​
http://en.clouddesignpattern.org/index.php/CDP:Monitoring_Integration_Pattern​