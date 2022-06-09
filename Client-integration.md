# Usage - Client integration

An example JavaScript client is provided as part of this template repository. The implementation exports a `Client` class, that contains functionality to create, send, and receive a requests with a remote server.

## `Client` class

The `Client` class has a simple signature, taking one parameter, a URL. This URL is the single endpoint that the server has been configured to listen on. For example, if I configured my server to be hosted at `abc.wustl.edu`, and I set the server to listen to the `/task` endpoint, the overall URL to initialize the `Client` class would be `abc.wustl.edu/task`.

### Instantiation and basic functions

```JavaScript
const client = new Client("abc.wustl.edu/task");

client.getResourceURL();
// "abc.wustl.edu/task"

client.setResourceURL("abc.wustl.edu/actualtask");
client.getResourceURL();
// "abc.wustl.edu/actualtask"
```

### `Client.submit`

The `submit` function sends and receives requests using the [Axios](https://axios-http.com) library. It takes three arguments:

- `params`: An object that will be serialized into the request body. This should contain the content that the server is configured to interpret and process.
- `onSuccess`: A callback function that is executed when a response is successfully received from the server. It takes one argument, the returned data from the server.
- `onError`: A callback function that is executed if an error occurs. It takes one argument, the error object.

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