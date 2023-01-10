# Server customization

> The R server passes any received data to a custom function. This custom function, alongside some server parameters should be customized prior to deployment.

## Configuration

### `config.yml`

The `config.yml` file is used to configure important server parameters. It contains the following parameters:

- `endpoint`: This is the path by which the R server endpoint will be accessible in addition to the domain name. For example, if the value is `/task` and the domain name is `test.wustl.edu`, then the R server endpoint will be accessible at `test.wustl.edu/task`. An endpoint name should be one word and descriptive.
- `custom_function`: The name of the file containing the `custom_function`.
- `port`: Specify the port number for the R server to listen and communicate on locally. This must be specified so that the proxy server can route all requests and communication between the outside world and the R server.
- `output`: The default folder to store any generated data files.

The changes to `config.yml` are propogated into the R server source code (`start.R`). The default values are shown below:

```yaml
default:
  endpoint: "/task"
  custom_function: "custom_function.R"
  port: 8000
  output: "data"
```

### `nginx.conf`

The `nginx.conf` file must be modified in conjunction with `config.yml`. Lines 21 - 27 define parameters for the proxy enabling the endpoint, and the default values are shown below:

```nginx
server {
    server_name proxy;
    listen 80;
    location /task {
        proxy_pass "http://backend:8000/task";
    }
}
```

If the value of `endpoint` has been updated in `config.yml`, `<endpoint>` should be replaced with the path (including the `/`). If the value of `port` has been updated in `config.yml`, `<port>` should be replaced with the port value.

```nginx
server {
    server_name proxy;
    listen 80;
    location <endpoint> {
        proxy_pass "http://backend:<port><endpoint>";
    }
}
```

## Custom function

The `custom_function.R` file contains a skeleton R function that expects a collection of parameters and simply returns these parameters (shown below).

```R
custom_function <- function(parameters) {
  # The content of this function should parse the received parameters
  # and execute whatever computations are required

  # Implement functionality here...

  # Return a list() or single value
  parameters
}
```

When a request is sent to and received by the R server, the server library processes the request and feeds the parameters specified in the request body to `custom_function`. You can expect `parameters` to be a `list()` of key-value pairs matching the parameters specified in the request body.

Any code can be written inside this function to manipulate these parameters. Ensure that another set of values (or just a single value) is returned at the end of the function. The return value will be automatically packaged and returned by the server to the task.

## Example

Let's configure the server in a situation where we simply want to add two numbers together. The request to the server will contain two parameters, `a` and `b`, two integers to be added together. We also want the endpoint to be more descriptive than the default '`/task`'. After making changes to the three files described below, the Docker service can be started!

### Example: `config.yml`

To use the endpoint `/add` instead, we need to change the value of `endpoint` to `/add`. The remaining parameters can be left unchanged. The resulting file will contain:

```yaml
default:
  endpoint: "/add"
  custom_function: "custom_function.R"
  port: 8000
  output: "data"
```

### Example: `nginx.conf`

Since we have changed the endpoint, we must also change the proxy configuration. Update the endpoint specified in the configuration so the resulting file looks like this:

```nginx
server {
    server_name proxy;
    listen 80;
    location /add {
        proxy_pass "http://backend:8000/add";
    }
}
```

### Example: `custom_function.R`

Some assumptions need to be made about the parameters passed in the body of the request to the custom function. In this case, let's assume that two parameters are specified, `a` and `b`. These will be passed inside the `parameters` object to `custom_function`, and the result of adding `a` and `b` can be returned:

```R
custom_function <- function(parameters) {
  as.numeric(parameters$a) + as.numeric(parameters$b)
}
```
