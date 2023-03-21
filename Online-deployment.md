# Online deployment

## Deployment

It is encouraged to test the server functionality [offline](offline-deployment) prior to deploying the server online.

- Check that Docker containers start with no issues. Deploy locally (if Docker is installed) by running `docker compose up` for functionality testing.
- (Optional) Once Docker containers have been deployed, check that static IP works for accessing R server using Postman.
- Configure domain name to point to static IP address.
- Test access to R server via domain name either with Postman or the task itself.
