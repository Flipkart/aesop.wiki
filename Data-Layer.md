### Data Layer
* The mapped event is then passed on to the data layer. There are different implementations of the common data layer interface. One each for a destination data source.
* Currently implementations are available for 
    * MySql : Uses Spring JDBC Template.
    * HBase : Uses Phoenix
    * Elastic Search

