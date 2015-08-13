## Best Practices
* Dedicated Search nodes (configure a set of nodes as simple client nodes)
** this will reduce the load on the search nodes
* For write-heavy operation, increase the threadpool size in elasticsearch.yml
* consider TTL for short-lived document curl -XPUT ‘localhost:9200/crunchbase/person/1?ttl=1d’
* if a document from different index need to be referred inside another index, then refer it by MD5 hash
* for strong consistency , check if all shards allocated after creating an index (using health stats api call)
* check if a document exists using HEADS  - curl -XHEAD -i 'localhost:9200/crunchbase/person/1'