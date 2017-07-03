# The Stateful Service Requirements
The stateful services have 2 basic requirements: membership and data. 

When one member moves from one node to another, the member should be able to join back the cluster as the original member. There are different ways to maintain the membership. One common option is DNS that every member keeps a well-known DNS name. When the member moves, the DNS record is updated to the new IP address. The OpenManage platform follows the DNS way. Every member has a DNS name and a data volume. The OpenManage platform binds the DNS name and data volume with the service member.

The member also needs to keep the original data by accessing the previous data volume or recovering data from other members. Recovering data from other member could take long time when data is large, and also impact other member's performance. The OpenManage platform binds the data volume with the member. When the member moves to another node, the OpenManage platform will automatically move the data volume. There is no data copy involved during the member failover.

# Architecture
The OpenManage platform is built on top of Clouds and Container Orchestration frameworks. This enables the customers to select Cloud and Container Orchestration framework freely.

The following picture illustrates the OpenManage platform's architecture.
![](https://s3.amazonaws.com/cloudstax/docs/openmanage+architecture.png)
