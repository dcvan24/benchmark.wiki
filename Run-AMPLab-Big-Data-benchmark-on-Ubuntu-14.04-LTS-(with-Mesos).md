## 0. Prepare Environment (all nodes)

* Install dependencies using `apt-get`. 

```shell
apt-get update
apt-get install -y openjdk-7-jdk 
apt-get install -y build-essential python-dev libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev     libsvn-dev
```

* Edit `/etc/hosts` to map hostnames and IP addresses of nodes in the cluster accordingly. Here we assume a cluster with 3 nodes named `spark0`, `spark1` and `spark2`.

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

* Download and install Hadoop binary, and export `$HADOOP_HOME`. (all nodes)

```shell
wget http://apache.claz.org/hadoop/common/hadoop-2.7.3/hadoop-2.7.3.tar.gz -P /opt
cd /opt 
tar zxvf hadoop-2.7.3.tar.gz
mv hadoop-2.7.3 hadoop
echo `export HADOOP_HOME=/opt/hadoop` >> ~/.bashrc
source ~/.bashrc
```

* Edit `$HADOOP_HOME/etc/hadoop/core.xml`. To fetch benchmark data from Amazon S3, you need to [acquire access key ID and secret access key from your AWS account](http://ampcamp.berkeley.edu/exercises-strata-conf-2013/launching-a-cluster.html), and fill them in `core.xml` and `~/.bashrc` (master only)

```shell
cat > $HADOOP_HOME/etc/hadoop/core.xml <<EOF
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

* Edit `$HADOOP_HOME/etc/hadoop/hdfs-site.xml` (master only). 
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
  scp -r ~/.ssh/id_rsa.pub root@$i:~
done
```

* Format name node and start HDFS (master only).
```shell
$HADOOP_HOME/bin/hdfs namenode -format
$HADOOP_HOME/sbin/start-dfs.sh
```

## 2. Install Hive
## 3. Install Mesos
## 4. Install Spark

