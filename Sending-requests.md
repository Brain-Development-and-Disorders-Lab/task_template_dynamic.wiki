# Sending requests

In an online task implemented using JavaScript, there are multiple approaches to sending requests to remote servers from the browser. In order to communicate with the R server, data must be packaged into the request body.

## Setup parameters

Firstly, determine what data needs to be sent to the server. This data will need to be packaged into the `params` parameter and serialized before it is sent in the request body to the server. A secondary consideration is to ensure that the server is prepared to receive the format of the parameters that are specified. The server implementation in the `run.*` files extract the body of the received request, serialize the contents into JSON, then pass the JSON to the handler function defined by `function.*` or similar.

```JavaScript
// Setup parameters to be serialized into the request body
const params = {
  id: 1234,
  data: [
    {1: "a"},
    {2: "b"},
    {3: "a"},
  ]
};
```
