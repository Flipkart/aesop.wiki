This page describes the overall Aesop architecture. It details architecture principles, system design and technologies used in building Aesop. The [[Change Propagation Approach]] is a recommended read for an introduction to the architecture.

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
| Relay | Relay that hosts Event producers and enables consumers to register and consume events| LinkedIn Databus Relay

 

## Logical Architecture

![Overall Architecture](https://github.com/Flipkart/aesop/raw/master/docs/Overall_architecture.png)