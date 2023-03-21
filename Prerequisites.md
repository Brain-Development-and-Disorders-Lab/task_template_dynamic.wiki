# Prerequisites

The following are prerequisites required for deployment the containerized server online. They are not required for offline deployment or for testing the server functionality.

> Your institution may offer access to some of the particular resources below through their IT department. Alternatively, they may have their own partners or tools to assist you with setting up a server. Contact your IT department for further information.

## 1. Docker-compatible computing resource

This server utilizes [Docker](https://www.docker.com) for containerization and will require a Docker-compatible host platform for deployment. Google Cloud Platform (GCP), Amazon Web Services (AWS), and Microsoft Azure are the three biggest cloud computing providers. Each provider has capability to deploy and manage Docker containers. There are two primary strategies that can be taken to deploy Docker containers using these providers:

1. Deployment via a Docker resource pre-configured by the cloud computing provider (simpler deployment, **recommended**).
2. Deployment via a customized virtual machine (greater potential for customization, effective if you know what you are doing).

Depending on the cloud computing provider selected, each provider has their own set of resources that could be used to deploy the containers. Under the hood, [Docker Compose](https://docs.docker.com/get-started/08_using_compose/) is used to manage multiple containers at once (one to run the R server, and another to run a proxy in front of the server).

- Azure: [Tutorial: Deploy a multi-container group using Docker Compose](https://learn.microsoft.com/en-us/azure/container-instances/tutorial-docker-compose)
- AWS: [Deploying Docker containers on ECS](https://docs.docker.com/cloud/ecs-integration/)
- GCP: [Running containers on instances](https://cloud.google.com/container-optimized-os/docs/how-to/run-container-instance) (_Limited ability to run multiple containers on one computing instance, not a recommended cloud provider._)

## 2. Static IP address

To enable consistent access to the Docker resource, a _static_ IP address should be assigned to the resource. Most cloud computing providers will automatically configure a static IP address, and others will make it available as another resource that can simply be assigned to the Docker resource.

## 3. Domain name and SSL certificate

In order to enable secure communication features between the participant's browser and the Docker resource, a domain name is required. A  domain name is the address through which the browser can locate a particular resource. Directly accessing a resource via a static IP address is not secure. A domain provides a layer of secure abstraction on top of the IP address, allowing the [HTTPS](https://en.wikipedia.org/wiki/HTTPS) protocol to be used when communicating.

Modern browsers restrict Cross-Origin Resource Sharing ([CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)), a form of inter-resource access control. In the situation of a participant's task communicating with the R server, the participant's browser will expect the Docker resource to be accessed via the HTTPS protocol. If no domain name has been allocated to the Docker resource, the participant's browser will only be able to reach the Docker resource using its IP address and the HTTP protocol. The participant's browser will block the attempt to access the Docker resource under the CORS functionality. The solution to this dilemma is to assign a domain name to the Docker resource and to enable the HTTPS protocol, which will be discussed in this guide.

Domains can be obtained from multiple locations:

- Domain name registrar such as GoDaddy, Namecheap, or Google Domains; or
- Your institution may allow you to provision your own sub-domain on top of their _*.edu_ domain (e.g. _*.wustl.edu_).

A SSL certificate is required to enable the HTTPS protocol. These can be included with a domain name and configured either automatically or manually within the Docker resource. The domain must be configured to point to the static IP address assigned to the Docker resource (see [prequisite #2](#2-static-ip-address)).

## Software recommendations

> There are no software tools that are required, however some are recommended as they make setup and configuration smoother.

### GitHub

_Online_

It is highly recommended that you continue to use an online version control system (such as [GitHub](https://github.com)) to manage your files and changes to the server source code. This template repository can be used to setup a repository for your own implementation. Additionally, usage of a platform such as GitHub will allow easier deployment of the source code to the virtual machine once the server has been configured.

### Postman

_macOS, Linux, Windows_

[Postman](https://www.postman.com) is a tool that allows HTTP requests to be constructed and sent to remote resources. This tool is useful for testing the server functionality to ensure it will respond to online cognitive task interactions after it has been deployed. Postman can be used to test the solution offline and online by simulating requests from the cognitive task to the server.
