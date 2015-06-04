ml-app-deployer contains the following high-level components:

* ManageClient is a wrapper around a Spring RestTemplate instance that provides some convenience methods for invoking ML Management API endpoints. ManageClient depends on an instance of ManageConfig for configuration - i.e. host/port/username/password.
* A set of "NounManager" objects, each of which maps to a specific noun in the Management API and depends on a ManageClient for talking to the Management API. These provide a simple abstraction over the Management API.
* A set of objects that implement a Command interface.
* An AppDeployer that stitches everything together. 