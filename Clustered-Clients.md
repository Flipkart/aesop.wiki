### Client Cluster - Design and Architecture - High Level
![](https://github.com/Flipkart/aesop/blob/master/docs/High-Level-Arch-Client-Cluster-Main.png)

### Client Cluster - Design and Architecture - Detail
![](https://github.com/Flipkart/aesop/blob/master/docs/High-Level-Arch-Client-Cluster-Detail.png)

### High Availability and Load Balancing
* High Availability and Load Balancing on the clients is achieved by having partitioned clients participate in a cluster with each client handling a partition (part of the data set). The partitions are dynamically assigned via Helix.
* Client instances group themselves into a cluster. This is done via configuration. The combining agent is cluster name.
* The partitions are dynamically assigned to the clients. 
* Partition reassignment when instances joined or left the cluster is automatic and the load (number of partitions assigned) is uniform across instances. 
* The partitions are numbered 0..N-1 and the client uses them to instantiate connections to the databus stream to consume events whose primary key belonged to the assigned partition partition. 
* The default partition function partition function used to filter the events is MOD. Any other partition function can be plugged in.
* The filtering itself is performed at the Relay and Bootstrap.
* The MOD partitioning function is based on the primary key. The algorithm is as follows.
    * If the primary key is of type number then the Partition is Key mod N.
    * Else if the key can converted to Number type then the Partition is Key mod N.
* Else the Partition is Hash Code of Key mod N.
* Helix is used for automatic partition assignment. Refer http://helix.apache.org/ for further details on Helix.
* Checkpoint for partitions is stored in Zookeeper.

