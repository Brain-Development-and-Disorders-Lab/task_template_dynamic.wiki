# Prerequisites

> Your institution may offer access to some of the particular resources below through their IT department. Alternatively, they may have their own partners or tools to assist you with setting up a server. Contact your IT department for further information.

## Docker deployment

### Docker-capable computing resource

This solution utilizes the [Docker](https://www.docker.com) tool for containerization and will require a Docker-capable host for deployment. Google Cloud Platform (GCP), Amazon Web Services (AWS), and Microsoft Azure are the three biggest cloud computing providers. Each provider has some capability to deploy and manage Docker containers. There are two primary strategies that can be taken to deploy Docker containers using these providers:

1. Deployment via a custom Docker resource type pre-configured by the cloud computing provider (simpler deployment, recommended).
2. Deployment via a virtual machine (greater potential for customization, effective if you know what you are doing).

Depending on the cloud computing provider selected, each provider has their own set of resources that could be used to deploy the containers. Under the hood, this solution uses [Docker Compose](https://docs.docker.com/get-started/08_using_compose/) to manage multiple containers at once (one to run the R server, and another to run a proxy in front of the server).

- Azure: [Tutorial: Deploy a multi-container group using Docker Compose](https://learn.microsoft.com/en-us/azure/container-instances/tutorial-docker-compose)
- AWS: [Deploying Docker containers on ECS](https://docs.docker.com/cloud/ecs-integration/)
- GCP: [Running containers on instances](https://cloud.google.com/container-optimized-os/docs/how-to/run-container-instance) (_Limited ability to run multiple containers on one computing instance, not a recommended cloud provider._)

### Static IP address

To enable consistent access to the Docker resource, a static IP address should be assigned to the resource. Some cloud computing providers will automatically configure a static IP address, and others will make it available as another resource that can simply be assigned to the Docker resource.

### Domain name and SSL certificate

In order to enable secure communication features between the participant's browser and the Docker resource, a domain name is required. A  domain name is the address through which the browser can locate a particular resource. Directly accessing a resource via a static IP address is not secure. A domain provides a layer of secure abstraction on top of the IP address, allowing the [HTTPS](https://en.wikipedia.org/wiki/HTTPS) protocol to be used when communicating.

Modern browsers restrict Cross-Origin Resource Sharing ([CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)), a form of inter-resource access control. In the situation of a participant's task communicating with the R server, the participant's browser will expect the Docker resource to be accessed via the HTTPS protocol. If no domain name has been allocated to the Docker resource, the participant's browser will only be able to reach the Docker resource using its IP address and the HTTP protocol. The participant's browser will block the attempt to access the Docker resource under the CORS functionality. The solution to this dilemma is to assign a domain name to the Docker resource and to enable the HTTPS protocol, which will be discussed in this guide.

Domains can be obtained from multiple locations:

- Domain name registrar such as GoDaddy, Namecheap, or Google Domains; or
- Your institution may allow you to provision your own sub-domain on top of their _*.edu_ domain (e.g. _*.wustl.edu_).

A SSL certificate is required to enable the HTTPS protocol. These can be included with a domain name and configured either automatically or manually within the Docker resource. The domain must be configured to point to the static IP address assigned to the Docker resource.

## Software tools

> There are no software tools that are required, however some are recommended as they make setup and configuration smoother.

### GitHub

_Online_

It is highly recommended that you use Git-based platform (such as [GitHub](https://github.com)) to manage your files and changes to the server source code. Additionally, usage of a platform such as GitHub will allow easier deployment of the source code to the virtual machine once the server is ready.

### Postman

_MacOS, Linux, Windows_

Once you have started the server on the virtual machine, [Postman](https://www.postman.com) is a tool that will facilitate testing the server functionality without interacting with the task. Postman allows you to construct requests to send to a remote resource, essentially allowing you to simulate a request to the server. This will allow you to confirm that the server is functioning correctly prior to interacting with the task.

### Virtual machine

Google Cloud Platform (GCP), Amazon Web Services (AWS), and Microsoft Azure are the three biggest cloud computing providers. Each provides services to deploy a 'virtual machine'. A virtual machine is a remote computing instance that is essentially a computer in the cloud. Virtual machines are typically accessed remotely via the terminal using the SSH protocol for secure access. You can read more about what a virtual machine is and how they work [here](https://azure.microsoft.com/en-us/overview/what-is-a-virtual-machine/).

The virtual machine will function to host (and run) the script that you want to execute. You will need to start a virtual machine on your platform of choice. If you are using one of the three services mentioned above, each service offers a 'Data Science'-oriented virtual machine that will include setup of R and Python. A few of these virtual machine templates are listed below:

- Amazon Web Services: [AWS Data Science Hub](https://aws.amazon.com/marketplace/pp/prodview-7b63hfgggngt4) (includes Python)
- Microsoft Azure: [Data Science Virtual Machines](https://azure.microsoft.com/en-us/services/virtual-machines/data-science-virtual-machines/#product-overview) (includes R and Python)
- Google Cloud Platform: [Deep Learning VM](https://cloud.google.com/deep-learning-vm) (includes Python)

It is definitely not essential to create a virtual machine from a template, but it will mean you will need to install the required tools (such as R or Python) manually.
