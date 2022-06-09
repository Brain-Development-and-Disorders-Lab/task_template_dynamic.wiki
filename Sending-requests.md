# Usage - Sending requests

As discussed in [Client integration](client-integration), the `client` class provides a basic API for sending requests to the server. Additionally, the `Client.submit` function is introduced.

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

## Define callbacks

Both a success and error callback should be implemented. The success callback, called once a response from the server has been received, should invoke or resume the execution of the game. The error callback, called when any issues with the communication occur, could terminate the game or redirect the participant.

```JavaScript
// Define the success callback
function successCallback(received) {
  console.log("Received:", received);
  // Continue...
}

// Define the error callback
function errorCallback(error) {
  console.error("Error:", error);
}
```

## Establishing communication

To initialize communication with the server, call the `Client.submit` function using the three parameters defined above. Use an existing instance of the `Client` class configured to communicate with your endpoint.

```JavaScript
client.submit(params, successCallback, errorCallback);
```