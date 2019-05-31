## Overview

 - The listing below documents all configuration properties of Brooklin's server application. However, it does not capture properties specific to certain `Connectors` or `TransportProviders`. These can be found on the individual wiki pages of the respective components.

- These properties are typically provided to Brooklin through a [Java properties](https://docs.oracle.com/javase/7/docs/api/java/util/Properties.html#load(java.io.Reader)) file. An example is located at https://github.com/linkedin/brooklin/blob/master/config/server.properties

## Config Properties

#### `brooklin.server.connector.<connectorName>.factoryClassName` <sup>(Required)</sup>
  - Fully-qualified `Connector` factory class name
  - Factory class must implement the [`ConnectorFactory`](https://github.com/linkedin/brooklin/blob/master/datastream-server-api/src/main/java/com/linkedin/datastream/server/api/connector/ConnectorFactory.java) interface.
  - `<connectorName>` must match one of the names specified in [`brooklin.server.connectorNames`](#brooklinserverconnectornames)
  - One such property is required for every `Connector` name specified in [`brooklin.server.connectorNames`](#brooklinserverconnectornames)
  - Please refer to individual `Connector` wiki pages for specific config properties

#### `brooklin.server.connectorNames` <sup>(Required)</sup>
  - A comma-separated list of `Connector` names 
  - `Connector` names can be arbitrary strings
  - `Connector` names are used to identify them in configuration options and `Datastream` operations 
  - At least one `Connector` name must be provided

#### `brooklin.server.coordinator.cluster` <sup>(Required)</sup>
  - Brooklin cluster name                     
  - Also the name of the top-level znode for a Brooklin cluster in ZooKeeper

#### `brooklin.server.coordinator.zkAddress` <sup>(Required)</sup>
  - ZooKeeper URL                             
  - Address of ZooKeeper instance to use for maintaining metadata about `Coordinators`, `Datastreams`, and `DatastreamTasks`

#### `brooklin.server.csvMetricsDir`
  - Metrics reports directory
  - Directory where CSV metrics reports are generated

#### `brooklin.server.diag.path`
  - Datastream Management Service (DMS) health-monitoring REST endpoint path
  - Default is empty string

#### `brooklin.server.diag.port`
  - Datastream Management Service (DMS) health-monitoring REST endpoint port
  - Default is [`brooklin.server.httpPort`](#brooklinserverhttpport)

#### `brooklin.server.httpPort`
  - Datastream Management Service (DMS) port        
  - This is the port used by the `HttpJettyServer` of the DMS service
  - Specifying 0 causes a port to be selected at random (default)

#### `brooklin.server.serde.<serdeName>.factoryClassName`
  - Fully-qualified `SerDe` factory class name
  - Factory class must implement the [`SerdeAdminFactory`](https://github.com/linkedin/brooklin/blob/master/datastream-server-api/src/main/java/com/linkedin/datastream/server/api/serde/SerdeAdminFactory.java) interface
  - Not required unless [`brooklin.server.serdeNames`](#brooklinserverserdenames) is non-empty
  - `<serdeName>` must match one of the names specified in [`brooklin.server.serdeNames`](#brooklinserverserdenames)
  - One such property is required for every `SerDe` name specified in [`brooklin.server.serdeNames`](#brooklinserverserdenames)

#### `brooklin.server.serdeNames`
  - A comma-separated list of `SerDe` (Serializer/Deserializer) names
  - `SerDe` names can be arbitrary strings
  - `SerDe` names are used to identify them in configuration options and `Datastream` operations 

#### `brooklin.server.transportProvider.<transportProviderName>.factoryClassName` <sup>(Required)</sup>
  - Fully-qualified `TransportProvider` factory class name
  - Factory class must implement the [`TransportProviderAdminFactory`](https://github.com/linkedin/brooklin/blob/master/datastream-server-api/src/main/java/com/linkedin/datastream/server/api/transport/TransportProviderAdminFactory.java) interface
  - `<transportProviderName>` must match one of the names specified in [`brooklin.server.transportProviderNames`](#brooklinservertransportprovidernames)
  - One such property is required for every `TransportProvider` name specified in [`brooklin.server.transportProviderNames`](#brooklinservertransportprovidernames)
  - Please refer to individual `TransportProvider` wiki pages for specific config properties

#### `brooklin.server.transportProviderNames` <sup>(Required)</sup>
  - A comma-separated list of `TransportProvider` names
  - `TransportProvider` names can be arbitrary strings
  - `TransportProvider` names are used to identify them in configuration options and `Datastream` operations 
  - At least one `TransportProvider` name must be provided