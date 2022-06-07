# Deployment - Starting the server

## Prerequisites

Before starting the server, check that you have:

1. Cloned all the files from your GitHub repository on the virtual machine and have included all required files:

    a. If using the R server, [`run.R`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/R_server/R/run.R) should be present, and [`function.R`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/R_server/R/function.R) either contains your code or has been replaced by your own file.

    b. If using the Python server, [`run.py`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/Python_server/run.py) should be present, and [`function.R`](https://github.com/Brain-Development-and-Disorders-Lab/template_task_dynamic/blob/main/servers/Python_server/function.py) either contains your code or has been replaced by your own file.

2. Installed all dependencies for the specific language or setup of choice.

## Starting the server

To start the server, log onto the virtual machine via SSH and navigate to the directory containing the `run.*` file from the template repository.

### R

To start the R server, run the following command in the directory where `run.R` is stored:

```Shell
$ Rscript -e run.R
```

The server will attempt to start on port `8000`. If another process is using this port, the server will not start and yield an error.

### Python

To start the Python server, run the following command in the directory where `run.py` is stored:

```Shell
$ python3 run.py
```

The server will attempt to start on port `8000`. If another process is using this port, the server will not start and yield an error.
