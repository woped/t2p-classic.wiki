WOPED moved away from the local setup of Wordnet and migrated to the usage of a microservice to improve the overall performance and flexibility of the WOPED-Text2Process service.

This move was largely motivated by three key factors: reduced startup times, more efficient scaling, and easier upgradeability. By decoupling WordNet functionalities into a separate microservice, the system is able to initialize faster, as components start up independently of one another. Furthermore, this modular approach allows for more granular scaling, enabling the WordNet service to be scaled up or down based on its own demand, independently of other parts of the application. This also greatly enhances the upgradeability, as updates or modifications to the WordNet functionalities can be rolled out separately, reducing the risk of impacting the overall system.

## Connecting to Wordnet Microservice

The main application interacts with the WOPED-Wordnet Microservice, a supportive service offering several wordnet-related functionalities. 

### Configuring Connection Properties
You can configure the connection properties to the WOPED-Wordnet Microservice in the `de/dhbw/text2process/config/PropertiesWithJavaConfig.java` file.
This configuration File offers the following configurations:

* **wordnetHost**: The URL of the host where the WordNet microservice is running. By default, it's set to http://localhost. If the microservice is hosted on another server or in the cloud, this property should be updated with the appropriate IP address or hostname.

* **wordnetPort**: The network port that the WordNet microservice listens on for incoming connections. The default value is 5000. If the microservice is set up to listen on a different port, this property needs to be updated accordingly.

These settings ensure that the main application can successfully establish a connection with the WOPED-Wordnet Microservice, irrespective of the hosting environment.

## Wordnet Microservice

The Microservice implementation can be found at the following git:

[wordnet-rest-service](https://github.com/woped/wordnet-rest-service)

It includes a detailed description of the functionalities and endpoints of the microservice.


## Microservice usage

The App performs a healthcheck via `wordnetHost:wordnetPort/healthcheck` at the beginning of the startup.

The connection is first tested at the initialization of the first `de/dhbw/text2process/wrapper/WordNetInitializer.class` instance.

All connections to the API are implemented in the WordNetInitializer class.

The functionality is available via the WordnetFunctionality class. It contains higher level functions for needed wordnet use cases.

