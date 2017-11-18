* [MongoDB Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#mongodb-tutorials)
  * [Create a MongoDB service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-mongodb-service)
  * [Find out the current master](https://github.com/cloudstax/firecamp/wiki/Tutorials#find-out-the-current-master)
  * [Create the user and user db](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-the-user-and-user-db)
  * [Connect to the user db](https://github.com/cloudstax/firecamp/wiki/Tutorials#connect-to-the-user-db)
* [PostgreSQL Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#postgresql-tutorials)
  * [Create a PostgreSQL service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-postgresql-service)
  * [Create the user and user db](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-the-user-and-user-db-1)
  * [Connect to the user db](https://github.com/cloudstax/firecamp/wiki/Tutorials#connect-to-the-user-db-1)
* [Cassandra Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#cassandra-tutorials)
  * [Create a Cassandra Service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-cassandra-service)
  * [Create the New Super User](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-the-new-super-user)
  * [Create Keyspace and User](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-keyspace-and-user)
* [ZooKeeper Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#zookeeper-tutorials)
  * [Create a ZooKeeper Service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-zookeeper-service)
  * [Create znode, user and acl](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-znode-user-and-acl)
* [Kafka Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#kafka-tutorials)
  * [Create a Kafka ZooKeeper Service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-kafka-zookeeper-service)
  * [Create a Kafka Service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-kafka-service)
  * [Create Topic, Produce and Consume Messages](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-topic-produce-and-consume-messages)
* [Redis Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#redis-tutorials)
  * [Create a Redis Service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-redis-service)
  * [Set and Get Keys](https://github.com/cloudstax/firecamp/wiki/Tutorials#set-and-get-keys)
* [CouchDB Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#couchdb-tutorials)
  * [Create a CouchDB Service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-couchdb-service)
  * [Create Database and Documents](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-database-and-documents)
* [Consul Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#consul-tutorials)
  * [Create a Consul Service](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-a-consul-service)
  * [Join a Consul Agent Node](https://github.com/cloudstax/firecamp/wiki/Tutorials#join-a-consul-agent-node)
  * [Try Consul Operations](https://github.com/cloudstax/firecamp/wiki/Tutorials#try-consul-operations)
* [ElasticSearch Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#elasticsearch-tutorials)
  * [Check ElasticSearch Cluster](https://github.com/cloudstax/firecamp/wiki/Tutorials#check-elasticsearch-cluster)
  * [Index and Search](https://github.com/cloudstax/firecamp/wiki/Tutorials#index-and-search)
* [Logstash Tutorials](https://github.com/cloudstax/firecamp/wiki/Tutorials#logstash-tutorials)
  * [Create CouchDB, ElasticSearch and Logstash services](https://github.com/cloudstax/firecamp/wiki/Tutorials#create-couchdb-elasticsearch-and-logstash-services)
  * [Write to CouchDB and Read from ElasticSearch](https://github.com/cloudstax/firecamp/wiki/Tutorials#write-to-couchdb-and-read-from-elasticsearch)

# MongoDB Tutorials
This is a simple tutorial about how to create a MongoDB service and how to use it. The [MongoDB README](https://github.com/cloudstax/firecamp/tree/master/catalog/mongodb) describes the details about the FireCamp MongoDB internal.

## Create a MongoDB service
Follow the [Installation](https://github.com/cloudstax/firecamp/wiki/Installation) guide to create a 3 nodes ECS cluster across 3 availability zones. Assume the cluster name is "t1". Could create a MongoDB cluster by:
```
firecamp-service-cli -op=create-service -service-type=mongodb -region=us-east-1 -cluster=t1 -service-name=mymongo -replicas=3 -volume-size=100 -journal-volume-size=10 -admin=dbadmin -passwd=changeme
```

This creates a 3 replicas MongoDB ReplicaSet on 3 availability zones. Each replica has 2 volumes, 10GB volume for journal and 100GB volume for data. The MongoDB admin is "dbadmin", password is "changeme". The DNS names of the replicas would be: mymongo-0.t1-firecamp.com, mymongo-1.t1-firecamp.com, mymongo-2.t1-firecamp.com.

Once the service is initialized, you could start using it. Note: MongoDB service creation is not fast, as the MongoDB initialization has many works to do. Below are the details of what MongoDB service creation does:
1. Create the Volumes and persist the metadata to the FireCamp DB. This is usually very fast. But if AWS is slow at creating the Volume, this step will be slow as well.
2. Create the service on the container orchestration framework, such as AWS ECS, and wait for all service containers running. The speed depends on how fast the container orchestration framework could start all containers.
3. Wait some time (10 seconds) for MongoDB to stabilize.
4. Start the MongoDB initialization task. The speed also depends on how fast the container orchestration framework schedules the task.
5. The initialization task does:
   * Initialize the MongoDB replication.
   * Wait some time (10 seconds) for MongoDB to stabilize.
   * Create the admin user.
   * Notify the manage server to do the post initialization work.
6. The manage server will do the post initialization works, which includes:
   * Update the mongod.conf of every replica to enable MongoDB Authentication.
   * Restart all MongoDB containers.

In case the service creation fails, please simply retry it.

## Find out the current master
Connect to any replica and run "db.isMaster()": `mongo --host mymongo-0.t1-firecamp.com --eval "db.isMaster()"`

The output is like below. The "primary" is "mymongo-0.t1-firecamp.com".
```
MongoDB shell version v3.4.4
connecting to: mongodb://mymongo-0.t1-firecamp.com:27017/
MongoDB server version: 3.4.4
{
	"hosts" : [
		"mymongo-0.t1-firecamp.com:27017",
		"mymongo-1.t1-firecamp.com:27017",
		"mymongo-2.t1-firecamp.com:27017"
	],
	"setName" : "mymongo",
	"setVersion" : 1,
	"ismaster" : true,
	"secondary" : false,
	"primary" : "mymongo-0.t1-firecamp.com:27017",
	"me" : "mymongo-0.t1-firecamp.com:27017",
	"electionId" : ObjectId("7fffffff0000000000000002"),
	"lastWrite" : {
		"opTime" : {
			"ts" : Timestamp(1499295180, 1),
			"t" : NumberLong(2)
		},
		"lastWriteDate" : ISODate("2017-07-05T22:53:00Z")
	},
	"maxBsonObjectSize" : 16777216,
	"maxMessageSizeBytes" : 48000000,
	"maxWriteBatchSize" : 1000,
	"localTime" : ISODate("2017-07-05T22:53:01.115Z"),
	"maxWireVersion" : 5,
	"minWireVersion" : 0,
	"readOnly" : false,
	"ok" : 1
}
```

## Create the user and user db
1. Connect to the Primary from the application node: `mongo --host mymongo-0.t1-firecamp.com -u dbadmin -p changeme --authenticationDatabase admin`
2. Create a DB: `use memberdb`
3. Create a user for the memberdb:
```
db.createUser(
  {
    user: "u1",
    pwd: "u1",
    roles: [
      { role: "readWrite", db: "memberdb" }
    ]
  }
)
```

## Connect to the user db
1. Connect to the primary from the application node: `mongo --host mymongo-0.t1-firecamp.com -u u1 -p u1 --authenticationDatabase memberdb`
2. Switch to memberdb: `use memberdb`
3. Insert a document:
```
db.members.insertOne(
   {
      name: "sue",
      age: 19,
      status: "P",
      likes : [ "golf", "football" ]
   }
)
```
4. Read the document: `db.members.find()`

# PostgreSQL Tutorials
This is a simple tutorial about how to create a PostgreSQL service and how to use it. The [PostgreSQL README](https://github.com/cloudstax/firecamp/tree/master/catalog/postgres) describes the details about the FireCamp PostgreSQL internal.

## Create a PostgreSQL service
Follow the [Installation](https://github.com/cloudstax/firecamp/wiki/Installation) guide to create a 3 nodes ECS cluster across 3 availability zones. Assume the cluster name is "t1". Could create a PostgreSQL cluster by:
```
firecamp-service-cli -op=create-service -service-type=postgresql -region=us-east-1 -cluster=t1 -service-name=mypg -replicas=3 -volume-size=100 -journal-volume-size=10 -passwd=changeme -replication-user=repluser -replication-passwd=replpassword
```

This creates a 3 replicas PostgreSQL on 3 availability zones. Each replica has 2 volumes, 10GB volume for journal and 100GB volume for data. The PostgreSQL admin is "postgres", password is "changeme". The PostgreSQL replication user is "repluser", password is "replpassword". The DNS names of the replicas would be: mypg-0.t1-firecamp.com, mypg-1.t1-firecamp.com, mypg-2.t1-firecamp.com. By default the first replica, mypg-0 will be the primary.

PostgreSQL service creation is pretty fast. Wait till all containers are running may take some time.

## Create the user and user db
1. Connect to the Primary from the application node: `psql -h mypg-0.t1-firecamp.com -U postgres`
2. Create a user: `CREATE USER tester WITH PASSWORD 'password';`
3. Create a db: `CREATE DATABASE testdb;`
4. Grant DB permission to user: `GRANT ALL PRIVILEGES ON DATABASE testdb to tester;`

## Connect to the user db
1. Connect to the primary from the application node: `psql -h mypg-0.t1-firecamp.com -d testdb -U tester`
2. Create table: `CREATE TABLE guestbook (visitor_email text, vistor_id serial, date timestamp, message text);`
3. Insert record: `INSERT INTO guestbook (visitor_email, date, message) VALUES ( 'jim@gmail.com', current_date, 'This is a test.');`
4. View the record: `SELECT * FROM guestbook;`


# Cassandra Tutorials
This is a simple tutorial about how to create a Cassandra service and how to use it. The [Cassandra README](https://github.com/cloudstax/firecamp/tree/master/catalog/cassandra) describes the details about the FireCamp Cassandra internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1", and the Cassandra service name is "mycas".

## Create a Cassandra service
Follow the [Installation](https://github.com/cloudstax/firecamp/wiki/Installation) guide to create a 3 nodes ECS cluster across 3 availability zones. Could create a Cassandra cluster by:
```
firecamp-service-cli -op=create-service -service-type=cassandra -region=us-east-1 -cluster=t1 -service-name=mycas -replicas=3 -volume-size=100 -journal-volume-size=10
```

This creates a 3 replicas Cassandra on 3 availability zones. Each replica has 2 volumes, 10GB volume for journal and 100GB volume for data. The DNS names of the replicas would be: mycas-0.t1-firecamp.com, mycas-1.t1-firecamp.com, mycas-2.t1-firecamp.com.

Below are the details of what Cassandra service creation steps:
1. Create the Volumes and persist the metadata to the FireCamp DB. This is usually very fast. But if AWS is slow at creating the Volume, this step will be slow as well.
2. Create the service on the container orchestration framework, such as AWS ECS, and wait for all service containers running. The speed depends on how fast the container orchestration framework could start all containers.
3. Wait some time (10 seconds) for Cassandra to stabilize.
4. Start the Cassandra initialization task. The speed also depends on how fast the container orchestration framework schedules the task.
5. The initialization task does:
   * Increase the replication factor for the system_auth keyspace to 3.
   * Notify the manage server to do the post initialization work.
6. The manage server will set the Cassandra service initialized.

In case the service creation fails, please simply retry it. Once the service is initialized, you could create a new super user.

## Create the New Super User
Cassandra has a default super user, name "cassandra" and password "cassandra". After the Cassandra service is initialized, please login to create a new superuser and disable the default "cassandra" superuser. The steps are:

1. Login to the cluster: `cqlsh mycas-0.t1-firecamp.com -u cassandra -p cassandra`
2. Create a new superuser: `CREATE ROLE newsuperuser WITH SUPERUSER = true AND LOGIN = true AND PASSWORD = 'super';`
3. Log out.
4. Login to the cluster with the new superuser: `cqlsh mycas-0.t1-firecamp.com -u newsuperuser -p super`
5. Disable the default superuser: `ALTER ROLE cassandra WITH SUPERUSER = false AND LOGIN = false;`
6. Finally, set up the roles and credentials for your application users with CREATE ROLE statements.

## Create Keyspace and User
1. Login with the new superuser: `cqlsh mycas-0.t1-firecamp.com -u newsuperuser -p super`
2. Create a keyspace and table
```
CREATE KEYSPACE test WITH REPLICATION = { 'class' : 'NetworkTopologyStrategy', 'us-east-1' : 3 };
use test;
CREATE TABLE users (userid text PRIMARY KEY, first_name text, last_name text);
```
3. Create role for the keyspace and table
```
CREATE ROLE supervisor;
GRANT MODIFY ON test.users TO supervisor;
GRANT SELECT ON test.users TO supervisor;
CREATE ROLE pam WITH PASSWORD = 'password' AND LOGIN = true;
GRANT supervisor TO pam;
LIST ALL PERMISSIONS OF pam;
```
4. Login as the new "pam" role: `cqlsh mycas-2.t1-firecamp.com -u pam -p password`
5. Insert new records:
```
use test;
insert into users (userid, first_name, last_name) values('user1', 'a1', 'b1');
select * from users;
```

# ZooKeeper Tutorials
This is a simple tutorial about how to create a ZooKeeper service and how to use it. The [ZooKeeper README](https://github.com/cloudstax/firecamp/tree/master/catalog/zookeeper) describes the details about the FireCamp ZooKeeper internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1", and the ZooKeeper service name is "myzoo".

## Create a ZooKeeper service
Follow the [Installation](https://github.com/cloudstax/firecamp/wiki/Installation) guide to create a 3 nodes ECS cluster across 3 availability zones. Could create a ZooKeeper cluster by:
```
firecamp-service-cli -op=create-service -service-type=zookeeper -region=us-east-1 -cluster=t1 -service-name=myzoo -replicas=3 -volume-size=20
```

This creates a 3 replicas ZooKeeper on 3 availability zones. The default heap size is 4g. If you want to reduce it for test such as 256MB, set -zk-heap-size=256. Each replica has 20GB volume. The DNS names of the replicas would be: myzoo-0.t1-firecamp.com, myzoo-1.t1-firecamp.com, myzoo-2.t1-firecamp.com.

## Create znode, user and acl
1. Login with zkCli.sh: `zkCli.sh -server myzoo-0.t1-firecamp.com`

2. Create a znode: `create /zk_test mydata`

3. Add a new user: `addauth digest user1:password1`

4. Set acl for the znode: `setAcl /zk_test auth:user1:password1:crdwa`

# Kafka Tutorials
This is a simple tutorial about how to create a Kafka service and how to use it. The [Kafka README](https://github.com/cloudstax/firecamp/tree/master/catalog/kafka) describes the details about the FireCamp Kafka internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1", and the Kafka service name is "mykafka".

## Create a Kafka ZooKeeper service
Follow the [Installation](https://github.com/cloudstax/firecamp/wiki/Installation) guide to create a 3 nodes ECS cluster across 3 availability zones. Could create a ZooKeeper cluster by:
```
firecamp-service-cli -op=create-service -service-type=zookeeper -region=us-east-1 -cluster=t1 -service-name=myzoo -replicas=3 -volume-size=20
```

This creates a 3 replicas ZooKeeper on 3 availability zones. Each replica has 20GB volume. The DNS names of the replicas would be: myzoo-0.t1-firecamp.com, myzoo-1.t1-firecamp.com, myzoo-2.t1-firecamp.com.

## Create a Kafka service
Create a Kafka cluster by:
```
firecamp-service-cli -op=create-service -service-type=kafka -region=us-east-1 -cluster=t1  -replicas=3 -volume-size=100 -service-name=mykafka -kafka-zk-service=myzoo
```

This creates a 3 replicas Kafka on 3 availability zones. The default heap size is 6g. If you want to reduce it for test such as 512MB, set -kafka-heap-size=512. Each replica has 100GB volume. The DNS names of the replicas would be: mykafka-0.t1-firecamp.com, mykafka-1.t1-firecamp.com, mykafka-2.t1-firecamp.com.

## Create Topic, Produce and Consume Messages
1. Create a test topic with 1 partition: `kafka-topics.sh --create --zookeeper myzoo-0.t1-firecamp.com --replication-factor 3 --partitions 1 --topic testtopic`
2. Describe the topic: `kafka-topics.sh --describe --zookeeper myzoo-0.t1-firecamp.com --topic testtopic`.
The output shows the partition leader is the first member, mykafka-0.t1-firecamp.com.
```
Topic:testtopic PartitionCount:1  ReplicationFactor:3 Configs:
  Topic: testtopic  Partition: 0  Leader: 0 Replicas: 0,1,2 Isr: 0,1,2
```
3. Produce 2 messages to the partition leader.
```
kafka-console-producer.sh --broker-list mykafka-0.t1-firecamp.com:9092 --topic testtopic
>this is message1
>this is message2
```
4. Consume the messages
```
kafka-console-consumer.sh --bootstrap-server mykafka-0.t1-firecamp.com:9092 --from-beginning --topic testtopic
this is message1
this is message2
```

# Redis Tutorials
This is a simple tutorial about how to create a Redis service and how to use it. The [Redis README](https://github.com/cloudstax/firecamp/tree/master/catalog/redis) describes the details about the FireCamp Redis internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1", and the Redis service name is "myredis".

## Create a Redis service
Create a Redis cluster by:
```
firecamp-service-cli -op=create-service -service-type=redis -region=us-east-1 -cluster=t1 -redis-shards=3 -redis-replicas-pershard=2 -volume-size=20 -service-name=myredis -redis-memory-size=4096 -redis-auth-pass=changeme
```

This creates a 3 shards Redis on 3 availability zones. Each shard has 1 master and 1 slave. The master and slave will be assigned to different availability zone, to tolerate one availability zone failure. Every container has 20GB volume. The DNS names of the members would be: 
* shard 0, master myredis-0.t1-firecamp.com, slave myredis-1.t1-firecamp.com
* shard 1, master myredis-2.t1-firecamp.com, slave myredis-3.t1-firecamp.com
* shard 2, master myredis-4.t1-firecamp.com, slave myredis-5.t1-firecamp.com.

## Set and Get Keys
1. Set Keys
```
for i in `seq 1 100`
do
  redis-cli -a changeme -h myredis-0.t1-firecamp.com -c set key$i value$i
done
```

2. Get Keys
```
for i in `seq 1 100`
do
  redis-cli -a changeme -h myredis-0.t1-firecamp.com -c get key$i
done
```

# CouchDB Tutorials
This is a simple tutorial about how to create a CouchDB service and how to use it. The [CouchDB README](https://github.com/cloudstax/firecamp/tree/master/catalog/couchdb) describes the details about the FireCamp CouchDB internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1", and the CouchDB service name is "mycouch".

## Create a CouchDB service
Create a CouchDB cluster by:
```
firecamp-service-cli -op=create-service -service-type=couchdb -region=us-east-1 -cluster=t1 -replicas=3 -volume-size=100 -service-name=mycouch -admin=admin -password=changeme
```

This creates a 3 replicas CouchDB on 3 availability zones. The database replicas will be distributed to different availability zone, to tolerate one availability zone failure. Every replica has 100GB volume. The DNS names of the members would be: mycouch-0.t1-firecamp.com, mycouch-1.t1-firecamp.com, mycouch-2.t1-firecamp.com.

## Create Database and Documents
1. Check CouchDB is running: `curl admin:changeme@mycouch-0.t1-firecamp.com:5984/`
```
{"couchdb":"Welcome","version":"2.1.0","features":["scheduler"],"vendor":{"name":"The Apache Software Foundation"}}
```
2. Check all dbs: `curl admin:changeme@mycouch-0.t1-firecamp.com:5984/_all_dbs`
```
["_global_changes","_replicator","_users"]
```
3. Create a db: `curl -X PUT admin:changeme@mycouch-0.t1-firecamp.com:5984/fruits`
```
{"ok":true}
```
4. List all dbs: `curl admin:changeme@mycouch-0.t1-firecamp.com:5984/_all_dbs`
```
["_global_changes","_replicator","_users","fruits"]
```
5. Create a doc: `curl -X PUT admin:changeme@mycouch-0.t1-firecamp.com:5984/fruits/001 -d '{ "item": "apple", "prices": 1.59 }'`
```
{"ok":true,"id":"001","rev":"1-c3e92e9cc218153b17972aff94f77475"}
```
6. Create another doc: `curl -X PUT admin:changeme@mycouch-0.t1-firecamp.com:5984/fruits/002 -d '{ "item": "orange", "prices": 1.99 }'`
```
{"ok":true,"id":"002","rev":"1-28e160edec1821bcfb2230dc7ca75a7d"}
```
7. List all docs: `curl admin:changeme@mycouch-0.t1-firecamp.com:5984/fruits/_all_docs`
```
{"total_rows":2,"offset":0,"rows":[
{"id":"001","key":"001","value":{"rev":"1-c3e92e9cc218153b17972aff94f77475"}},
{"id":"002","key":"002","value":{"rev":"1-28e160edec1821bcfb2230dc7ca75a7d"}}
]}
```
8. Get one doc: `curl admin:changeme@mycouch1-0.t1-firecamp.com:5984/fruits/001`
```
{"_id":"001","_rev":"1-c3e92e9cc218153b17972aff94f77475","item":"apple","prices":1.59}
```


# Consul Tutorials
This is a simple tutorial about how to create a Consul service and how to use it. The [Consul README](https://github.com/cloudstax/firecamp/tree/master/catalog/consul) describes the details about the FireCamp Consul internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1", and the Consul service name is "myconsul".

## Create a Consul service
Create a Consul cluster by:
```
firecamp-service-cli -op=create-service -service-type=consul -region=us-east-1 -cluster=t1 -replicas=3 -volume-size=10 -service-name=myconsul
```
Outputs:
```
The consul service created, Consul server ips [172.31.64.5 172.31.64.6 172.31.64.4]
```

This creates a 3 replicas Consul on 3 availability zones. The database replicas will be distributed to different availability zone, to tolerate one availability zone failure. Every replica has 10GB volume. The static ips of the consul servers are: "172.31.64.5 172.31.64.6 172.31.64.4"

## Join a Consul Agent Node
Launch a EC2 instance in the VPC and AppAccessSecurityGroup, which are in the output of the CloudFormation stack that launches the FireCamp cluster. Install docker on the instance, pull consul image `docker pull consul`, and then run a consul container at the client mode. 
```
sudo docker run -d --net=host -e 'CONSUL_LOCAL_CONFIG={"leave_on_terminate": true, "datacenter": "us-east-1"}' consul agent -bind=EC2InstanceAddr -retry-join=172.31.64.4 
```

## Try Consul operations
Try the consul operations on the launched EC2 instance.
1. Check Service Health: `curl http://localhost:8500/v1/health/service/consul?pretty`
2. DNS Lookup: `dig @localhost -p 8600 consul.service.consul`
3. KV Store: `curl -X PUT http://localhost:8500/v1/kv/key1 -d '{ "a": "a1", "b": "b1" }'`

# ElasticSearch Tutorials
This is a simple tutorial about how to create an ElasticSearch service and how to use it. The [ElasticSearch README](https://github.com/cloudstax/firecamp/tree/master/catalog/elasticsearch) describes the details about the FireCamp ElasticSearch internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1", and the ElasticSearch service name is "myes".

## Create an ElasticSearch service
Create a ElasticSearch cluster by:
```
firecamp-service-cli -op=create-service -service-type=elasticsearch -region=us-east-1 -cluster=t1 -replicas=3 -volume-size=10 -service-name=myes
```

This creates a 3 dedicated master nodes and 3 data nodes ElasticSearch cluster on 3 availability zones. The master nodes and data nodes will be evenly distributed to different availability zone. So the ElasticSearch service could tolerate one availability zone failure. The default heap size is 2g. To change the heap size, such as 512MB for test, set -es-heap-size=512. Every node has 10GB volume. The master node DNS names are: myes-0.t1-firecamp.com, myes-1.t1-firecamp.com, myes-2.t1-firecamp.com. The data node DNS names are: myes-3.t1-firecamp.com, myes-4.t1-firecamp.com, myes-5.t1-firecamp.com.

## Check ElasticSearch Cluster 
Launch a EC2 instance in the VPC and AppAccessSecurityGroup, which are in the output of the CloudFormation stack that launches the FireCamp cluster. Use [ElasticSearch Cluster API](https://www.elastic.co/guide/en/elasticsearch/reference/current/cluster.html) to check the cluster. The command could run against any master or data node.
1. Check cluster health: `curl -XGET 'myes-0.t1-firecamp.com:9200/_cluster/health?pretty'`
2. Check cluster state: `curl -XGET 'http://myes-3.t1-firecamp.com:9200/_cluster/state'`
3. Check cluster stats: `curl -XGET 'http://myes-5.t1-firecamp.com:9200/_cluster/stats?human&pretty'`

## Index and Search
1. Index some tweets: 
```
curl -XPUT 'http://myes-3.t1-firecamp.com:9200/twitter/doc/1?pretty' -H 'Content-Type: application/json' -d '
{
    "user": "kimchy",
    "post_date": "2009-11-15T13:12:00",
    "message": "Trying out Elasticsearch, so far so good?"
}'

curl -XPUT 'http://myes-3.t1-firecamp.com:9200/twitter/doc/2?pretty' -H 'Content-Type: application/json' -d '
{
    "user": "kimchy",
    "post_date": "2009-11-15T14:12:12",
    "message": "Another tweet, will it be indexed?"
}'

curl -XPUT 'http://myes-3.t1-firecamp.com:9200/twitter/doc/3?pretty' -H 'Content-Type: application/json' -d '
{
    "user": "elastic",
    "post_date": "2010-01-15T01:46:38",
    "message": "Building the site, should be kewl"
}'
```
2. Get the tweets:
```
curl -XGET 'http://myes-3.t1-firecamp.com:9200/twitter/doc/1?pretty=true'
curl -XGET 'http://myes-3.t1-firecamp.com:9200/twitter/doc/2?pretty=true'
curl -XGET 'http://myes-3.t1-firecamp.com:9200/twitter/doc/3?pretty=true'
```
3. Find all the tweets that kimchy posted.

Using the query string: `curl -XGET 'http://myes-3.t1-firecamp.com:9200/twitter/_search?q=user:kimchy&pretty=true'`

Using the JSON query language Elasticsearch provides:
```
curl -XGET 'http://myes-3.t1-firecamp.com:9200/twitter/_search?pretty=true' -H 'Content-Type: application/json' -d '
{
    "query" : {
        "match" : { "user": "kimchy" }
    }
}'
```

# Logstash Tutorials
This is a simple tutorial about how to create a Logstash service and how to use it with ElasticSearch and CouchDB. The [Logstash README](https://github.com/cloudstax/firecamp/tree/master/catalog/logstash) describes the details about the FireCamp Logstash internal.

This tutorial assumes the cluster name is "t1", the AWS Region is "us-east-1".

## Create CouchDB, ElasticSearch and Logstash services
1. Create a CouchDB service and create "fruits" DB.
```
firecamp-service-cli -op=create-service -service-type=couchdb -region=us-east-1 -cluster=t1 -replicas=1 -volume-size=10 -service-name=mycouch -admin=admin -password=changeme
curl -X PUT admin:changeme@mycouch-0.t1-firecamp.com:5984/fruits
```
2. Create an ElasticSearch service:
```
firecamp-service-cli -op=create-service -service-type=elasticsearch -region=us-east-1 -cluster=t1 -replicas=3 -volume-size=10 -service-name=myes
```
3. Create a Logstash service:
```
firecamp-service-cli -op=create-service -service-type=logstash -region=us-east-1 -cluster=t1 -replicas=1 -volume-size=10 -service-name=myls -ls-pipeline-file=logstash.conf -ls-container-image=cloudstax/firecamp-logstash-input-couchdb:latest
```
The logstash.conf content:
```
input {
  couchdb_changes {
    db => "fruits"
    host => "mycouch-0.t1-firecamp.com"
    port => "5984"
    username => "admin"
    password => "changeme"
  }
}

output {
  elasticsearch {
    hosts => ["myes-0.t1-firecamp.com:9200"]
    index => "couch_fruits"
  }
}
```

## Write to CouchDB and Read from ElasticSearch
Now the whole stack is setup. When the record is put into the "fruits" db in CouchDB, Logstash will read the record and put into the ElasticSearch service.

1. Write 2 records into CouchDB
```
curl -X PUT admin:changeme@mycouch-0.t1-firecamp.com:5984/fruits/001 -d '{ "item": "apple", "prices": 1.59 }'
curl -X PUT admin:changeme@mycouch-0.t1-firecamp.com:5984/fruits/002 -d '{ "item": "orange", "prices": 1.99 }'
```
2. Check Logstash pipeline status, `curl myls-0.t1-firecamp.com:9600/_node/stats/pipeline?pretty`
```
{
  "host" : "ip-172-31-66-230",
  "version" : "5.6.3",
  "http_address" : "myls-0.t1-firecamp.com:9600",
  "id" : "2219ec4a-828d-426e-a924-58268f94c3d9",
  "name" : "myls-0",
  "pipeline" : {
    "events" : {
      "duration_in_millis" : 322,
      "in" : 2,
      "out" : 2,
      "filtered" : 2,
      "queue_push_duration_in_millis" : 8
    },
    "plugins" : {
      "inputs" : [ {
        "id" : "34f9a9af49068429bb3ce14acd6ed414dc8ce380-1",
        "events" : {
          "out" : 2,
          "queue_push_duration_in_millis" : 8
        },
        "name" : "couchdb_changes"
      } ],
      "filters" : [ ],
      "outputs" : [ {
        "id" : "34f9a9af49068429bb3ce14acd6ed414dc8ce380-2",
        "events" : {
          "duration_in_millis" : 280,
          "in" : 2,
          "out" : 2
        },
        "name" : "elasticsearch"
      } ]
    },
    "reloads" : {
      "last_error" : null,
      "successes" : 0,
      "last_success_timestamp" : null,
      "last_failure_timestamp" : null,
      "failures" : 0
    },
    "queue" : {
      "type" : "memory"
    },
    "dead_letter_queue" : {
      "queue_size_in_bytes" : 2
    },
    "id" : "main"
  }
}
```
3. Query the ElasticSearch service, `curl myes-0.t1-firecamp.com:9200/couch_fruits/_search?pretty=true&q=*:*`
```
{
  "took" : 2,
  "timed_out" : false,
  "_shards" : {
    "total" : 5,
    "successful" : 5,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : 5,
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "couch_fruits",
        "_type" : "logs",
        "_id" : "AV9VvJ8Ey7UIfnP0rnZd",
        "_score" : 1.0,
        "_source" : {
          "@version" : "1",
          "doc" : {
            "prices" : 1.59,
            "item" : "apple"
          },
          "@timestamp" : "2017-10-25T22:52:25.470Z",
          "doc_as_upsert" : true
        }
      },
      {
        "_index" : "couch_fruits",
        "_type" : "logs",
        "_id" : "AV9VvLxxy7UIfnP0rnZo",
        "_score" : 1.0,
        "_source" : {
          "@version" : "1",
          "doc" : {
            "prices" : 1.99,
            "item" : "orange"
          },
          "@timestamp" : "2017-10-25T22:52:33.260Z",
          "doc_as_upsert" : true
        }
      },
      {
        "_index" : "couch_fruits",
        "_type" : "logs",
        "_id" : "AV9VyeX9y7UIfnP0rnnI",
        "_score" : 1.0,
        "_source" : {
          "@version" : "1",
          "doc" : {
            "prices" : 3.99,
            "item" : "pineapple"
          },
          "@timestamp" : "2017-10-25T23:06:55.856Z",
          "doc_as_upsert" : true
        }
      },
      {
        "_index" : "couch_fruits",
        "_type" : "logs",
        "_id" : "AV9VyNeqy7UIfnP0rnmA",
        "_score" : 1.0,
        "_source" : {
          "@version" : "1",
          "doc" : {
            "prices" : 1.59,
            "item" : "apple"
          },
          "@timestamp" : "2017-10-25T23:05:46.507Z",
          "doc_as_upsert" : true
        }
      },
      {
        "_index" : "couch_fruits",
        "_type" : "logs",
        "_id" : "AV9VyNety7UIfnP0rnmB",
        "_score" : 1.0,
        "_source" : {
          "@version" : "1",
          "doc" : {
            "prices" : 1.99,
            "item" : "orange"
          },
          "@timestamp" : "2017-10-25T23:05:46.542Z",
          "doc_as_upsert" : true
        }
      }
    ]
  }
}
```