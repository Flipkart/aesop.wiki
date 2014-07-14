This page lists Maven Dependencies for applications that intend to use aesop libraries.

## aesop release repository
aesop builds are distributed via the [Clojars](https://clojars.org/) community maintained repository for open source libraries. 

Add the following repository to your Maven settings or project POM build file to access releases builds:

```xml
<repository>
    <id>clojars</id>
    <name>Clojars repository</name>
    <url>https://clojars.org/repo</url>
</repository>
```

## Maven artifacts
aesop is made up of multiple modules. These modules allow users to compose/create Relays using existing event producers and consumers (or) create own relay implementations for data stores that are yet not readily available in aesop.
Version of these artifacts map to stable releases. For e.g. **1.0.0** for Version 1.0.0.

### Samples
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.aesop     | sample-memory-relay   |    Simple Memory based Event producer and Relay
| com.flipkart.aesop     | sample-client   |    Simple Consumer that logs consumed events      