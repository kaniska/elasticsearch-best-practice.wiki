## Best Practices
* dedicated search nodes (configure a set of nodes as simple client nodes)
** this will reduce the load on the search nodes
* for write-heavy operation, increase the threadpool size in elasticsearch.yml
* assign half of RAM to ES process
* use CMS COllector and Young Gen = min(500M*num_cores, 1/4*heap_size)
* for write-heavy loads disable refresh.interval and reduce replication factor , increase #shards
* queue to regulate high indexing load 
* set high file descriptors but monitor open file descriptors
* consider TTL for short-lived document curl -XPUT ‘localhost:9200/crunchbase/person/1?ttl=1d’
* if a document from different index need to be referred inside another index, then refer it by MD5 hash
* for strong consistency , check if all shards allocated after creating an index (using health stats api call)
* check if a document exists using HEADS  - curl -XHEAD -i 'localhost:9200/crunchbase/person/1'
* after heavy indexing of initial data load , consider explicit merge call : curl -XPOST ‘localhost:9200/crunchbase/_optimize?max_num_segments=2’
* remember how text analysis works in ES : process query prior search (jumped to jump) , drops stop words , lowercases all tokens, reduce to stems, considers synonyms.
* use analyzers to adapt search behavior to user behavior (domain terminology)
* set dynamic to strict to prevent unmapped data
* monitor centralized events using watches
* zone aware replication survives zone outages
* for aws deployments [automate the process of node discovery , tracking , scheduled backup, restore , upgrade using Raigad](https://speakerdeck.com/elastic/arrestful-development-how-netflix-uses-elasticsearch-to-better-understand-their-data)
* use sensu remediation or monet service to restart process when certain issues take place
* 