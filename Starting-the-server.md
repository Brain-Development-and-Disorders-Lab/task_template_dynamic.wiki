# Deployment - Starting the server

## Starting the server - R

To start the R server, run the following command in the directory where `run.R` is stored:

```bash
$ Rscript -e run.R
```

The server will attempt to start on port `8000`. If another process is using this port, the server will not start and yield an error.

## Starting the server - Python

To start the Python server, run the following command in the directory where `run.py` is stored:

```bash
$ python3 run.py
```

The server will attempt to start on port `8000`. If another process is using this port, the server will not start and yield an error.
