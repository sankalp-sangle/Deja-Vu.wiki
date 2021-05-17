# Setup

Debugger is a web application made using the lightweight Flask framework and the [d3](https://d3js.org) library for visualising a network trace stored in the MySQL instance. It also uses the open-source monitoring software [Grafana](https://grafana.com) to show revealing graphs and plots which provide further insight into the happenings in a network to a network administrator.

Begin the setup by cloning the repository onto your machine.

Also ensure you have docker and docker compose running on your system.

Steps to bring up the application:

```bash
cd FlaskDebugger
docker compose up
```

NOTE - This step will take about 5 minutes to build all images and run the containers. You can consider the setup to be up and ready when you see the following message on screen.

![Ready Message](https://github.com/sankalp-sangle/FlaskDebugger/blob/master/img/ReadyMessage.png)

Head over to [localhost:5000](http://localhost:5000) on a browser to visit the application!

## Steps to shut down the application

```bash
docker compose down  # Do this in a different terminal window from the one used for the docker compose up command
```

## Changing scenarios

We have 10 different scenarios available in the traces directory. By default, we load the microburst_incast_heavyhitter2 scenario. To load a different scenario, go into the docker_compose.yaml file and change the name of the scenario in the command tag.

