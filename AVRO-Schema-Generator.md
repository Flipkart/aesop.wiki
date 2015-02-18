### AVRO Schema Generator
* Currently supports MySql as source.
* Extensible and other implementations for other source data sources can be easily added.
* Connects to database and gets the metadata from MySql using Metadata tables.
* A mapping config has been added that maps MySql type to corresponding AVRO type.
* Generates schema as per mapping and meta data pulled out from MySql.
* Has various implementations of interaction with itself
   * Automated
   * Interactive CLI based.
   * CLI Based on input params.
* Users can choose the interaction based on their use case. Complete Automation and integration with Relay. Or generate using CLI and then push the schema generated separately into Relay (during deployment).
