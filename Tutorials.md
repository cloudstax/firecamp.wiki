* [MongoDB Tutorials](https://github.com/cloudstax/openmanage/wiki/Tutorials#mongodb-tutorials)
  * [Create a MongoDB service](https://github.com/cloudstax/openmanage/wiki/Tutorials#create-a-mongodb-service)
  * [Find out the current master](https://github.com/cloudstax/openmanage/wiki/Tutorials#find-out-the-current-master)
  * [Create the user and user db](https://github.com/cloudstax/openmanage/wiki/Tutorials#create-the-user-and-user-db)
  * [Connect to the user db](https://github.com/cloudstax/openmanage/wiki/Tutorials#connect-to-the-user-db)
* [PostgreSQL Tutorials](https://github.com/cloudstax/openmanage/wiki/Tutorials#postgresql-tutorials)
  * [Create a PostgreSQL service](https://github.com/cloudstax/openmanage/wiki/Tutorials#create-a-postgresql-service)
  * [Create the user and user db](https://github.com/cloudstax/openmanage/wiki/Tutorials#create-the-user-and-user-db-1)
  * [Connect to the user db](https://github.com/cloudstax/openmanage/wiki/Tutorials#connect-to-the-user-db-1)

# MongoDB Tutorials
This is a simple tutorial about how to create a MongoDB service and how to use it. The [MongoDB README](https://github.com/cloudstax/openmanage/tree/master/catalog/mongodb) describes the details about the OpenManage MongoDB internal.

## Create a MongoDB service
Follow the [Installation](https://github.com/cloudstax/openmanage/wiki/Installation) guide to create a 3 nodes ECS cluster across 3 availability zones. Assume the cluster name is "t1". Could create a MongoDB cluster by:
```
openmanage-service-cli -op=create-service -service-type=mongodb -region=us-east-1 -cluster=t1 -service-name=mymongo -replicas=3 -volume-size=100 -admin=dbadmin -passwd=changeme
```

This creates a 3 replicas MongoDB ReplicaSet on 3 availability zones. Each replica has 100GB volume. The MongoDB admin is "dbadmin", password is "changeme". The DNS names of the replicas would be: mymongo-0.t1-openmanage.com, mymongo-1.t1-openmanage.com, mymongo-2.t1-openmanage.com.

Once the service is initialized, you could start using it. Note: MongoDB service creation is not fast, as the MongoDB initialization has many works to do. Below are the details of what MongoDB service creation does:
1. Create the Volumes and persist the metadata to the OpenManage DB. This is usually very fast. But if AWS is slow at creating the Volume, this step will be slow as well.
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
Connect to any replica and run "db.isMaster()": `mongo --host mymongo-0.t1-openmanage.com --eval "db.isMaster()"`

The output is like below. The "primary" is "mymongo-0.t1-openmanage.com".
```
MongoDB shell version v3.4.4
connecting to: mongodb://mymongo-0.t1-openmanage.com:27017/
MongoDB server version: 3.4.4
{
	"hosts" : [
		"mymongo-0.t1-openmanage.com:27017",
		"mymongo-1.t1-openmanage.com:27017",
		"mymongo-2.t1-openmanage.com:27017"
	],
	"setName" : "mymongo",
	"setVersion" : 1,
	"ismaster" : true,
	"secondary" : false,
	"primary" : "mymongo-0.t1-openmanage.com:27017",
	"me" : "mymongo-0.t1-openmanage.com:27017",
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
1. Connect to the Primary from the application node: `mongo --host mymongo-0.t1-openmanage -u dbadmin -p changeme --authenticationDatabase admin`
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
1. Connect to the primary from the application node: `mongo --host mymongo-0.t1-openmanage -u u1 -p u1 --authenticationDatabase memberdb`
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
This is a simple tutorial about how to create a PostgreSQL service and how to use it. The [PostgreSQL README](https://github.com/cloudstax/openmanage/tree/master/catalog/postgres) describes the details about the OpenManage PostgreSQL internal.

## Create a PostgreSQL service
Follow the [Installation](https://github.com/cloudstax/openmanage/wiki/Installation) guide to create a 3 nodes ECS cluster across 3 availability zones. Assume the cluster name is "t1". Could create a PostgreSQL cluster by:
```
openmanage-service-cli -op=create-service -service-type=postgresql -region=us-east-1 -cluster=t1 -service-name=mypg -replicas=3 -volume-size=100 -passwd=changeme -replication-user=repluser -replication-passwd=replpassword
```

This creates a 3 replicas PostgreSQL on 3 availability zones. Each replica has 100GB volume. The PostgreSQL admin is "postgres", password is "changeme". The PostgreSQL replication user is "repluser", password is "replpassword". The The DNS names of the replicas would be: mypg-0.t1-openmanage.com, mypg-1.t1-openmanage.com, mypg-2.t1-openmanage.com. By default the first replica, mypg-0 will be the primary.

PostgreSQL service creation is pretty fast. Wait till all containers are running may take some time.

## Create the user and user db
1. Connect to the Primary from the application node: `psql -h mypg-0.t1-openmanage.com -U postgres`.
2. Create a user: `CREATE USER tester WITH PASSWORD 'password';`
3. Create a db: `CREATE DATABASE testdb;`
4. Grant DB permission to user: `GRANT ALL PRIVILEGES ON DATABASE testdb to tester;`

## Connect to the user db
1. Connect to the primary from the application node: `psql -h mypg-0.t1-openmanage.com -d testdb -U tester`.
2. Create table: `CREATE TABLE guestbook (visitor_email text, vistor_id serial, date timestamp, message text);`
3. Insert record: `INSERT INTO guestbook (visitor_email, date, message) VALUES ( 'jim@gmail.com', current_date, 'This is a test.');`
4. View the record: `SELECCT * FROM guestbook;`