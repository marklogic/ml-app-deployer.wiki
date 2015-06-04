## Overview

The AppDeployer interface is responsible for deploying and undeploying an application. As any given application may have many custom requirements for how it is configured - some may require CPF, some may have scheduled tasks, etc - the AppDeployer implementations based on AbstractAppDeployer are designed to be very loosely-coupled to each of the steps involved in creating/deleting an application.

## Commands

To achieve this, all the actual configuration steps are implemented via one or more implementations of the Command interface. During the deploy/undeploy methods in AppDeployer, each command is given a chance to perform any processing it wishes - e.g. creating a REST API instance, configuring a database, configuring CPF, anything. 

AbstractAppDeployer subclasses must then define a list of commands to invoke. SimpleAppDeployer just relies on a List<Command> being set. SpringAppDeployer offers a bit more power - it depends on a Spring ApplicationContext for finding commands. This opens the door to using reusable Spring XML files and Java configuration classes to define recipes for deploying applications that are still configurable via an AppConfig instance.

While AbstractAppDeployer is unaware of what the commands actually do, it needs to know what order in which to invoke commands. For example, a command for setting up CPF needs to run after a triggers database has been created. And during the undeploy process, a database cannot be deleted before all the appservers that depend on it have either been deleted or modified to depend on other databases. To support ordering on both deploy and undeploy, each Command defines a "sort order" for execute/undo - a number that is used to determine when it is invoked, with lower numbers being invoked before higher numbers. 

## Example

TODO Provide an example of creating a new command and how to integrate it into SpringAppDeployer and SimpleAppDeployer. 
