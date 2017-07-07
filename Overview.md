*OpenManage* is an open-source platform to easily setup, manage and scale the Dockerized stateful services. The platform deeply integrates with the popular open source stateful services, such as MongoDB, PostgreSQL, MySQL, Cassandra, Kafka, ElasticSearch, etc. The platform manages the service members, such as MongoDB replicas, and their data volumes together. When the container of a service member moves to a different node, the platform will maintain the membership and move the data volume as well.

The platform is built on top of all popular container orchestration frameworks, including
[Amazon EC2 Container Service](https://aws.amazon.com/ecs/), [Docker Swarm](https://docs.docker.com/engine/swarm/), [Mesos](http://mesos.apache.org/) and [Kubernetes](https://kubernetes.io). You could use any container orchestration framework you want.

With OpenManage, you are able to quickly and efficiently respond to the stateful service demands:
* **Deploy a stateful service quickly.**
* **Handle the failure automatically.**
* **Scale the stateful service on the fly.**
* **Upgrade the stateful service smoothly.**
* **Manage the stateful service data easily.**
* **Move from one cloud to another freely.**

The OpenManage platform is one step towards the free Serverless Cloud. The customer could easily run any service with no management overhead on any Cloud. Currently the platform has built-in integrations for MongoDB and PostgreSQL. MySQL and Cassandra are coming soon. More services will be integrated in the future.
