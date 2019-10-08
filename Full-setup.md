The architecture shows the component diagram of integrating IslandViz with a conversational interface. These modules are developed independently so as to facilitate modularity and development. Full setup ensures setting up Island-viz with the database and conversational services.

![Component diagram of the architecture](https://github.com/DLR-SC/islandviz-hololens/blob/master/Docs/Images/component_diagram.png)

_**Device & Context Monitor**_ : Hololens is the device at use and the code is maintained in the current repository

_**Controller**_ : Controller is the Central unit which communicates with all the services. Controller is maintained at [iviz-controller](https://github.com/DLR-SC/iviz-controller)

_**Repository**_ : Repository is where the database is maintained. We have used a Java project based on OSGi framework from [RCE](http://rcenvironment.de/). The architecture is translated into a property graph (Neo4j Graph DB) using jQAssistant.

_**Conversational services**_ : This includes detecting intents and entities from the user utterance and Converting those intents into Graph queries. The NLP pipeline is maintained at [rique](https://github.com/DLR-SC/RiQue)

## Installation and Setup
Clone the repositories of [Device](https://github.com/DLR-SC/islandviz-hololens), [rique](https://github.com/DLR-SC/RiQue) and the [controller](https://github.com/DLR-SC/iviz-controller) in the same directory adjacent to each other.

Follow the readme.md instructions in each repository for the setup.

:warning: _It is highly encouraged to create a virtual environment while installing python packages, which otherwise might have dependency issues_

## Deployment
1. Build the island-viz application and deploy it to the Hololens device (_Device_)
2. Start the Neo4j server and ensure the graph is running (_Repository_)
3. Run the conversational interface services such as Rasa x and Rasa actions (_rique_)
4. Run the flask application (_controller_)

The island-viz application in Hololens now should be able to successfully communicate with all the modules. Check out `rique` for the list of user utterances one can ask.

:gun: **Troubleshooting**