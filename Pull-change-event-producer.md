The Pull based change event producer is an alternative to the log-mining approach for sourcing data changes.
This producer too however remains true to design principles of Aesop described in [[Aesop Architecture]].

The pull producer makes one big tradeoff though - that of being able to detect changes in near real-time. This constraint is due to the fact that this producer works on the approach of taking periodic snapshots of the entire source data and performing diffs between snapshots to detect changes. The granularity of detected changes  is still at attribute-level for individual instances of a type (or) record. Snapshot creation and diff evaluation is done using [Netflix Zeno](https://github.com/Netflix/zeno) 

The Pull change event producer is implemented as two Maven modules comprising:
* Snapshot creator - Available in the `runtime-snapshot-serializer` module. Snapshot creation is designed as a cron-like batch job implemented on [Trooper Batch](https://github.com/regunathb/Trooper/wiki/Writing-Batch-jobs-in-Trooper). Provides components to create the Netflix Zeno State Engine and append data to it. Also manages creation of serialized snapshots and deltas. Refer to the Zeno documentation on [Transporting Data](https://github.com/Netflix/zeno/wiki/Transporting-data) for understanding the Zeno State engine, snapshots and deltas. 
* Diff based Change event producer - Available in the `diff-producer` module. The Diff event producer uses Zeno's libraries for reading existing State engine snapshots and deltas and performing a Diff on them. The Diff is then interpreted suitably to construct the Avro change data. The snapshots and deltas may be created using the Snapshot creator described on this page or any other suitable alternate mechanism.

The following considerations are worth keeping in mind when using this producer:
* Staleness in data between the source and consumer systems. The latency in change propagation will be a function of frequency of data snap-shotting, the size of the source data and the throughput of snapshot creation. 
* A common way to create snapshots is using an Iterator API i.e. a Http REST like service that enables scanning through the source data in a paginated manner. The throughput of this service determines snapshotting throughput. 
* The Zeno state engine ... 
