## Overview
In this use case, we use Brooklin to create a datastream to mirror data between two Kafka servers. We will setup a  pipeline which remotely consumes from the Kafka source and locally produce to the Kafka server in your machine.

## Use Case Summary
- Source: Kafka
- Destination: Kafka
- Connector: [`KafkaMirrorMakerConnector`](https://github.com/linkedin/brooklin/blob/master/datastream-kafka-connector/src/main/java/com/linkedin/datastream/connectors/kafka/mirrormaker/KafkaMirrorMakerConnectorTask.java)
- Transport Provider: [`KafkaTransportProvider`](https://github.com/linkedin/brooklin/blob/master/datastream-kafka/src/main/java/com/linkedin/datastream/kafka/KafkaTransportProvider.java)

## Instructions

### 1. Set up 2 independent Kafka servers
1. Download the latest [Kafka tarball](https://www.apache.org/dyn/closer.cgi?path=/kafka/2.2.0/kafka_2.12-2.2.0.tgz) and untar it.
   ```bash
   tar -xzf kafka_2.12-2.2.0.tgz
   cd kafka_2.12-2.2.0
   ```

2. Create 2 different `server.properties` files for the 2 different Kafka servers you want to set up.
   ```bash
   # You can use the copy command on Windows instead
   cp config/server.properties config/server-src.properties
   cp config/server.properties config/server-dest.properties
   ```

3. Edit these 2 config files to specify different values for the `log.dirs`, `zookeeper.connect`, and `listeners`. You can do that manually or use the commands below.
   ```bash
   sed -ie 's/\/tmp\/kafka-logs/\/tmp\/kafka-logs\/src/; s/localhost:2181/localhost:2181\/src/' config/server-src.properties 
   echo listeners=PLAINTEXT://:9092 >> config/server-src.properties

   sed -ie 's/\/tmp\/kafka-logs/\/tmp\/kafka-logs\/dest/; s/localhost:2181/localhost:2181\/dest/' config/server-dest.properties
   echo listeners=PLAINTEXT://:9093 >> config/server-dest.properties
   ```

3. Start a ZooKeeper server
   ```bash
   bin/zookeeper-server-start.sh config/zookeeper.properties &
   ```
4. Start 2 Kafka servers (we'll call them `source` and `destination`)
   ```bash
   bin/kafka-server-start.sh config/server-src.properties &
   bin/kafka-server-start.sh config/server-dest.properties &
   ```

### 2. Set up Brooklin
1. Download the latest tarball (tgz) from [Brooklin releases](https://github.com/linkedin/brooklin/releases/) to a convenient location on your computer.
2. Untar the Brooklin tarball
    ```bash
    tar -xzf brooklin-1.0.0.tgz
    cd brooklin-1.0.0 
    ```
3. Run Brooklin
    ```bash
    bin/brooklin-server-start.sh config/server.properties
    ```

### 3. Create a Datastream
1. Create a datastream to stream the contents of any file of your choice to Kafka.  
    ```bash
    # Replace NOTICE below with a file path of your choice or leave it as 
    # is if you would like to use the NOTICE file as an example text file
      bin/brooklin-rest-client.sh -o CREATE -u http://localhost:32311/ -n first-BMM-stream -s kafka://${SOURCE_KAFKA}:9092/test -c kafka -t kafka -m '{"owner":"test-user","system.reuseExistingDestination":"false"}'
    ```

    Here are the options we used to create this datastream:
    ```
    -o CREATE                                       The operation is datastream creation
    -u http://localhost:32311/                      Datstream Management Service URI
    -n first-file-datastream                        Datastream name
    -s kafka://${SOURCE_KAFKA}:9092/test            Datastream source URI
    -c kafka                                        Connector name ("kafka" refers to KafkaMirrorConnector)
    -t kafka                                        Transport provider name ("kafka" refers to KafkaTransportProvider)
    -m '{"owner":"test-user","system.reuseExistingDestination":"false"}' Datastream metadata
    ```
   For source, it's required to have URI started with kafka:// or kafkassl://. The topic name or regex should be put in the URI, too. The URI format is kafka://${SOURCE}:9092/${TOPIC_REGEX}   

   For Datastream metadata, specifying the owner is mandatory. It's also required to specify system.reuseExistingDestination to be false in the case for Kafka mirroring so that datastream won't dedup the datastream based on the existing destination.

2. Verify the datastream creation by requesting all datastream metadata from Brooklin.
   ```bash
   bin/brooklin-rest-client.sh -o READALL -u http://localhost:32311/
   ```

3. Additionally, you can view some more information about the different `Datastreams` and `DatastreamTasks` by querying the health monitoring REST endpoint of the Datastream Management Service.
   ```bash
   curl -s "http://localhost:32311/health"
   ```

### 4. Verify the data transfer to Kafka
1. Verify a Kafka topic has been created in the dest machine(your local box), hook up the Kafka console consumer
    ```bash    
    cd <kafka-dir>  # Replace with Kafka directory
    bin/kafka-topics.sh --list --bootstrap-server localhost:9092
    bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
    ```
2. Open another terminal, verify a Kafka topic has been created in the source Kafka server, send some messages there.
    ```bash
    cd <kafka-dir>  # Replace with Kafka directory
    bin/kafka-topics.sh --list --bootstrap-server ${SOURCE_KAFKA}:9092
    bin/kafka-console-producer.sh --broker-list ${SOURCE_KAFKA}:9092 --topic test
    ```
    You should be able to see Kafka events popping up in the console consumer

### 5. Pause and resume
You can pause the datasteam if want to stop mirroring temporarily
```
bin/brooklin-rest-client.sh -o PAUSE -u http://localhost:32311/ -n first-BMM-stream
```
Similar, you can resume a paused datastream
```
bin/brooklin-rest-client.sh -o RESUME -u http://localhost:32311/ -n first-BMM-stream
```

### 6. Subscribe multiple topics
To subscribe multiple topics, you can replace the topic "test" with regex in the kafka source string. Ex: kafka://${SOURCE_KAFKA}:9092/^\(.*\). 

### 7. Stop Brooklin, Kafka, and ZooKeeper
When you are done, run the following commands to stop all running apps.
```bash
# Replace <brooklin-dir> and <kafka-dir> with Brooklin and Kafka directories, respectively
<brooklin-dir>/bin/brooklin-server-stop.sh
<kafka-dir>/bin/kafka-server-stop.sh
<kafka-dir>/bin/zookeeper-server-stop.sh
```