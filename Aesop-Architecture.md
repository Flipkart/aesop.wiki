This page describes the overall Aesop architecture. It details architecture principles, system design and technologies used in building Aesop. The [[Change Propagation Approach]] is a recommended read for an introduction to the architecture. Key APIs for extensibility are also discussed here.

## Design Principles
Aesop has some capabilities of a streaming ETL(Extract Transform Load) system. It provides flexibility in defining each part of the ETL process. As a Change Propagation system it extends the ETL capability to also listen to data changes in the source database - the extent of this capability varies by database type.
Design principles in Aesop:
* Reliable Change detection mechanism. Should survive process failures and ability to recover and resume.
* Enable eventual consistency by guaranteeing Atleast-Once delivery of change events.
* Unified interface for change event consumers, irrespective of how and from where the events are sourced.
* Horizontally scalable event sourcing with support for partitioning and ordering within partitions.
* High-availability(Failover mainly) for various components in the change propagation pipeline
* Metrics and monitoring 

## Key components of the Aesop architecture
The key components in the Aesop architecture are:

| Component | Capability Description | Implementation notes |
|:----------|:-----------------------|:---------------------|
|  Runtime container |  Provides ability to deploy and manage life-cycle of deployed components | Trooper runtime that manages Spring Application contexts providing DI(Dependency Injection)   
|  Module management | Ability to deploy and manage multiple components fairly independently | A Runtime registry of LinkedIn Databus ServerContainer instances that are created from Spring configuration files. Also provides class-loader isolation and ability to independently start and shutdown ServerContainer instances.
| Relay | Hosts Event producers and enables consumers to register and consume events | LinkedIn Databus Relay. Enhanced in Aesop for configurability, metrics collection and admin console
| Event Producer | Sources events from source data store | LinkedIn Databus implementation ported and enhanced in Aesop. Supports Push and Pull mechanisms. Pull is based on data snapshots created using Trooper batch and Netflix Zeno
| Client & Event Consumers | Listens to change events by connecting to a Relay or Bootstrap server | LinkedIn Databus consumer implementations. Enhanced in Aesop for bootstrapping, configurability and admin console
| Bootstrap producer | Relay client that consumes events and stores it in a snapshots database | LinkedIn Databus Bootstrap producer that stores data in MySQL database. Enhanced in Aesop for configurability.
| Bootstrap server | Server for bootstrapping new event consumers and those that fall off a Relay | LinkedIn Databus Bootstrap server. Enhanced in Aesop for configurability.
 

## Logical Architecture

![Overall Architecture](https://github.com/Flipkart/aesop/raw/master/docs/Overall_architecture.png)

The typical change propagation flow in the pipeline is as follows:

* A Relay is started with one or more configured Event producers. A sample configuration of a relay with one or more Event producers is : [Sample Relay Configuration](https://github.com/Flipkart/aesop/blob/master/sample-hbase-relay/src/main/resources/external/spring-relay-config.xml)

The component separation and design abstraction has these benefits:

* Ability to reuse existing Producers, Relays and Client interfaces and implementations to create a change propagation pipeline where only event mapping and transformations need to be implemented.
* Configuration driven deployment of multiple producers, relays or consumers on a server container instance. Life-cycle isolation across multiple components deployed on the same runtime.
* Interface abstraction for most components. Enables creation and use of database specific change event producers (e.g. Postgres) and Consumers (e.g. indexing MySQL data on Lucene/Solr/Elastic Search)
* Start with Pull (snapshot based) change propagation and move to Push (replication based) implementation when data freshness matters. Move back and forth beteen the two implementations while preserving the consumer interface.
* Live monitoring using the Relay dashboard and detailed metrics via JMX

## Aesop modules
The [[Maven dependencies]] page lists the various modules of Aesop along-with a brief description of the contained implementation. You may re-visit the page to understand how the design layers and component grouping described in this page map to implementation modules.

## Extensibility
