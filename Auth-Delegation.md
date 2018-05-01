## Context/Problem:  
How to isolate the cost sensitive areas of the service and provide additional layers of security while minimizing administration and facilitating user experience

## Solution: 
Don't rely on SIP authentication for outbound call fraud prevention, add extra layers of authentication for each call leg type.
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/auth.png)

## Implementation examples:
* keep separate call legs for users and outbound calls, and use high level business logic to bridge both calls using conferences on the media servers.
* If using webRTC with SIP over WebSockets, delegate authentication to the Web server application, and generate a token of the valid session, to use it as credentials on the SIP message.  Internally, the SIP server validates the token with the webserver using opensips rest_get or redis cache modules.

## Reference:
https://docs.microsoft.com/en-us/azure/architecture/patterns/gatekeeper
https://docs.microsoft.com/en-us/azure/architecture/patterns/federated-identity