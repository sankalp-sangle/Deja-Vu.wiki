# Developer Guide

This guide is meant to provide you with an understanding of the workflow of the application as well as the preprocessing done on the database and help you understand how each of the components in the system interact with each other.

![](https://github.com/sankalp-sangle/FlaskDebugger/blob/master/img/ArchitectureDiagram.png)

The major components of Debugger are mentioned in the diagram above. Let's talk about them individually:
1. The app.py file - This file contains URL endpoint handler functions that service requests received on the particular endpoints. The app.py makes use of the core.py module which contains classes that model the various entities in our application like Switch, Flow, Scenario and the like. It also communicates with the MySQL instance to fetch data and pass it on to the front end / Grafana.
2. The preprocess.py file - This file contains code that is supposed to run before running the app.py file. It interacts with the Grafana server as well as the MySQL server to read data about records, use that data to create new tables for calculating quantities like Relative Ratios for flows, Ingress and Egress throughputs for switches and the like.
3. Front-end files - Front end is also handled by the Flask framework and all front end files and templates are stored in the /templates directory. Front end CSS files are stored in the /static directory. These are as per conventions defined by the Flask framework. <Insert documentation on Flask>
4. Grafana - Grafana is a visualisation software whose running instance takes in a JSON string configuration for generating a dashboard that pulls data from MySQL instance and plots it. This dashboard can be viewed over a browser.
5. MySQL server instance - Running instance of MySQL that stores the trace data in the form of tables.

### Communication between our backend (app.py, preprocess.py) and Grafana
* Grafana has exposed an HTTP API for communicating with it [here](https://grafana.com/docs/grafana/latest/http_api/). Our backend communicates with Grafana using these HTTP endpoints to specify dashboards. 
* Every dashboard is specified using a JSON string describing each aspect of the dashboard like panels, time windows, colours of graphs, the specific query to be sent to MySQL so as to retrieve the data and plot it. More details about this are given [here](https://grafana.com/docs/grafana/latest/http_api/dashboard/).
* Our backend uses the classes prefixed with "Grafana"(like Grafana_Panel, Grafana_Xaxis) in the core module to generate the JSON string describing the Panels and other aspects of the dashboard, and then sends this generated JSON string to Grafana via the exposed HTTP APIs.


### Communication between our backend (app.py, preprocess.py) and MySQL instance
* Communication between our backend and MySQL happens through an object of the class MySQL_Manager defined in the core module.
* This class is a wrapper around the classes defined in mysql.connector library, a standard library for communication between a Python script and a MySQL instance.
