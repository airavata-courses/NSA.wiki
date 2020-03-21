## Checklist of Assignment 2

1. All our applications have been containerized using docker.
2. The applications have been clusterized using Kubernetes for automatic deployment, scaling and management of containers.
3. Deployment of system on JetStream using OpenStack.
4. We have enabled CI/ CD pipeline using TravisCI for integration and deployment.
5. Used JMeter and plotted graphs to evaluate scaling of our system.
6. Addressed issues faced during Assignment 1.

## Access details

1. IP details of our cluster:

     `nsa-kubs-master - 149.165.170.202`

     `nsa-kubs-slave1 - 149.165.170.186`

     `nsa-kubs-slave2 - 149.165.170.179`

   To login into master system use: (Public cloud-key is in our git branch assignment 2 if needed)

     `ssh -i cloud-key.pub ubuntu@149.165.170.202`


2. Travis CI:

   Can be accessed using your Git credentials using link below:

      `https://www.travis-ci.org/`

## Flow

1. Git clone our repository

   `git clone -b assignment2 https://github.com/airavata-courses/NSA.git`

2. Do a test commit on this folder
3. Triggers Travis CI and runs the test cases for the services
4. If the test cases are passed, build the docker images and push to docker hub.
5. Deployment of Kubernetes pods from docker hub

**Our Website is Deployed at : http://149.165.170.202:31001/**

## Getting Started

Link to install and setup VM on Openstack from scratch: [Openstack](https://github.com/airavata-courses/NSA/wiki/Assignment-2---Getting-started)

## Screenshots

We have captured the screenshots of Pods, services and deployments and how they look [here](https://github.com/airavata-courses/NSA/wiki/Kubernetes-Clusters-:-Runtime)

## Scaling using Jmeter

Jmeter results were run on 3 replicas: 1 3 and 5
The results were captured [here](https://github.com/airavata-courses/NSA/wiki/JMeter-Tests)




