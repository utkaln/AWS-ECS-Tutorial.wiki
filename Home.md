Welcome to the AWS-ECS-Tutorial wiki!

### ECS 
-- Learnt Creation of Task Definition - Contains docker containers
-- Creation of Cluster - logical grouping of EC2 instances on which tasks can be placed
-- Service - allows to run and maintain number of instances of a task definition simultaneously

**Components of ECS**

* Container Instance - EC2 instance running ECS agent and is part of a cluster
* Cluster - logical grouping of container EC2 instances
* Task Definition - Description of application [Link](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)
* Task - single instance of task definition
* Scheduler - Method used for placing tasks on container instances
* ECS Service - managed serviced allows to run and maintain number of instances of task definitions
* Additionally ECS can use ELB to manage traffic

**Lab Work**
* Task 1 - Register a Task Definition by configuring docker containers through JSON
* Task 2 - Created Service with EC2, Network Load Balancer, and selected target group, then accessed page on a browser from DNS name of the Load Balancer
* Task 3 - Deploy a new version of application to the service by updating Task Definition. This creates V2 of the application
* Task 4 - Updated Running service to update number of tasks to 3. The first app was running with 2 tasks, with the new version now updated to 3, we have total of 5. First 2 instances on V1 of the application and 3 instances on V2



