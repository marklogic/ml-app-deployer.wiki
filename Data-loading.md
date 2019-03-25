The 3.13.0 release provides a new command for loading data via [the support provided in ml-javaclient-util](https://github.com/marklogic-community/ml-javaclient-util/wiki/Loading-files). The intent of this is to provide a simple mechanism for loading data that should be part of any deployment. The support for loading files from disk is already used for loading modules and schemas, so this is just extending that support for loading arbitrary data.

This feature has the following default behavior:

1. src/main/ml-data is the default path for finding files to load. 
1. Any file in any data path will be loaded with a URI relative to the data path that it belongs to; e.g. the file src/main/ml-data/my/data/test.json will be loaded with a URI of "/my/data/test.json". 
1. Collections and permissions can be specified via [files in each directory](https://github.com/marklogic-community/ml-javaclient-util/wiki/Loading-files#specifying-collections-and-permissions). 
1. The files will be loaded via a DatabaseClient that uses the port defined by appConfig.getRestPort(). This can be overridden by specifying a database name to load files into, in which case appConfig.getAppServicesPort() will be used for making a connection.

The following properties are available for configuring this feature:


