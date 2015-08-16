The [DeployDatabaseCommand class](https://github.com/rjrudin/ml-app-deployer/blob/master/src/main/java/com/rjrudin/marklogic/appdeployer/command/databases/DeployDatabaseCommand.java) can be used to create any sort of databases with any number of custom forests. Notes on this class:

- By setting createDatabaseWithoutFile to true, you can create a "plain vanilla" database without any configuration file. This is useful for something like a triggers or schemas database.
