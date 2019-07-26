For more information on how forests are created, please see the [[ml-gradle documentation on creating forests]](https://github.com/marklogic-community/ml-gradle/wiki/Creating-forests). That content will gradually be moved to this Wiki. 

## Creating forests when adding new hosts 

As of 3.16.0, ml-app-deployer will now properly create new forests and replicas when a new host has been added to a cluster. Generally, ml-app-deployer now supports creating forests and replicas whenever there's an uneven distribution of forests across hosts. Prior to 3.16.0, ml-app-deployer only supported creating new forests when they were already evenly distributed. 