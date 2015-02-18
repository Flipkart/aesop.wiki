### Event Mapper and Transformer 
* The Event Mapper and Transformer transforms the event as per the mapping of source and destination schema.
    * It maps the source entity to destination entity.
    * Maps the source attribute to destination attribute.
    * If there is a one-to-one correspondence between source entity and destination entity then "map-all" feature can be used. In this case the config is very simple. Please see sample application for details.
        * Example : When creating a denormalized table out of number of related events this mapping would automatically map the source event to the destination table and also the columns.
        * Maps the primary keys. 
        * Example : In HBase composite keys are not supported. 
        * The Event Mapper and Transformer will create the primary key in HBase from a combination of keys from source schema separated by a configured separator.
