# Deployment - Starting the server

## Prerequisites

Before starting the server, check that you have:

1. Cloned all the files from your GitHub repository on the virtual machine and have included all required files:

    a. If using the R server, [`run.R`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/R_server/R/run.R) should be present, and [`function.R`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/R_server/R/function.R) either contains your code or has been replaced by your own file.

    b. If using the Python server, [`run.py`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/Python_server/run.py) should be present, and [`function.R`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/Python_server/function.py) either contains your code or has been replaced by your own file.

2. Installed all dependencies for the specific language or setup of choice.

## Starting the server

To start the server, log onto the virtual machine via SSH and navigate to the directory containing the `run.*` file from the template repository.

Simply running the file does not ensure that the server will stay running after you disconnect from the virtual machine. Additionally, the server should be started in a way that ensures that you can continue to interact with the virtual machine after the server is started.

Two additional commands will be included when starting the server:

1. `nohup`: an abbreviation of "no hang-up", this command ensures that the process remains active and running even after you disconnect from the virtual machine. Instead of seeing commandline output directly, `nohup` will create a `nohup.out` file and append all output into that file.
2. `&`: added to the end of the command, this token places the process into the background to allow interaction with the virtual machine after the server has been started.

### R

To start the R server, run the following command in the directory where `run.R` is stored:

```Shell
$ nohup Rscript -e run.R &
```

The server will attempt to start on port `8000`. If another process is using this port, the server will not start and yield an error.

### Python

To start the Python server, run the following command in the directory where `run.py` is stored:

```Shell
$ nohup python3 run.py &
```

The server will attempt to start on port `8000`. If another process is using this port, the server will not start and yield an error.
