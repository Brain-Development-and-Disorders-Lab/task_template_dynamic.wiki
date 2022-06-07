# Setup - Template implementation

The server templates each contain two files: a `run.*` file, and a `function.*` file.

## `run.*` file

The purpose of the `run.*` file is to configure and start the server process using the language-specific server library. It is responsible for starting up the endpoints and passing data to the functions assigned to the endpoint.

## `function.*` file

The `function.*` file is provided as a starting point to implement a function and assign it to an endpoint. The file is imported by the `run.*` file, and should be updated or replaced with your own code.