# Online deployment

## Deployment

It is encouraged to test the server behavior [offline](Offline-deployment) prior to online deployment.

The specific details of the steps to deploy the server online vary depending on the target cloud computing platform, however the general process is identical.

### 1. Offline testing

While not an extensive list of functionality to test, test cases should examine:

- Server response to invalid input (empty requests, invalid requests)
- Server response to basic valid input
- Server response to complex valid input

Aside from the server functionality, check that server starts with no issues. See the [offline deployment](Offline-deployment) guide for steps to starting and running the server offline.

⚠️ Before you continue, ensure there are no issues operating the server offline.

### 2. Docker deployment

> ℹ️ This step varies depending on the selected cloud computing platform. Refer to resources provided by the platform for specific guidance to deploying and managing the Docker containers.

Deploy the Docker containers using the cloud computing platform resources. This may require linking a GitHub repository containing the server implementation to the platform or cloning the implementation directly onto the platform.

Some cloud computing platforms may support [GitHub Actions](https://docs.github.com/en/actions) to automatically deploy changes automatically.

⚠️ Before you continue, ensure the Docker containers are operating on the cloud computing platform.

### 3. Domain name and static IP address configuration

> ℹ️ This step varies depending on the selected cloud computing platform. Refer to resources provided by the platform for specific guidance to configuring static IP addresses and linking domain names.

After setting up the containers on the cloud computing platform, the static IP address should be configured to point to the container resources. Optionally, this can be tested by using Postman to send requests to the static IP address and verifying the response from the server.

The domain name should be configured to point to the static IP address. This can also be tested and verified using Postman.

⚠️ Before you continue, ensure the domain and endpoint successfully reach the server.

### 4. Online testing

Postman can be used to test the server once steps 1-3 have been completed. Using Postman allows the test cases listed in step 1 to be run on the server once it has been deployed.

In addition to this testing, the server should be tested using the online cognitive task itself. The task should be able to communicate with the server and have no issues with CORS. See [Task communication](Task-communication) for guidance on implementing communication between the task and the server.

⚠️ Before you continue, ensure the server and the online cognitive task can communicate.
