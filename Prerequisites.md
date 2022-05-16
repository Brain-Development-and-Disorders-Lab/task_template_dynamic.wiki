## Online resources

> Your institution may offer access to some of the particular resources below through their IT department. Alternatively, they may have their own partners or tools to assist you with setting up a server. Contact your IT department for further information.

### Virtual machine

Google Cloud Platform (GCP), Amazon Web Services (AWS), and Microsoft Azure are the three biggest cloud providers. Each provides services to deploy a 'virtual machine'. A virtual machine is a remote computing instance that is essentially a computer in the cloud. Virtual machines are typically accessed remotely via the command line. You can read more about what a virtual machine is [here](https://azure.microsoft.com/en-us/overview/what-is-a-virtual-machine/).

You will need to start a virtual machine on your platform of choice. If you are using one of the three services mentioned above, each service offers a 'Data Science'-oriented virtual machine that will include setup of R and Python. A few of these virtual machine templates are listed below:

- Amazon Web Services: [AWS Data Science Hub](https://aws.amazon.com/marketplace/pp/prodview-7b63hfgggngt4) (includes Python)
- Microsoft Azure: [Data Science Virtual Machines](https://azure.microsoft.com/en-us/services/virtual-machines/data-science-virtual-machines/#product-overview) (includes R and Python)
- Google Cloud Platform: [Deep Learning VM](https://cloud.google.com/deep-learning-vm) (includes Python)

### Domain name

A domain name is the address through which the browser can locate a particular resource. A domain is required for two reasons:

1. Allow the virtual machine to become publicly accessible via the Internet; and
2. Allow the JavaScript task to locate the virtual machine across the Internet.

## Software tools

> There are no software tools that are required, however some are recommended as they make setup and configuration smoother.

### Git or another Version Control System (VCS)

It is highly recommended that you use Git-based platform (such as [GitHub](https://github.com)) to manage your files and changes to the server source code. Additionally, usage of a platform such as GitHub will allow easier deployment of the source code to the virtual machine once the server is ready.

### Postman

Once you have started the server on the virtual machine, [Postman](https://www.postman.com) is a tool that will facilitate testing the server functionality without interacting with the task. Postman allows you to construct requests to send to a remote resource, essentially allowing you to simulate a request to the server. This will allow you to confirm that the server is functioning correctly prior to interacting with the task.

### iTerm2 (MacOS only)

The MacOS Terminal application is OK out of the box, however [iTerm2](https://iterm2.com) is a Terminal emulator for MacOS that improves the experience of using the commandline. It is extensible via plugins and theming, and provides a number of utilities such as a configurable status bar and saved sessions.