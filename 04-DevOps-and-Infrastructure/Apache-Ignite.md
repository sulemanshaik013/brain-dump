# Apache Ignite

In-memory distributed cache and compute grid: cache configuration, data distribution, memory regions and SQL integration.

## Official documentation

- [Cache configuration overview](https://ignite.apache.org/docs/latest/configuring-caches/configuration-overview) - cache modes, atomicity, backups, expiry.
- [Data partitioning](https://ignite.apache.org/docs/latest/data-modeling/data-partitioning) - affinity, partition count, co-location.
- [Data regions](https://ignite.apache.org/docs/latest/memory-configuration/data-regions) - separating memory pools per cache group.

## Guides and tutorials

- [Data distribution in Apache Ignite (GridGain)](https://www.gridgain.com/resources/blog/data-distribution-in-apache-ignite)
- [Apache Ignite cache overview (Stratio)](https://www.stratio.com/blog/apache-ignite-cache/)
- [Apache Ignite introduction (YouTube)](https://www.youtube.com/watch?v=IqgLYboShOE)

## Troubleshooting and discussions

- [Mixing `BinaryObject` with SQL tables](https://stackoverflow.com/questions/49834964/mixing-apache-ignite-binaryobject-with-sql-tables) - binary objects are invisible to the SQL engine until the schema is registered.
- [Fully replicate data on all nodes in a simple cluster](https://stackoverflow.com/questions/60691770/how-to-get-data-fully-replicated-on-all-nodes-in-simple-apache-ignite-cluster) - `REPLICATED` cache mode.
