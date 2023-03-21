# Offline deployment

There are multiple use cases for deploying a server offline. The most likely use case is to deliver a task in-person rather than remotely online. Deploying the server offline only requires a set of simple steps. The three [prerequisites](prequisites) listed are not required for offline deployment or testing.

## Deployment

Simply run the `docker compose` command to start the containers:

```Bash
$ docker compose up
```

After a brief start-up period, a message similar to the following should be visible in the terminal:

```Text
container-backend-1  | -- running Rserve in this R session (pid=1), 2 server(s) --
container-backend-1  | (This session will block until Rserve is shut down)
```

The server endpoint will be accessible at `localhost:8080/<endpoint>`. Offline deployment is a viable way to test the functionality of the server without having to deploy the Docker resources online. Tools such as [Postman](https://www.postman.com) can be used to create requests to simulate the behavior of a task and test the responses from the server.
