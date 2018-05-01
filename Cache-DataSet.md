## Context/Problem:  
How to improve application performance by avoiding reading sets of data from the disk every time they are used

## Solution: 
Store previously calculated data that is read frequently in a memory cache. Make sure that the data in the cache is as up-to-date as possible. Refresh data if cache has become stale
![](https://github.com/alerios/cloud-design-patterns/blob/master/img/cache.png)

## Implementation examples:
* Use the cachedb_redis opensips module, so a restart both on the OpenSIPS and the Redis server will not cause any data loss. 
* Update the cache by pushing, not pulling data.
* Keep different redis sets in memory, after all the reload is done, update the set index.

## Reference:
https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside
http://en.clouddesignpattern.org/index.php/CDP:Inmemory_DB_Cache_Pattern
https://www.opensips.org/Documentation/Tutorials-KeyValueInterface