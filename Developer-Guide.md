# Developer Guide

This guide is meant to provide you with an understanding of the workflow of the application as well as the preprocessing done on the database and help you understand how each of the components in the system interact with each other.

![](img/ArchitectureDiagram.png)

The major components of Debugger are mentioned in the diagram above. Let's talk about them individually:
1. The app.py file - This file contains URL endpoint handler functions that service requests received on the particular endpoints. The app.py makes use of the core.py module which contains classes that model the various entities in our application like Switch, Flow, Scenario and the like.
2. The preprocess.py file - This file contains code that is supposed to run before running the app.py file. It interacts with the Grafana server as well as the MySQL server to read data about records, use that data to create new tables for calculating quantities like Relative Ratios for flows, Ingress and Egress throughputs for switches and the like.
3. Front-end files - Front end is also handled by the Flask framework and all front end files and templates are stored in the /templates directory. Front end CSS files are stored in the /static directory. These are as per conventions defined by the Flask framework. <Insert documentation on Flask>
4. Grafana - 
5. MySQL server instance - 

# Communication between our backend (app.py, preprocess.py) and Grafana
### The Grafana JSON Dashboard Model and HTTP API

# Communication between our backend (app.py, preprocess.py) and MySQL instance

