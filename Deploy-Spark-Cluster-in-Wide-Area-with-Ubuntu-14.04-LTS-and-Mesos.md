## 0. Prepare Environment (all nodes)

* Install dependencies using `apt-get`

```shell
apt-get update
apt-get install -y openjdk-7-jdk 
apt-get install -y build-essential python-dev libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev     libsvn-dev
```

* Edit `/etc/hosts` to map hostnames and IP addresses of nodes in the cluster accordingly. Here we assume a cluster with 3 nodes named `spark0`, `spark1` and `spark2`

```shell
cat >> /etc/hosts <<EOF
172.16.1.1 spark0
172.16.1.2 spark1
172.16.1.3 spark2
EOF
```
 
* Append `$JAVA_HOME` to `~/.bashrc`
```shell
echo 'export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64' >> ~/.bashrc
source ~/.bashrc
```

## 1. Install HDFS

* Download and install Hadoop binary, and export `$HADOOP_HOME` (all nodes)

```shell
wget http://apache.claz.org/hadoop/common/hadoop-2.7.3/hadoop-2.7.3.tar.gz -P /opt
cd /opt 
tar zxvf hadoop-2.7.3.tar.gz
mv hadoop-2.7.3 hadoop
echo 'export HADOOP_HOME=/opt/hadoop' >> ~/.bashrc
source ~/.bashrc
```

