### Consumers
* The consumer currently supported in PayZippy databus writes to a destination data source.
* The consumer calls EventMapper and Transformer to get an Event pertaining to the schema of the destination data source.
* The mapped event is then passed on to the destination store data layer.
