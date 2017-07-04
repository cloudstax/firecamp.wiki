* [Service Scheduling Flow](https://github.com/cloudstax/openmanage/wiki/Work-Flows#service-scheduling-flow)
* [Service Creation Flow](https://github.com/cloudstax/openmanage/wiki/Work-Flows#service-creation-flow)

# Service Scheduling Flow
When service starts running or service container moves from one node to another, the container orchestration framework will schedule the container to one node. The container will invoke the OpenManage volume driver. The OpenManage volume driver will talk with the OpenManage KeyValue DB to find out which member the container belongs to. Then the volume driver will update the member DNS record to the DNS Service and mount the volume to the local worker node.

![Service Scheduling Flow](https://s3.amazonaws.com/cloudstax/docs/openmanage+service+scheduling+flow.png)

# Service Creation Flow
Users send the service creation request to the Catalog service. The Catalog service creates the volumes, such as AWS EBS volume, assigns the DNS names to each member, and persists the service related metadata into the OpenManage KeyValue DB. 

Then the Catalog service talks with the underline container orchestration framework to create the service. The orchestration framework schedules the service to run, which follows the above "Service Scheduling Flow". The Catalog service waits till all service containers are running. Then the Catalog service schedules the additional initialization task if necessary. For example, for a MongoDB ReplicaSet, the initialization task will initialize the ReplicaSet Primary/Standby membership, create the admin user, create the key file for the internal authentication between members, and restart all service containers.

After the service is created and initialized, the Catalog service returns success to the user.

![Service Creation Flow](https://s3.amazonaws.com/cloudstax/docs/openmanage+service+creation+flow.png)