* Edit `$HADOOP_HOME/etc/hadoop/core-site.xml`. To fetch benchmark data from Amazon S3, you need to [acquire access key ID and secret access key from your AWS account](http://ampcamp.berkeley.edu/exercises-strata-conf-2013/launching-a-cluster.html), and fill them in `core-site.xml` and `~/.bashrc` (all nodes)

```shell
cat > $HADOOP_HOME/etc/hadoop/core-site.xml <<EOF
<configuration>
  <property>
    <name>hadoop.tmp.dir</name>
    <value>/opt/hadoop/tmp</value>
  </property>
  <!-- This configuration makes the name node listen on port 54310 -->
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://spark0:54310</value>
  </property>
  <property>
    <name>fs.s3n.awsAccessKeyId</name>
    <value>[AWS-ACCESS-KEY-ID]</value>
  </property>
  <property>
    <name>fs.s3n.awsSecretAccessKey</name>
    <value>[AWS-SECRET-ACCESS-KEY]</value>
  </property>
</configuration>
EOF
cat >> ~/.bashrc <<EOF
export AWS_ACCESS_KEY_ID=[AWS-ACCESS-KEY-ID]
export ASW_SECRET_ACCESS_KEY=[AWS-SECRET-ACCESS-KEY]
EOF
```

* Export `JAVA_HOME` in `$HADOOP_HOME/etc/hadoop/hadoop-env.sh` (all nodes)
```shell
echo 'export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64' >> $HADOOP_HOME/etc/hadoop/hadoop-env.sh
```

* Edit `$HADOOP_HOME/etc/hadoop/hdfs-site.xml` (all nodes)
```shell
cat > $HADOOP_HOME/etc/hadoop/hdfs-site.xml <<EOF
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/opt/hadoop/hdfs/namenode</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/opt/hdfs/datanode</value>
  </property>
  <property>
    <name>dfs.namenode.rpc-bind-host</name>
    <value>0.0.0.0</value>
  </property>
  <property>
    <name>dfs.permissions</name>
    <value>false</value>
  </property>
</configuration>
EOF
```

* Add slaves to `$HADOOP_HOME/etc/hadoop/slaves`
```shell
cat > $HADOOP_HOME/etc/hadoop/slaves <<EOF
spark0
spark1
spark2
EOF
```

* Generate SSH key pair for nodes to communicate via SSH (master only)
```shell
ssh-keygen -t rsa -N ''
for i in $(cat $HADOOP_HOME/etc/hadoop/slaves);do
  scp -r ~/.ssh/id_rsa.pub root@$i:~/.ssh
done
```

* Format name node and start HDFS (master only)
```shell
$HADOOP_HOME/bin/hdfs namenode -format
$HADOOP_HOME/sbin/start-dfs.sh
```

## 2. Install Hive

* Download and install Hive binary, and export `$HIVE_HOME`(all nodes).
```
wget http://apache.claz.org/hive/hive-2.1.1/apache-hive-2.1.1-bin.tar.gz -P /opt
cd /opt 
tar zxvf apache-hive-2.1.1-bin.tar.gz
mv apache-hive-2.1.1-bin hive
echo 'export HIVE_HOME=/opt/hive' >> ~/.bashrc
source ~/.bashrc
```

* Export `$HADOOP_HOME` in `$HIVE_HOME/conf/hive-env.sh` (all nodes).
```shell
echo 'export HADOOP_HOME=/opt/hadoop' >> $HIVE_HOME/conf/hive-env.sh
```

* Install MySQL to store "metastore", which contains metadata of Hive tables. This step is **optional but highly recommended** (master only).
```shell
apt-get install -y mysql-server libmysql-java
sed -i 's/127.0.0.1/0.0.0.0/g' /etc/mysql/my.cnf
/etc/init.d/mysql restart
```

* Install MySQL Java driver on slave nodes (slaves only)
```shell
apt-get install -y libmysql-java
```

Then log into MySQL to set up the account and database for "metastore".
```sql
CREATE DATABASE metastore;
USE metastore;
SOURCE $HIVE_HOME/scripts/metastore/upgrade/mysql/hive-schema-2.1.0.mysql.sql;
CREATE USER 'hiveuser'@'%' IDENTIFIED BY 'hivepassword'; 
GRANT all on *.* to 'hiveuser'@'%' identified by 'hivepassword';
flush privileges;
```

* Edit `$HIVE_HOME/conf/hive-site.xml` (master only). 
```shell
cat > $HIVE_HOME/conf/hive-site.xml << EOF
<configuration>
   <property>
      <name>fs.default.name</name>
      <value>hdfs://spark0:54310</value>
   </property>
   <property>
      <name>fs.defaultFS</name>
      <value>hdfs://spark0:54310</value>
   </property>
   <property>
      <name>mapred.job.tracker</name>
      <value>NONE</value>
   </property>
   <property>
      <name>mapreduce.framework.name</name>
      <value>NONE</value>
   </property>
   <property>
      <name>fs.hdfs.impl.disable.cache</name>
      <value>true</value>
   </property>
   <property>
      <name>javax.jdo.option.ConnectionURL</name>
      <value>jdbc:mysql://spark0/metastore?createDatabaseIfNotExist=true</value>
      <description>metadata is stored in a MySQL server</description>
   </property>
   <property>
      <name>javax.jdo.option.ConnectionDriverName</name>
      <value>com.mysql.jdbc.Driver</value>
      <description>MySQL JDBC driver class</description>
   </property>
   <property>
      <name>javax.jdo.option.ConnectionUserName</name>
      <value>hiveuser</value>
      <description>user name for connecting to mysql server</description>
   </property>
   <property>
      <name>javax.jdo.option.ConnectionPassword</name>
      <value>hivepassword</value>
      <description>password for connecting to mysql server</description>
   </property>
</configuration>
EOF
```

Note that if you do not use MySQL to store "metastore", by default Hive uses Derby to host this metadata. Make sure you have Derby installed on your machine and configure `javax.jdo.option.ConnectionURL` property accordingly per your Derby installation.

* Populate Hive configuration to Spark (master only)
```shell
cp $HIVE_HOME/conf/hive-site.xml $SPARK_HOME/conf
```

## 3. Install Mesos (all nodes)

* Download and install Mesos
```shell
wget http://www.apache.org/dist/mesos/1.1.0/mesos-1.1.0.tar.gz -P /opt
cd /opt
tar zxvf mesos-1.1.0.tar.gz 
mv mesos-1.1.0 mesos
mkdir mesos/build
cd mesos/build
../configure 
# adjust number of cores as per your hardware to accelerate the 
# compiling process (which takes a long time using a single core)
make -j4
make -j4 check
make install
```

  You may see test failures related to lack of Docker installation, which will not affect the use of Mesos to my experience.

* Start Mesos master (master only)
```shell
mkdir -p /var/lib/mesos/master
$MESOS_HOME/build/bin/mesos-master.sh --ip=0.0.0.0 --work_dir=/var/lib/mesos/master
```

* Start Mesos agent (slaves only)
```shell
mkdir -p /var/lib/mesos/slave
$MESOS_HOME/build/bin/mesos-agent.sh --master=spark0:5050 --work_dir=/var/lib/mesos/slave
```

* (Optional) For those who work with floating IPs

If you are working on VMs on OpenStack, you may have trouble binding to the floating IPs assigned by OpenStack. The workaround is to create virtual NICs on the VMs and advertise the floating IPs when starting Mesos master and agents.

```shell
# assume the primary NIC is eth0
# note: set netmask to 0.0.0.0 if the floating IP is public
ifconfig eth0:0 <floating-ip-address> netmask 0.0.0.0

# on master
$MESOS_HOME/build/bin/mesos-master.sh --ip=0.0.0.0 --work_dir=/var/lib/mesos/master --advertise_ip=<floating-ip-address>

# on slaves
$MESOS_HOME/build/bin/mesos-agent.sh --master=spark0:5050 --work_dir=/var/lib/mesos/slave --advertise_ip=<floating-ip-address>
```

## 4. Install Spark
* Install Scala (all nodes)
```shell
wget http://downloads.lightbend.com/scala/2.11.7/scala-2.11.7.deb -P /opt
dpkg -i /opt/scala-2.11.7.deb
```

* Download and install Spark binary, and export `$SPARK_HOME` (all nodes)
```shell
wget http://d3kbcqa49mib13.cloudfront.net/spark-2.1.0-bin-hadoop2.7.tgz -P /opt
cd /opt
tar zxvf spark-2.1.0-bin-hadoop2.7.tgz 
mv spark-2.1.0-bin-hadoop2.7 spark
echo 'export SPARK_HOME=/opt/spark' >> ~/.bashrc
source ~/.bashrc
```

**Note:** Spark needs to be installed at the same locations across master and slaves in this setup, otherwise executor backends may fail to start on slaves due to failing to locate relevant executables.

* Edit `$SPARK_HOME/conf/spark-env.sh` (master only)
```shell
cat > $SPARK_HOME/conf/spark-env.sh <<EOF

# cannot be omitted, otherwise Spark will complain about $JAVA_HOME not set
export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64

# adjust as per your hardware
export SPARK_WORKER_CORES=8
export SPARK_LOCAL_DIRS=/tmp/spark

# add MySQL Java client driver to Spark's classpath so that Spark can interact with
# "metastore" in MySQL. This variable is deprecated in Spark 2.1.0 and should be set 
# in "spark-defaults.conf" instead 
export SPARK_CLASSPATH=\$SPARK_CLASSPATH:/usr/share/java/mysql-connector-java-5.1.28.jar

# add reference to Mesos Java library so that Spark can subscribe resources offered 
# by Mesos
export MESOS_NATIVE_JAVA_LIBRARY=/usr/local/lib/libmesos.so

EOF
```

* Edit `$SPARK_HOME/conf/spark-defaults.conf` (master only)
```shell
cat > $SPARK_HOME/conf/spark-defaults.conf <<EOF

# enable logging application history
spark.eventLog.enabled true
spark.eventLog.dir hdfs://spark0:54310/log
spark.history.fs.logDirectory hdfs://spark0:54310/log

# place Spark SQL warehouse on a file system shared across slaves,
# otherwise tasks may fail due to missing cached data
spark.sql.warehouse.dir hdfs://spark0:54310/spark-warehouse

# Mesos resource management specs
spark.executor.memory 2g
spark.executor.cores 1
spark.mesos.executor.home /opt/spark

# let driver program listen to global
spark.driver.bindAddress 0.0.0.0
EOF
```

* Specify slaves as we did for HDFS, so simply copy the `slaves` file from `$HADOOP_HOME` (master only)
```shell
cp $HADOOP_HOME/etc/hadoop/slaves $SPARK_HOME/conf
```

* Add executable paths to `$PATH`
```shell
echo 'export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$HIVE_HOME/bin' >> ~/.bashrc 
source ~/.bashrc
```

**Note:** Keep the order of directories as it is in this example. Spark and Hadoop have some executables overlapped in file name, among which the Hadoop counterparts are mostly deprecated. Putting Hadoop executable paths before Spark's will make Linux always execute those Hadoop commands when you attempting to run Spark counterparts.

* Start Spark cluster
```shell
start-all.sh
```

## 5.Validate the Installation
Mesos dashboard URL: `http://<master-ip-addr>:5050`

Spark history server URL: `http://<master-ip-addr>:18080`

Spark job tracking URL (only available when running jobs): `http://<master-ip-addr>:4040` 

## 6.Troubleshooting



