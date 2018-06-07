## Context/Problem:  
Opensips has a very flexible custom scripting language, but the hard-coded routing rules can get very complex and the script can get very big and hard to maintain

## Solution: 
Keep the Opensips script small, and keep routing rules and parameters as external data. Then you can update and load the routing rules to an in-memory cache dynamically, without having to restart the server.
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/dynamic.png)


## Implementation examples:
* The “drouting”, “lcr”, and “carrierroute” Opensips modules already do this for destination matching rules.
* You can use OpenSIPS with Redis cache integration to provide extended dynamic routing capabilities: i.e. destination and transformation rules based on other SIP message parameteres

## Reference:
http://www.blackwasp.co.uk/Interpreter.aspx
http://en.clouddesignpattern.org/index.php/CDP:Inmemory_DB_Cache_Pattern
https://www.opensips.org/Documentation/Tutorials-KeyValueInterface