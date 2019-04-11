<p align="center">
  <img src="https://github.com/linkedin/brooklin/blob/master/images/brooklin-logo.svg" alt="Brooklin logo" width="300">
</p>

Brooklin is a distributed system intended for streaming data between various heterogeneous source and destination systems with high reliability and throughput at scale. It features an extensible API that enables writing new extensions (Connectors) to support consuming/producing data from/to new systems.

Some of its common use cases are:
- Streaming database change events in [Change Data Capture](https://en.wikipedia.org/wiki/Change_data_capture) scenarios
- Mirroring Kafka clusters
- Moving data from between cloud and on-prem services in real time
- Making cold data from Apache Hadoop available as adjunct data for real-time stream processing

