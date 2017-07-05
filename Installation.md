# Installation in AWS
## Install the OpenManage Cluster
The OpenManage cluster could be easily installed using AWS CloudFormation. The CloudFormation template will create an ECS cluster with 3 AutoScaleGroups on 3 AvailabilityZones. So the stateful services such as MongoDB could have 3 replicas on 3 AvailabilityZones, to tolerate the single availability zone failure.


Follow the steps to create a cluster:
1. Go to [AWS CloudFormation](https://console.aws.amazon.com/cloudformation/), click "Create New Stack".
2. "Select Template": specify the Amazon S3 template URL with "https://s3.amazonaws.com/cloudstax/openmanage/releases/alpha/cf-templates/openmanage-master.template", click "Next".

![](https://s3.amazonaws.com/cloudstax/openmanage/docs/install/cfstack+SelectTemplate.png)

3. "Specify Details"

Click "Next" after specifying the details.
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
The template will create the EcsAccessSecurityGroup to protect the access the stateful services running on the ECS cluster. You could get the EcsAccessSecurityGroup from the CloudFormation Stack output. You could run the application node on the EcsAccessSecurityGroup. Also a Bastion AutoScaleGroup is created and is the only one that could ssh to the ECS cluster nodes. The Bastion AutoScaleGroup could access the OpenManage manage http server as well.


## Delete the OpenManage Cluster
The OpenManage manage server will create the HostedZone in AWS Route53. When the created stack is deleted, all related resources, except the Route53 HostedZone, will be deleted. All DNS records need to be deleted before deleting the HostedZone. Deleting a DNS record requires to specify the current mapping from the DNS record name to the node's IP address. Unfortunately the CloudFormation stack is not able to know this mapping. So it could not delete the DNS record. Please manually delete the DNS records and the HostedZone after deleting the stack.


After the stack is created, could ssh to the Bastion node or one ECS cluster node, get the [OpenManage service cli](https://s3.amazonaws.com/cloudstax/openmanage/releases/alpha/packages/openmanage-service-cli). Then you could create the MongoDB ReplicaSet or PostgreSQL cluster.

For example, the ECS cluster "test" is created at region us-east-1. To create a 3 replias MongoDB ReplicaSet with 100GB volume for every replica, run:

  `openmanage-service-cli -op=create-service -service-type=mongodb -region=us-east-1 -cluster=test -service-name=mymongo -replicas=3 -volume-size=100`

To create a 3 nodes PostgreSQL cluster, with 100GB volume for every replica, run:

  `openmanage-service-cli -op=create-service -service-type=postgresql -region=us-east-1 -cluster=test -service-name=mypg -replicas=3 -volume-size=100`

In case the service creation command fails, could simply retry it.