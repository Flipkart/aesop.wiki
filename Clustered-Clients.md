### Client Cluster - Design and Architecture - High Level
![](https://github.com/Flipkart/aesop/blob/master/docs/High-Level-Arch-Client-Cluster-Main.png)

### Client Cluster - Design and Architecture - Detail
![](https://github.com/Flipkart/aesop/blob/master/docs/High-Level-Arch-Client-Cluster-Detail.png)

### High Availability and Load Balancing

High Availability and Load Balancing on the clients is achieved by having partitioned clients participate in a cluster with each client handling a partition (part of the data set). The partitions are dynamically assigned via Helix. Client instances group themselves into a cluster. The combining agent is cluster name provided in the configuration. 

The partitions are dynamically assigned to the clients. Partition reassignment when instances join or leave the cluster is automatic and the load (number of partitions assigned) is uniform across instances. The partitions are numbered 0..N-1 and the client uses them to instantiate connections to the relay stream to consume events whose primary key belonged to the assigned partition partition.
 
The default partition function partition function used to filter the events is MOD. Any other partition function can be plugged in. The filtering itself is performed at the Relay and Bootstrap. The MOD partitioning function is based on the primary key. The algorithm is as follows. 
* If the primary key is of type number then the Partition is Key mod N.    
* Else if the key can converted to Number type then the Partition is Key mod N.
* Else the Partition is Hash Code of Key mod N.Helix is used for automatic partition assignment. 

Refer http://helix.apache.org/ for further details on Helix.
Checkpoint for partitions is stored in Zookeeper.


### Automatic Partition Assignment using Helix
When a client joins or leaves a cluster helix performs automatic partition reassignment. The partitions are reassigned and the clients get a call back for taking actions on the same.

Example : There are total 10 partitions and only one client is part of cluster.
* When another client joins the cluster. Helix performs reassignment as part of it partitions 0-4 are assignment to Client-1 and 5-9 are assigned to Client-2.
* Client-1 gets a call back to shutdown 5 partitions (0-4). Client-1 then does a clean shutdown of the partitions. The Relay Puller and Relay Dispatch threads are stopped and so are the consumers. 
* Client-2 gets a notification to enable 5 partitions (0-4). Client-2 gets the latest committed checkpoint from Zookeeper for partitions 0-4. Client then connects to Relay and starts processing these partitions from the fetched checkpoint in Zookeeper.
* If the Client-1 or Client-2 goes down or leaves the cluster then reassignment is done again and all partitions are assigned to the surviving client.

When all clients are active the partitions are equally assigned to the Clients. They are hence load balanced and each partition is processed in parallel. When a client goes down it’s partitions are assigned to the other remaining clients. Thus high availability is achieved.

The client is composed of the following modules
* Linkedin Databus Client
* Consumers
* Event Mapper and Transformer

### Linkedin Databus Client
To handle each partition there is a Relay Puller, Relay Dispatcher and Event buffer on the client. When getting data from a Bootstrap there is a Bootstrap Puller, Dispatcher and Event Buffer. Puller gets data from the Relay/Bootstrap and the event is stored in the event buffer. When the event buffer is full the Puller blocks. Dispatcher removes the events from the buffer and calls the callback driver. The callback driver will call all the consumers for that partition. Each consumer is called in parallel.

### Consumers
Aesop allows consumers to be plugged in. Consumers have been provided that support certain use cases. [AbstractEventConsumer](https://github.com/Flipkart/aesop/blob/master/client-event-consumer/src/main/java/com/flipkart/aesop/eventconsumer/AbstractEventConsumer.java) needs to be extended to implement a consumer. 

The [default consumer implementation](https://github.com/Flipkart/aesop/blob/master/client-event-consumer/src/main/java/com/flipkart/aesop/eventconsumer/implementation/DefaultEventConsumerImpl.java) allows the source event to be transformed to a destination event. This allows transformations required across source and destination schemas. The default transformation implementation in Aesop provide config driven transformation across schemas.

The default consumer implementation also allows a data layer to be plugged in. The transformed entity object is sent to the data layer which in turn updates the destination data store.

### Event Mapper and Transformer 
The [Event Mapper and Transformer](https://github.com/Flipkart/aesop/tree/master/client-event-consumer/src/main/java/com/flipkart/aesop/mapper) transforms the event as per the mapping of source and destination schema. It maps the source entity to destination entity. The source attribute is mapped to destination attribute within the entity.

A source entity can be mapped to more than one destination entity types.

If there is a one-to-one correspondence between source entity and destination entity then "map-all" feature can be used. In this case the config is very simple. For cases where some attributes of the destination entity maps to the source entity detailed mapping can be provided.

    MAPPER_CONFIG
    {
    	or_test:
    	{
    		"Person"=[
    		{
    			"destinationNamespace":"or_test",
    			"destinationEntity":"PERSONPARALLEL",
    			"columnMap": {
    				"id":"pid",
    				"firstName":"firstname",
    				"lastName":"lastname",
    				"birthDate":"birthdate",
    				"deleted":"deleted"
    			},
    			"primaryKeyList": [ "txn_id" ],
    			"groupNo":"1"
    		},
    		{
    			"mapAll":"true",
    			"groupNo":"1"
    		}]
    	}
     }

Please see [sample application](https://github.com/Flipkart/aesop/tree/master/sample-hbase-client-cluster-consumer) for details. 

### Data Layer
* The mapped event is then passed on to the data layer. There are different implementations of the common data layer interface. One each for a destination data source.
* Currently implementations are available for 
    * MySql : Uses Spring JDBC Template.
    * HBase : Uses Phoenix