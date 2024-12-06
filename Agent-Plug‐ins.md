[Agent 2.0.0.2](https://github.com/mtconnect/cppagent/releases/tag/v2.0.0.2) release introduced an extensible plug-in architecture for incoming and outgoing protocols; and data transformations.
Data Transformation

The MTConnect Agent uses a [Data Transformation Pipeline](https://mtcup.org/Pipeline_Architecture) to provide a flexible and mutable mechanism for processing incoming data from various sources and allowing for reusability of common transform components.

The Agent includes an embedded mruby scripting engine to enable dynamic transformation. Learn more at [Data Transformation using Ruby](https://mtcup.org/Data-Transformation-Using-Ruby).
Third Party Plug-ins

Third party plugins include: OPC-UA MTConnect Companion Spec, NC-Link, Kafka, Influx-DB and other manufacturing standard and/or technologies.
Implementation Example

[MetaAgent](https://www.metalogi.io/products/metaagent) utilizes this plug-in architecture and provides rich set of plugins that allow for seamless data integration between MTConnect, NC-Link, and OPC UA. It also enables collection of data continuously in near real-time and time-series databases like RethinkDB, InfluxDB, ElasticSearch, and Kafka.