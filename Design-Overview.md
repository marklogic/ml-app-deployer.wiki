ml-app-deployer contains the following high-level components:

* ManageClient is a wrapper around a Spring RestTemplate instance that provides some convenience methods for invoking ML Management API endpoints. ManageClient depends on an instance of ManageConfig for configuration - i.e. host/port/username/password.
* 