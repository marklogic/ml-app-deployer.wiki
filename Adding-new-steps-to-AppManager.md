The AppManager class is responsible for creating and deleting an application. As any given application may have many custom requirements for how it is configured - some may require CPF, some may have scheduled tasks, etc - AppManager is designed to be very loosely-coupled to each of the steps involved in creating/deleting an application.

To achieve this, all the actual configuration steps are implemented via one or more implementations of the AppPlugin interface (I'm not crazy about that name, as it implies a plugin that's part of the application, but it's a plugin that's part of creating/deleting an application). During the create/delete processes, each plugin is given a chance to perform any processing it wishes in order to create/delete an application - e.g. creating a REST API instance, configuring a database, configuring CPF, anything. 

In order to know what plugins to invoke, AppManager depends on an instance of a Spring ApplicationContext to find implementations of AppPlugin. Thus, AppManager is configured by providing any kind of a Spring container with any number of plugins in it, thereby keeping AppManager unaware of all the concrete steps involved in creating/deleting an application.

While AppManager is unaware of what the plugins actually do, 

