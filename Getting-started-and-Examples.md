This page is a quick introduction to get you started running your first Relay on aesop.

# aesop Examples
The examples that follow explore the various change propagation implementations of aesop.

## Example: Memory Relay in 5 minutes
This is the simplest example and requires no coding effort. Please refer to [[Maven Dependencies]] to setup the requisite repository location in your Maven build settings.
The sample Memory Relay employs a Event producer that generates a series of events simulating fictitious data change events.

Follow these steps to setup and run your first Memory based Relay:

* git clone aesop
* Run `mvn clean install` in `sample-memory-relay` directory. This might take a while to download aesop, Trooper and their dependencies from the various Maven repositories. 
* Start the Relay in `sample-memory-relay` directory:

```xml
java -cp "./target/sample-memory-relay-1.0.7-SNAPSHOT.jar: \
./target/lib/*" org.trpr.platform.runtime.impl.bootstrap.BootstrapLauncher \ 
./src/main/resources/external/bootstrap.xml
```

* A successful start will display a message like below on the console:

```xml
*************************************************************************
 Trooper __
      __/  \         Runtime Nature : SERVER
   __/  \__/         Component Container : com.flipkart.aesop.runtime.spring.RelayRuntimeComponentContainer
  /  \__/  \         Startup Time : 2,771 ms
  \__/  \__/         Host Name: Regu.local
     \__/
*************************************************************************
18:28:20.899 [main] INFO  o.t.p.r.i.bootstrap.spring.Bootstrap - ** Trooper Bootstrap complete **
```

* Point your browser to `http://localhost:9090`. You should see the aesop relays console : ![aesop relays console (https://github.com/Flipkart/aesop/raw/master/docs/Aesop_Relay_Dashboard_Relays.png) 