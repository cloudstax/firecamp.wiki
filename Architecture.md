* [The Stateful Service Requirements](https://github.com/cloudstax/openmanage/wiki/Architecture#the-stateful-service-requirements)
* [Architecture](https://github.com/cloudstax/openmanage/wiki/Architecture#architecture)
* [Components](https://github.com/cloudstax/openmanage/wiki/Architecture#components)
  * [Key-Value Database](https://github.com/cloudstax/openmanage/wiki/Architecture#a-key-value-database)
  * [DNS Service](https://github.com/cloudstax/openmanage/wiki/Architecture#the-dns-service)
  * [Volume Driver](https://github.com/cloudstax/openmanage/wiki/Architecture#the-volume-driver)
  * [Catalog Service](https://github.com/cloudstax/openmanage/wiki/Architecture#the-catalog-service)
  * [Common Services](https://github.com/cloudstax/openmanage/wiki/Architecture#the-common-services)

# The Stateful Service Requirements
The stateful services have 2 basic requirements: membership and data. 

When one member moves from one node to another, the member should be able to join back the cluster as the original member. There are different ways to maintain the membership. One common option is DNS that every member keeps a well-known DNS name. When the member moves, the DNS record is updated to the new IP address. The OpenManage platform follows the DNS way. Every member is assigned a unique DNS name. The OpenManage platform binds the DNS name with the service member. When the member moves to another node, the OpenManage platform will automatically update the DNS address.

The member also needs to keep the original data by accessing the previous data volume or recovering data from other members. Recovering data from other member could take long time when data is large, and also impact other member's performance. The OpenManage platform binds the data volume with the member. When the member moves to another node, the OpenManage platform will automatically move the data volume. There is no data copy involved during the member failover.

# Architecture
The OpenManage platform is built on top of Clouds and Container Orchestration frameworks. This enables the customers to select Cloud and Container Orchestration framework freely. 

The following picture illustrates the OpenManage platform's architecture. 

![Architecture](https://s3.amazonaws.com/cloudstax/openmanage/docs/architecture.png)

# Components
The OpenManage platform has 5 major components. The Catalog service and Volume driver are 2 key components that work with the orchestration framework and coordinates other components. Please refer to [Work Flows](https://github.com/cloudstax/openmanage/wiki/Work-Flows) for how the components work together.

## A Key-Value Database
The database is the central place to store all stateful services related metadata. The database keeps the service's attributes, including the service uuid, the service members, every member's DNS name and data volume, the service config files, etc. 

There are 2 requirements for the database: 1) conditional creation/update (create-if-not-exist and update-if-match). 2) strong consistency on get/list. The customer is free to use the databases they are familiar with, as long as the database supports these 2 requirements. The platform has built-in support for AWS DynamoDB and a simple controldb. More databases will be supported in the future.

## The DNS Service
Every node will periodically refresh the DNS updates from the DNS service. Every service member will have a unique DNS name. No matter where the container runs at, the platform will keep the DNS server updated. So the members could always talk with each other.

## The Volume Driver
The Volume Driver is the central coordinator between the container orchestration framework and the OpenManage platform.

When the container orchestration framework schedules a service container to a worker node, the volume driver will talk with the database to find out which member the container serves, updates the DNS record, and mounts the data volume. By this, the service will recognize the new container as the original member. Please refer to [Service Scheduling Flow](https://github.com/cloudstax/openmanage/wiki/Work-Flows#service-scheduling-flow) for more details.

## The Catalog Service
The Catalog service manages the lifecycle of the stateful services, including deployment, upgrade, scaling, data management, etc. The Catalog service understands the differences of each service, and drives the container orchestration framework to work accordingly.

For example, to create a MongoDB ReplicaSet, users simply calls one OpenManage cli command. The Catalog service will deploy a 3 replicas MongoDB ReplicaSet on 3 availability zones of one AWS region. The Catalog service will store the service information in the Key-Value Database and manage the corresponding services/tasks on the underline container orchestration framework. For more details, please refer to [Service Creation Flow](https://github.com/cloudstax/openmanage/wiki/Work-Flows#service-creation-flow).

When users ask to upgrade the stateful service, the Catalog service will perform the service aware upgrade. For example, when upgrade a MongoDB ReplicaSet, the Catalog service will automatically detect who is the primary member, gracefully stop the mongod daemon, upgrade the primary member's container first, and then upgrade other members one by one.

## The Common Services
The platform includes a set of common services to better serve the stateful services. The common services include the service aware logging, monitoring, security, etc. As the platform binds the container with one member, the platform could naturally provide the service aware monitoring. No matter where the container of one service member moves and how many times it move, the platform keeps tracking a member's logs and metrics for the member. The platform also enforces the security. For example, restrict the access to the nodes where the stateful services run on. Only the nodes in the allowed security group could access the stateful services. 
