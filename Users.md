## Users that are not undeployed by default

As of 3.15.1, the following users will not be undeployed:

- admin
- healthcheck
- infostudio-admin
- nobody

This list can be customized by modifying the instance of DeployUsersCommand that is used for deploying/undeploying users. 