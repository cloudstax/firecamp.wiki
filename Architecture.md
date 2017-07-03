# The Stateful Service Requirements
The stateful services have 2 basic requirements: membership and data. 

When one member moves from one node to another, the member should be able to join back the cluster as the original member. There are different ways to maintain the membership. One common option is DNS that every member keeps a well-known DNS name. When the member moves, the DNS record is updated to the new IP address. The OpenManage platform follows the DNS way. Every member has a DNS name. The OpenManage platform binds the DNS name with the service member. When the member moves to another node, the OpenManage platform will automatically update the DNS address.

The member also needs to keep the original data by accessing the previous data volume or recovering data from other members. Recovering data from other member could take long time when data is large, and also impact other member's performance. The OpenManage platform binds the data volume with the member. When the member moves to another node, the OpenManage platform will automatically move the data volume. There is no data copy involved during the member failover.

# Architecture
The OpenManage platform is built on top of Clouds and Container Orchestration frameworks. This enables the customers to select Cloud and Container Orchestration framework freely. 

The following picture illustrates the OpenManage platform's architecture.

![](https://s3.amazonaws.com/cloudstax/docs/openmanage+architecture.png)

# Components
The OpenManage platform has 5 major components.

## A Key-Value Database
The database keeps the service's attributes, including the service uuid, the number of members, every member's data volume and config files, etc. There are 2 requirements for the database: 1) conditional creation/update (create-if-not-exist and update-if-match). 2) strong consistency on get/list. The customer is free to use the databases they are familiar with, as long as the database supports these 2 requirements. The platform has built-in support for a simple controldb and AWS DynamoDB. More databases will be supported in the future.

## The DNS Service
Every service member will have a unique DNS name. No matter where the container runs at, the platform will keep the DNS server updated. So the members could always talk with each other.

## The Volume Driver
The platform assigns a uuid for every service. When creating the service in the underline container orchestration framework, the service uuid is passed to the volume driver. When a container starts, the volume driver will talk with the database to find out which member the container serves, updates the DNS record, and mounts the data volume. By this, the service will recognize the new container as the original member.

## The Catalog Service
The Catalog service deeply integrates with the stateful services for the deployment, upgrade, scale, and data management. Users can deploy a stateful service with one cli command. When users ask to upgrade the stateful service, the Catalog service will perform the service aware upgrade. For example, when upgrade a MongoDB ReplicaSet, the Catalog service will automatically detect who is the primary member, upgrade it first, and then upgrade other members one by one.

The platform provides a catalog of built-in services, that could be easily deployed by a single command. For example, the catalog service supports MongoDB ReplicaSet. The customer could click to deploy a 3 replicas MongoDB cluster on 3 availability zones of one AWS region.

## The Common Services

# Workflow

![](https://s3.amazonaws.com/cloudstax/docs/openmanage+work+flow.png)


