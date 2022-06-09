## Online resources

> Your institution may offer access to some of the particular resources below through their IT department. Alternatively, they may have their own partners or tools to assist you with setting up a server. Contact your IT department for further information.

### Virtual machine

Google Cloud Platform (GCP), Amazon Web Services (AWS), and Microsoft Azure are the three biggest cloud computing providers. Each provides services to deploy a 'virtual machine'. A virtual machine is a remote computing instance that is essentially a computer in the cloud. Virtual machines are typically accessed remotely via the terminal using the SSH protocol for secure access. You can read more about what a virtual machine is and how they work [here](https://azure.microsoft.com/en-us/overview/what-is-a-virtual-machine/).

The virtual machine will function to host (and run) the script that you want to execute. You will need to start a virtual machine on your platform of choice. If you are using one of the three services mentioned above, each service offers a 'Data Science'-oriented virtual machine that will include setup of R and Python. A few of these virtual machine templates are listed below:

- Amazon Web Services: [AWS Data Science Hub](https://aws.amazon.com/marketplace/pp/prodview-7b63hfgggngt4) (includes Python)
- Microsoft Azure: [Data Science Virtual Machines](https://azure.microsoft.com/en-us/services/virtual-machines/data-science-virtual-machines/#product-overview) (includes R and Python)
- Google Cloud Platform: [Deep Learning VM](https://cloud.google.com/deep-learning-vm) (includes Python)

It is definitely not essential to create a virtual machine from a template, but it will mean you will need to install the required tools (such as R or Python) manually.

### Domain name

In order to enable secure communication features between the participant's browser and the virtual machine, a domain name is required. A  domain name is the address through which the browser can locate a particular resource. When you create a virtual machine, typically the computing platform will give you a public IP address (address in the format of _123.456.78.90_ or similar) where the virtual machine can be accessed online. Directly accessing a resource via an IP address is not secure. A domain provides a layer of secure abstraction on top of the IP address, allowing the [HTTPS](https://en.wikipedia.org/wiki/HTTPS) protocol to be used when communicating.

Modern browsers restrict Cross-Origin Resource Sharing ([CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)), a form of inter-resource access control. In the situation of a participant's task communicating with a virtual machine, the participant's browser will expect the virtual machine to be accessed via the HTTPS protocol. If no domain name has been allocated to the virtual machine, the participant's browser will only be able to reach the virtual machine using its IP address and the HTTP protocol. The participant's browser will block the attempt to access the virtual machine under the CORS functionality. The solution to this dilemma is to assign a domain name to the virtual machine and to enable the HTTPS protocol, which will be discussed in this guide.

Domains can be obtained from multiple locations:

- Domain name registrar such as GoDaddy, Namecheap, or Google Domains; or
- Your institution may allow you to provision your own sub-domain on top of their _*.edu_ domain (e.g. _abcd.wustl.edu_).

Considerations when obtaining domains:

- Ensure you obtain a SSL certificate with your domain name. SSL certificates are required to enable the HTTPS protocol.

## Software tools

> There are no software tools that are required, however some are recommended as they make setup and configuration smoother.

### GitHub

_Online_

It is highly recommended that you use Git-based platform (such as [GitHub](https://github.com)) to manage your files and changes to the server source code. Additionally, usage of a platform such as GitHub will allow easier deployment of the source code to the virtual machine once the server is ready.

### Postman

_MacOS, Linux, Windows_

Once you have started the server on the virtual machine, [Postman](https://www.postman.com) is a tool that will facilitate testing the server functionality without interacting with the task. Postman allows you to construct requests to send to a remote resource, essentially allowing you to simulate a request to the server. This will allow you to confirm that the server is functioning correctly prior to interacting with the task.

### iTerm2

_MacOS_

The MacOS Terminal application is OK out of the box, however [iTerm2](https://iterm2.com) is a Terminal emulator for MacOS that improves the experience of using the commandline. It is extensible via plugins and theming, and provides a number of utilities such as a configurable status bar and saved sessions.