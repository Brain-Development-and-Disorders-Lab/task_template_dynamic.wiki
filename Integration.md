# Task integration

To integrate the server functionality with a cognitive task, the task must implement functionality that allows it to exchange data with the server.

⚠️ Data exchange protocols must be established prior to implementing communications:

1. Standardizing the format and structure of data to be sent to the server from the task. This ensures that the R script can validate any received data.
2. Standardizing the format and structure of data to be received by the task from the server. This allows the task to utilize the data to construct dynamic behavior as defined by the server output and minimize the likelihood of issues arising during task delivery.

## Sending Requests

> ⚠️ Sending request and awaiting responses in JavaScript is an asynchronous operation and may require refactoring of source code to ensure the cognitive task is halted while awaiting a response from the server.

JavaScript itself provides functionality to send requests asynchronously without the need for additional libraries.

```JavaScript
const response = fetch("http://localhost:8080/task", {
    headers: {
      "Content-Type": "application/json",
    },
    // Pass data in the request body
    body: JSON.stringify(data),
  })
  .then((response) => {
    // Parse and return the response from the server
    return response.json();
  });
```

You can read more about the Fetch API [here](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).

The Axios library packages this functionality into a straighforward set of functions and parameters, and is a good alternative to the default JavaScript implementation.

```JavaScript
// Example using Axios
const response = axios.get("http://localhost:8080/task", {
    params: data,
  })
  .then((response) => {
    // Parse and return the response from the server
    return response.json();
  });
```

You can read more about the Axios library [here](https://axios-http.com/docs/intro).
