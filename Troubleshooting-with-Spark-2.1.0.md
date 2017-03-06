## 1. How to prepare data for benchmark?

You can still use the same script in `runner/prepare_benchmark.py` to download data from Amazon S3 to a local HDFS, except that the Hadoop commands need to be updated according to your local HDFS deployment. `shark` command is no longer available in Spark SQL, while `spark-sql` command is limited to creating tables on data stored in local filesystem instead of HDFS. To create tables on data stored in HDFS, you can use `hive` command (`$HIVE_HOME/bin/hive`) to create external tables on files in HDFS as Hive is the backend of Spark SQL. You can simply replace `shark` with `hive` in `runner/prepare_benchmark.py` as below. 

```shell
# replace this 
#/root/shark/bin/shark -e "CREATE EXTERNAL TABLE rankings (pageURL STRING, pageRank INT, avgDuration INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY \",\" STORED AS TEXTFILE LOCATION \"/user/shark/benchmark/rankings\";"
# with this
$HIVE_HOME/bin/hive -e "CREATE EXTERNAL TABLE rankings (pageURL STRING, pageRank INT, avgDuration INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY \",\" STORED AS TEXTFILE LOCATION \"/user/shark/benchmark/rankings\";"
```

Alternatively, you can start a [Thrift JDBC/ODBC server](http://spark.apache.org/docs/latest/sql-programming-guide.html#running-the-thrift-jdbcodbc-server) and use `beeline` command (`$SPARK_HOME/bin/beeline`) to create tables via JDBC. 

## 2. How to maintain Hive "metastore/" on MySQL?

By default Hive uses Derby to store metadata of its tables and the metadata will be stored in `metastore/` in the directory you run the `prepare_benchmark.sh' script for the first time. As a consequence, when you run queries elsewhere, you will run into exceptions due to missing tables, as the metadata is stored in the directory you load data initially and Derby only searches in current directory and cannot find it.  

To avoid this issue, we can use MySQL to maintain Hive metastore. [This article](https://dzone.com/articles/how-configure-mysql-metastore) walks you through the steps to set up MySQL database for Hive metastore. Everything works fine except two things:

* The article is for a local deployment, in which the MySQL server only listens to `localhost` and grant permissions to queries run locally. For a cluster deployment, you need to change `bind-address 127.0.0.1` to `bind-address 0.0.0.0` in MySQL configuration file (`/etc/mysql/my.cnf` for the MySQL installed using `apt-get` on Ubuntu) to make it listen to global. You also need to modify the query for granting permissions as follows:

  ```sql
  GRANT all on *.* to 'hiveuser'@'<cluster-subnet>' identified by 'hivepassword';
  ``` 
  You can use the wildcard `%` to represent the global.
* `mysql-connector-java.jar` needs to be added to Spark's classpath, otherwise Spark won't be able to find the MySQL JDBC driver. Spark's classpath is set as `$SPARK_CLASSPATH` in `$SPARK_HOME/conf/spark-env.sh`

## 3. Why does "spark-sql" only use one executor to run queries? How to run queries using multiple executors?

By default, `spark-sql` runs a single executor to run queries for debugging. To use multiple executors, you need to point `spark-sql` to a Spark cluster using `--master` option as below:

```shell
spark-sql --master <cluster-master URI that starts with spark://, yarn:// or mesos://> -e <queries>
```

As an alternative, you can run a [Thrift JDBC/ODBC server](http://spark.apache.org/docs/latest/sql-programming-guide.html#running-the-thrift-jdbcodbc-server) and submit queries to it using `beeline`. Spark 2.1.x comes with scripts for starting/stopping the Thrift server in `$SPARK_HOME/sbin`. [This article](https://developer.ibm.com/hadoop/2016/08/22/how-to-run-queries-on-spark-sql-using-jdbc-via-thrift-server/) elaborates on how to configure a Thrift server. The line below shows an example of starting a Thrift server. 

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

The `beeline` command provided in Spark (`$SPARK_HOME/bin/beeline`) is same as the one in Hive, which is used for interacting with a JDBC server. The line below shows an example of loading data into Hive tables using `beeline`.

```shell
$SPARK_HOME/bin/beeline -u "jdbc:hive2://<thrift-server-ip>:<thrift-server-port>" -n <username> -e "CREATE EXTERNAL TABLE rankings (pageURL STRING, pageRank INT, avgDuration INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY \",\" STORED AS TEXTFILE LOCATION \"/user/shark/benchmark/rankings\";"
```

Note that you need to specify the username with the `-n` option. It is usually the same username for running queries. It won't prompt for password if the Thrift server is not configured with authentication. Without the `-n` option, the `spark-warehouse` will be created on HDFS on behalf of an `anonymous` user but the files inside belong to the user that actually runs queries. As a consequence, it will result in permission issues on HDFS.

## 4. How to place "spark-warehouse" on HDFS? 

By default, Spark will create a directory named `spark-warehouse` in current directory where you submit queries, which holds cached data for the submitted queries. The problem is that the directory is created on the local filesystem not shared with other slaves in the cluster. As a consequence, slaves may raise exceptions due to failing to find some cached files. To address this issue, we should place this directory on a shared filesystem that is accessible by all the slaves and HDFS is an ideal selection. 

According to [JIRA(SPARK-15034)](https://issues.apache.org/jira/browse/SPARK-15034), we can control the placement of `spark-warehouse` by modifying the value of `spark.sql.warehouse.dir` in `$SPARK_HOME/conf/spark-defaults.conf` since Spark 2.0. **However, it does not work in Spark 2.1.0. We still need to use `hive.metastore.warehouse.dir` instead, which is claimed as deprecated.** 

## 5. "java.io.IOException: Filesystem closed" when running queries with "spark-warehouse" on HDFS 
[This post](http://stackoverflow.com/questions/17421218/multiples-hadoop-filesystem-instances) solves the problem by setting `fs.hdfs.impl.disable.cache` as `true` in `$SPARK_HOME/conf/hdfs-site.xml`, although I do not understand the magic behind.

## 6. "org.apache.hadoop.hive.serde2.SerDeException" when running aggregation workloads
You may run into the error below when running aggregation workloads: 

```Error: org.apache.spark.sql.AnalysisException: org.apache.hadoop.hive.ql.metadata.HiveException: java.lang.RuntimeException: MetaException(message:org.apache.hadoop.hive.serde2.SerDeException org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe: columns has 4 elements while columns.types has 2 elements!); (state=,code=0)``` 

The root cause of this problem is that [Hive does cannot interpret commas in column names correctly (HIVE-6013)](https://issues.apache.org/jira/browse/HIVE-6013), but the aggregation workloads create tables for aggregation results and do not explicitly give names to the columns in the tables. By default, SQL will use whatever given in the `SELECT` clause as the column names. For example, below is the SQL query of workload 2a:

```sql
CREATE TABLE result_cached AS SELECT SUBSTR(sourceIP, 1, 8), SUM(adRevenue) FROM uservisits_cached GROUP BY SUBSTR(sourceIP, 1, 8);
```

As a result, SQL will use `SUBSTR(sourceIP, 1, 8)` as the name for the first column in table `result_cached`. However, Hive interprets the commas as delimiters and creates 3 columns instead of 1 (a total of 4 columns plus the column of `SUM(adRevenue)`), while there are only 2 columns available in the aggregation results. Consequentially, Hive mistakenly thinks there is a mismatch of columns in the query. 

To solve the problem, we can simply give a name without commas to the column of `SUBSTR(sourceIP, 1, 8)`. For example, 

```sql
/* use AS clause to give a name to a column */
CREATE TABLE result_cached AS SELECT SUBSTR(sourceIP, 1, 8) AS A, SUM(adRevenue) FROM uservisits_cached GROUP BY SUBSTR(sourceIP, 1, 8);
```
