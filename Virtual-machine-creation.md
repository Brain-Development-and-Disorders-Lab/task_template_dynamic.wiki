# Setup - Virtual machine creation

> This page describes a general process of creating a virtual machine that is applicable to all computing resource platforms.

## Resource allocation

The resources allocated to a virtual machine should be suitable for the computations being performed. Typically, three categories of resources can be customized: vCPUs (virtual CPUs), memory (RAM) size, and storage size. When deciding on the resources to assign to your virtual machine, consider:

- Is it a "complicated" computational task? Is modeling or analysis being conducted on data? Consider increasing the number of vCPUs. The default number of vCPUs is typically 2, and is often incremented to 4 or 8.
- Will you be manipulating large datasets? Consider increasing the available memory from 4 GB to 8 GB or 16 GB as required.
- Storage is perhaps a less common consideration, but it is worth ensuring that there is sufficient storage available on the virtual machine, especially if it will be recording any participant data.

## Setting a username

As part of the creation process, the cloud platform will require you to specify a username. This is the username that you will use to log into the virtual machine once it has been created, so ensure that you record this username.

## SSH certificates

An SSH certificate is different to an SSL certificate mentioned when discussing the HTTPS protocol. SSH is another secure protocol that allows you to remotely access your virtual machine from your terminal. You will then be able to interact with your virtual machine through the virtual machine's commandline. 

The SSH certificate allows you to log into the virtual machine remotely without a username / password login every time. The virtual machine creation page on the cloud computing platform will typically provide instructions on how to generate a SSH certificate. 

You will upload the _public_ key to the virtual machine creation page, and keep the _private_ key in a secure location on your computer. On Linux and MacOS, this location is typically in the `~/.ssh/` directory. On Linux and MacOS, you can use the following command to move your certificate into the `~/.ssh/` directory:

```Shell
$ mv <certificate> ~/.ssh/
```

## Public IP address

After the virtual machine has been instantiated, the cloud platform will allocate an IP address to the virtual machine. This is the address that you will use to access the virtual machine from your computer. Store this IP address, as it will be required to connect to the virtual machine and for future configuration.
