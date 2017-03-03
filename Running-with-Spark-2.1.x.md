Shark has been subsumed by Spark SQL and its code is no longer maintained. Commands in Spark SQL is quite different from those in Shark, therefore a number of modifications need to be done in this benchmark.

## Benchmark Preparation
You can still use the same script in `runner/prepare_benchmark.py` to download data from Amazon S3 to a local HDFS, except that the Hadoop commands need to be updated according to your local HDFS deployment. Different from `shark` command, `spark-sql` is provided in Spark SQL for debugging and has a limited set of functions needed for running large-scale experiments. The major limitations are the following:

* Unable to create tables using data stored in HDFS
* Unable to run queries using multiple executors

To run experiments at scale, [Thrift JDBC/ODBC server](http://spark.apache.org/docs/latest/sql-programming-guide.html#running-the-thrift-jdbcodbc-server) provided in Spark should be used together with the `beeline` command. The following line starts a Thrift server instance on a spark cluster. 

```shell
#start the thrift server, which listens on 10000 by default
$SPARK_HOME/sbin/start-thriftserver.sh  \
--master <master URI started with mesos://, spark:// or yarn://> \
--driver-memory=<memory allocated to the driver program> \
--executor-memory=<memory allocated to each executor> \
--conf spark.driver.maxResultSize=... \
--conf <configuration entries as needed> \
...
```