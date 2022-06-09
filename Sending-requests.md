# Usage - Sending requests

As discussed in [Client integration](client-integration), the `client` class provides a basic API for sending requests to the server. Additionally, the `Client.submit` function is introduced.

```JavaScript
const client = new Client("abc.wustl.edu/task");

// Setup parameters to be serialized into the request body
const params = {
  data: [1, 2, 3]
};

// Define the success callback
function successCallback(received) {
  console.log("Received:", received);
  // Continue...
}

// Define the error callback
function errorCallback(error) {
  console.error("Error:", error);
}

client.submit(params, successCallback, errorCallback);
```
