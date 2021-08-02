Roles are a more complex resource to deploy via the Manage API. That roles can depend on each other and also on themselves (via default permissions) means that care must be taken to deploy them in the correct order.

This page will eventually document all the concerns for deploying roles, but in the meantime, please see the [source code for DeployRolesCommand](https://github.com/marklogic-community/ml-app-deployer/blob/master/src/main/java/com/marklogic/appdeployer/command/security/DeployRolesCommand.java) to understand the various issues that must be handled. 

## Roles with capability queries

MarkLogic 10.0-7 supports defining capability queries as part of a role. However, a MarkLogic bug identified in #441 prevents a JSON payload from containing capability queries. So for the time being, you must use an XML payload. But an XML payload runs into a separate issue with capability queries when the role is deployed via CMA (the Configuration Management API). 

Thus, in order for an XML payload to be deployed, you must disable CMA usage for roles. In ml-gradle, that is done via the following property:

    mlDeployRolesWithCma=false

Or just turn off all CMA usage:

    mlDeployWithCma=false

If you're using ml-app-deployer libraries directly, you can do the following your with AppConfig instance:

    appConfig.getCmaConfig().setDeployRoles(false);

For reference, here's an example of an XML payload with a capability query:

```
<role-properties xmlns="http://marklogic.com/manage">
	<role-name>a-qbac-xml-role</role-name>
	<queries>
		<capability-query>
			<capability>read</capability>
			<query>
				<cts:word-query xmlns:cts="http://marklogic.com/cts">
					<cts:text xml:lang="en">hello</cts:text>
				</cts:word-query>
			</query>
		</capability-query>
		<capability-query>
			<capability>update</capability>
			<query>
				<cts:word-query xmlns:cts="http://marklogic.com/cts">
					<cts:text xml:lang="en">world</cts:text>
				</cts:word-query>
			</query>
		</capability-query>
	</queries>
</role-properties>

```