## How to prepare data for benchmark?

You can still use the same script in `runner/prepare_benchmark.py` to download data from Amazon S3 to a local HDFS, except that the Hadoop commands need to be updated according to your local HDFS deployment. `shark` command is no longer available in Spark SQL, while `spark-sql` command is limited to creating tables on data stored in local filesystem instead of HDFS. To create tables on data stored in HDFS, you can use `hive` command (`$HIVE_HOME/bin/hive`) to create external tables on files in HDFS as Hive is the backend of Spark SQL. You can simply replace `shark` commands in `runner/prepare_benchmark.py` with `hive` commands using the following script.

```shell
sed -i 's/\/root\/shark\/bin\/shark/<hive-path>/' runner/prepare_bencharmk.py
```

Alternatively, you can start a [Thrift JDBC/ODBC server](http://spark.apache.org/docs/latest/sql-programming-guide.html#running-the-thrift-jdbcodbc-server) and use `beeline` command (`$SPARK_HOME/bin/beeline`) to create tables via JDBC. 

For loading data only, these two methods make little difference. The second approach is more preferable for running the benchmark at scale. I will expand on the details later. 

## How to maintain Hive `metastore/` on MySQL?

By default Hive uses Derby to store metadata of its tables and the metadata will be stored in `metastore/` under the directory you run the `prepare_benchmark.sh' script for the first time. As a consequence, when you run queries elsewhere, you will run into exceptions due to missing tables, as the metadata is stored in the directory you load data initially and Derby only searches in current directory and cannot find it.  

To avoid this issue, we can use MySQL to maintain Hive metastore. [This article](https://dzone.com/articles/how-configure-mysql-metastore) walks you through the steps to set up MySQL database for Hive metastore. Everything works fine except two things:

* The article is for a local deployment, in which the MySQL server only listens to `localhost` and grant permissions to queries run locally. For a cluster deployment, you need to change `bind-address 127.0.0.1` to `bind-address 0.0.0.0` in MySQL configuration file (`/etc/mysql/my.cnf` for the MySQL installed using `apt-get` on Ubuntu) to make it listen to global. You also need to modify the query for granting permissions as follows:

  ```sql
  GRANT all on *.* to 'hiveuser'@'<cluster-subnet>' identified by 'hivepassword';
  ``` 
  You can use the wildcard `%` to represent the global.
* `mysql-connector-java.jar` needs to be added to Spark's classpath, otherwise Spark won't be able to find the MySQL JDBC driver. Spark's classpath is set as `$SPARK_CLASSPATH` in `$SPARK_HOME/conf/spark-env.sh`

## How to deploy Thrift JDBC/ODBC server?

To run experiments at scale, you need to start a [Thrift JDBC/ODBC server](http://spark.apache.org/docs/latest/sql-programming-guide.html#running-the-thrift-jdbcodbc-server) to enable running queries with multiple executors. The following line starts a Thrift server instance on a Spark cluster. [This article](https://developer.ibm.com/hadoop/2016/08/22/how-to-run-queries-on-spark-sql-using-jdbc-via-thrift-server/) gives more details about how to configure the Thrift server.

```shell
#listens on 10000 by default
$SPARK_HOME/sbin/start-thriftserver.sh  \
--master <master URI started with mesos://, spark:// or yarn://> \
--driver-memory=<memory allocated to the driver program> \
--executor-memory=<memory allocated to each executor> \
--conf spark.driver.maxResultSize=... \
--conf <configuration entries as needed> \
...
```

After the Thrift server is started, you can run SQL queries on Spark via JDBC using the `beeline` command provide in Spark (`$SPARK_HOME/bin/beeline`), which is basically the same command in Hive. To load data into Hive tables, you can run the following command:

```shell
$SPARK_HOME/bin/beeline -u "jdbc:hive2://<thrift-server-ip>:<thrift-server-port>" -n <username> -e "CREATE EXTERNAL TABLE rankings (pageURL STRING, pageRank INT, avgDuration INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY \",\" STORED AS TEXTFILE LOCATION \"/user/shark/benchmark/rankings\";"
```

Note that the location here points to an HDFS path. The HDFS for Hive can be configured in `$HIVE_HOME/conf/hive_sites.xml`. You can also copy the configuration file to `$SPARK_HOME/conf` and Spark will look at it during initialization. 

The `-n` option should not be omitted and the username should be the user who will run this script. Ignoring this option may lead to permission issues on HDFS, which we will see later. 


