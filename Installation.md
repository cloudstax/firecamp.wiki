* [Installation on AWS](https://github.com/cloudstax/openmanage/wiki/Installation#installation-on-aws)
  * [Install the OpenManage Cluster](https://github.com/cloudstax/openmanage/wiki/Installation#install-the-openmanage-cluster)
  * [Install the Application Cluster](https://github.com/cloudstax/openmanage/wiki/Installation#install-the-application-cluster)
  * [Delete the OpenManage Cluster](https://github.com/cloudstax/openmanage/wiki/Installation#delete-the-openmanage-cluster)
* [The OpenManage Service CLI](https://github.com/cloudstax/openmanage/wiki/Installation#the-openmanage-service-cli)
  * [Create the Stateful Service](https://github.com/cloudstax/openmanage/wiki/Installation#create-the-stateful-service)
  * [Delete the Stateful Service](https://github.com/cloudstax/openmanage/wiki/Installation#delete-the-stateful-service)

# Installation on AWS
## Install the OpenManage Cluster
The OpenManage cluster could be easily installed using AWS CloudFormation. The CloudFormation template will create an ECS cluster with 3 AutoScaleGroups on 3 AvailabilityZones. So the stateful services such as MongoDB could have 3 replicas on 3 AvailabilityZones, to tolerate the single availability zone failure.

AWS AutoScaleGroup supports multiple availability zone in a single group. Auto Scaling attempts to distribute instances evenly between the Availability Zones by attempting to launch new instances in the Availability Zone with the fewest instances. If the attempt fails, however, Auto Scaling attempts to launch the instances in another Availability Zone until it succeeds. The template creates 3 AutoScaleGroups to ensure the instance only runs on the target zone, and avoid the unnecessary instance when one zone fails. 

Follow the steps to create a cluster:
1. Go to [AWS CloudFormation](https://console.aws.amazon.com/cloudformation/), click "Create New Stack".
2. "Select Template": specify the Amazon S3 template URL with "https://s3.amazonaws.com/cloudstax/openmanage/releases/alpha/cf-templates/openmanage-master.template", click "Next".

![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+SelectTemplate.png)

3. "Specify Details": specify below fields, then click "Next".
* Specify the "Stack name", such as "t1".

  ![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+StackName.png)

* Select 3 "AvailabilityZones". The template only supports 3 availability zones. Please make sure you select 3 availability zones.

![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+AvailabilityZones.png)

* Specify the "ECSClusterName", such as "t1".

![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cf+stack+ECSClusterName.png)

* Select the "KeyPairName" for SSH to the Bastion and ECS cluster nodes.

  ![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cf+stack+KeyPairName.png)

* Select the ECS cluster node Instance Type. For the simple function tests, you may select t2.micro type.

  ![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+NodeInstanceType.png)

* Modify the "RemoteAccessCIDR" that could SSH to the Bastion nodes.

  ![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+RemoteAccessCIDR.png)

4. "Options": click "Next".
5. "Review": check the acknowledge for IAM, and click "Create".

![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+AckIAM.png)

## Install the Application Cluster
The application could be run on a separate cluster or the OpenManage cluster. The nodes in the OpenManage Cluster could access the stateful services. The CloudFormation template also creates the AppAccessSecurityGroup to protect the outside access to the stateful services running on the OpenManage cluster. You could create the application nodes on the AppAccessSecurityGroup and the same VPC with the OpenManage cluster.

The AppAccessSecurityGroup and VPCID could be found in the CloudFormation Stack output. 

![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+output.png)

## Delete the OpenManage Cluster
1. Use openmanage-service-cli to delete all stateful services created on the cluster. **If any stateful service is not deleted, the cloudformation stack deletion will fail.**

2. Use openmanage-service-cli to delete the openmanage manage server dns record and the HostedZone in AWS Route53. `openmanage-service-cli -op=clean-dns -region=us-east-1 -cluster=t1 -vpcid=vpcid`

If the HostedZone is not deleted, the HostedZone will be left as garbage in AWS. The cloudformation stack deletion will still succeed.

The OpenManage cluster creates the HostedZone in AWS Route53. When the created stack is deleted, all related resources, except the Route53 HostedZone, will be deleted. All DNS records need to be deleted before deleting the HostedZone. Deleting a DNS record requires to specify the current mapping from the DNS record name to the node's IP address. Unfortunately the CloudFormation stack is not able to know this mapping. So it could not delete the DNS record.

3. Delete the CloudFormation stack, which will delete all resources created by the stack. 

# The OpenManage Service CLI
A Bastion AutoScaleGroup is created and is the only one that could SSH to the ECS cluster nodes, and access the OpenManage manage server. The nodes in the OpenManage Cluster could also access the manage server.

After the stack is created, could ssh to the Bastion node, get the OpenManage service cli.

  `wget https://s3.amazonaws.com/cloudstax/openmanage/releases/alpha/packages/openmanage-service-cli` 

## Create the Stateful Service
The MongoDB or PostgreSQL cluster could be simply created using the openmanage-service-cli. In case the service creation command fails, could simply retry it. **It is recommended that you should change the root user's password after the service is created.**

For example, the ECS cluster "t1" is created at region us-east-1. To create a 3 replias MongoDB cluster on 3 availability zones, with 100GB volume for every replica. The default DB user/password is dbadmin/changeme. Run:
```
openmanage-service-cli -op=create-service -service-type=mongodb -region=us-east-1 -cluster=t1 -service-name=mymongo -replicas=3 -volume-size=100 -admin=dbadmin -passwd=changeme
```

To create a 3 nodes PostgreSQL cluster on 3 availability zones, with 100GB volume for every replica. The default DB user/password is postgres/changeme, and the PostgreSQL replication user/password is repluser/replpassword. Run:
```
openmanage-service-cli -op=create-service -service-type=postgresql -region=us-east-1 -cluster=t1 -service-name=mypg -replicas=3 -volume-size=100 -passwd=changeme -replication-user=repluser -replication-passwd=replpassword
```

For more details, please refer to [Tutorials](https://github.com/cloudstax/openmanage/wiki/Tutorials)

## Delete the Stateful Service
The service could be deleted by one command. For example, to delete the MongoDB or PostgreSQL cluster, run:
```
openmanage-service-cli -op=create-service -service-type=mongodb -region=us-east-1 -cluster=t1 -service-name=mymongo
```
```
openmanage-service-cli -op=create-service -service-type=postgresql -region=us-east-1 -cluster=t1 -service-name=mypg
```

**The service deletion will NOT delete the service volumes. Instead, it returns the volumes. You would need to delete the volumes by yourself.** This is to avoid the potential service deletion by mistake.