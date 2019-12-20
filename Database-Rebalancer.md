Version 3.17.0 adds support for creating range partitions and query partitions via the [Database Rebalancer endpoints](http://docs.marklogic.com/REST/management/database-rebalancer). These partitions are part of configuring Tiered Storage, and it's worth reading [the documentation on Tiered Storage](https://docs.marklogic.com/guide/admin/tiered-storage) to understand how partitions work and what the requirements are for configuring them. 

Partitions are database-specific resources, and thus to deploy them, you should store partition files in a database-specific directory. For example, for a database named "my-database", you'd put range partitions in the following directory:

    src/main/ml-config/databases/my-database/partitions/



