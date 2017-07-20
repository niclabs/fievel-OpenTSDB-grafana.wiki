Welcome to the fievel-OpenTSDB-grafana wiki!



**What is it?**

Fievel-OpenTSDB-grafana is an application originally projected to parse and send RataDNS-Fievel metrics, that include DNS queries and answers details such as domains, IPs and record types, to Prometheus monitoring system; in order to easily store, aggregate and visualize this information.

Due to the vast amount of timeseries required to be stored, OpenTSDB database was incorporated for this purpose as it can handle multiple tags, store several timeseries, and manage its own query language.



**Requirements**

- OpenTSDB
- Redis: Fievel publishes its output in some Redis Pubsub channels that fievel-OpenTSDB-grafana listens to.
- Python3 along with some libraries:
	- Potsdb: OpenTSDB's Python client
	- Requests: HTTP requests
	- Redis
	- Json
	- Time
	- Subprocess
	- Threading
	- Signal
	- Os
- Hbase: OpenTSDB uses it for storage
	-Java
- Grafana: for visualization
- Prometheus and Prometheus' pushgateway



**How it works**

Fievel's output is published in some Redis pubsub channels where fievel-OpenTSDB-grafana's threads obtains the information from. After parsing the data as json and interpreting it, potsdb client allows to easily send it to OpenTSDB database using timestamps, tags and metric names.

Grafana has OpenTSDB as a default datasource, so it is pretty simple to query, filter, aggregate and visualize its data in multiple graphs and dashboards. However, one of the dashboards designed in this repository wasn't able to obtain the graph simply by Grafana features. In particular, it pretends to maintain an updatable list of the Top domains and clients interacting with the monitored DNS servers; that is, the ones that have made more queries in a specified period of time. Even though the OpenTSDB's query language does support this functionality, it uses a especial type of query that Grafana does not implement: 'gexp.' That is why this job was left also to the application, that executes the query periodically by HTTP protocol to update the list.

Finally, Prometheus can't handle the amount of timeseries that are meant to be stored in the TopK dashbaord. But it can handle the metrics sent to the Answers&Queries Dashboard in Grafana. OpenTSDB also does and it is more reliable, so it is not really necessary to use Prometheus, but the option is still supported. Fievel-OpenTSDB-grafana just sends the metrics through Prometheus' Pushgateway in this case.



**Installation & Configuration**

* Fievel

You can run several Fievel instances. The only important thing is to configure it to publish the output of each Preliminar Reducer in the Redis Server by modifying the 'fievel.json' file with the next line: "OutputMethod": "redis".

[Fievel on github](https://github.com/niclabs/ratadns-fievel)


* Prometheus & Grafana

One simple way to run both using Docker is described in this [niclabs' repository](https://github.com/niclabs/prometheus-monitoring)


* Python3 and Libraries:

They can be installed by using pip install

[Potsdb on github](https://github.com/orionvm/potsdb)


* OpenTSDB and Hbase:

Please refer to the [OpenTSDB's documentation](http://opentsdb.net/docs/build/html/installation.html#id1)

In addition, you'll have to modify the 'opentsdb.conf' file:

1. Set the respective http.staticroot and http.cachedir
2. Set tsd.core.auto_create_metrics to true
3. Add this lines to Core:
	- tsd.core.meta.enable_realtime_ts=true
	- tsd.core.meta.enable_tsuid_tracking=true

Yet, an opentsdb.config file is attached in the repository, so you can just copy and paste it. However, you will still have to do number 1 in the instructions above. A route where OpenTSDB can read it is /etc, so permissions will be needed.


* Grafana

By this point you should be able to open Grafana and log in as administrator (username is admin and the pass will be in the 'run.sh' file if you are using [niclabs/prometheus-monitoring](https://github.com/niclabs/prometheus-monitoring)).

First, add the OpenTSDB datasource to Grafana: name OpenTSDB, version 2.3 and the corresponding Url (not localhost if you are running it on Docker).

Then, import the dashboards that you will find in this repository.

* Pushgateway

If you plan to use Prometheus, install the PushGateway and modify the prometheus.yml file to scrape its metrics, with a scrape_interval of 1s to keep up with Fievel. It defaults to port 9091.

* Fievel-OpenTSDB-grafana

Use the 'config.json' file to configure the application:

1. Set the Redis and OpenTSDB address and port
2. Set the OpenTSDB path
3. kDomainsToStore and kIpsToStore are the amount of datapoints you are storing from each Fievel output. It selects the ones that were more frequent on it.
4. topKDomainsQuery and topKClientsQuery have to do with the updatable Top lists in Grafana. You can specify the start time in seconds, minutes, hours, days, weeks or years ago; the end time also in a specified period ago; 
a subsample period to aggregate the datapoints (possibly you will want start-end); and a k value that specifies the length of the lists.
5. topQueryTimeout in the case that the query fails (in seconds).
6. topListsRefreshingTime that specifies the interval of time between each query to update the Top lists.

Run parser.py to start receiving metrics from Fievel and start sending them to Prometheus and OpenTSDB. Run parserOpenTSDB.py if you plan to use OpenTSDB only. And parserPrometheus.py for just using Prometheus as destination.

**Other things to consider**

- Delete

If you want to delete data, OpenTSDB provides both shell scripts and a http api for this purpose, just refer to its [documentation](http://opentsdb.net/docs/build/html/index.html).
In case you want data to be automatically deleted, you have to alter the hbase tables. You can do this by running its shell: ./bin/hbase shell

Next, you should set a TTL to both datapoints and metadata by running the following commands:

alter 'tsdb′, NAME => 't′, TTL => time-in-seconds

alter 'tsdb-meta′, NAME => 'name′, TTL => time-in-seconds

- Grafana gexp support

As mentioned in **how it works** section, the application is performing a query that Grafana doesn't actually support, but it would be great if it does, as indicated in this [issue](https://github.com/grafana/grafana/issues/3805).

- OpenTSDB query bug

Another issue is that the Top lists do not always return the expected values, due to some 'empty' values that the query returns. Apparently, this regards to the following github issues in OpenTSDB: [issue1](https://github.com/OpenTSDB/opentsdb/issues/672), [issue2](https://github.com/OpenTSDB/opentsdb/issues/540). So we should wait for this to be solved in future releases of OpenTSDB.

**Future Work**

- Try other specialized databases as OpenTSDB showed a good result but it is still in development.
- The QueriesSummaryListener actually does a lot of work, it would be a nice idea to relieve it by implementing threads or finding another way to make it simpler.
- Wait for the issues mentioned before to improve and make the system faster and more reliable
- Make the installation and running process simpler by using Docker