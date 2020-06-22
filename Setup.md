# Setup

Debugger is a web application made using the lightweight Flask framework and the [d3](https://d3js.org) library for visualising a network trace stored in the MySQL instance. It also uses the open-source monitoring software [Grafana](https://grafana.com) to show revealing graphs and plots which provide further insight into the happenings in a network to a network administrator.

Begin the setup by cloning the repository onto your machine.

To set everything up, these things need to be done.
1. Install the required Python and Python3 libraries
2. Install a Grafana instance
3. Install a MySQL instance
4. Add credentials of Grafana and MySQL to config.py file to link Debugger with them
5. Load trace of network into MySQL database


### 1. Setup of Python and Python3 libraries needed for interaction with MySQL and Grafana instances.
Open a terminal / shell session and navigate to the cloned repository.
Type the following command to install the required libraries.
```console
user@user_computer:~$ pip install -r requirementsPython.txt
user@user_computer:~$ pip3 install -r requirementsPython3.txt
```

### 2. Install a Grafana instance
Depending on your operating system, instructions for installing Grafana may vary. Use [this link](https://grafana.com/docs/grafana/latest/installation/) for installation. Ensure that you have also started the Grafana server on your machine, the details of which will be given in the link. 

Grafana opens up an instance on port 3000. Type localhost:3000 in your web browser to access Grafana. The default login credentials are "admin" for both the username and password. Once you've logged in, you can change the credentials if you so wish.

### 3. Install a MySQL instance
Install MySQL on your machine following the steps on this [link (for Ubuntu)](https://linuxize.com/post/how-to-install-mysql-on-ubuntu-18-04/).
Login as root into MySQL (following steps outlined in link).
Create a new user as shown in the picture below taken from the link. 
Download and install the appropriate MySQL Community server instance for your operating system from the [following link](https://dev.mysql.com/downloads/mysql/). Set up a user (default is root) on the MySQL server and note the username and password. Ensure you can login to the server using said username and password.

### 4. Add credentials of Grafana and MySQL to config.py file to link Debugger with them

##### Link Debugger with MySQL
To allow Debugger to interact with the MySQL instance, open the config.py file in lib directory and set the value of the MYSQL_USER variable to your MySQL username, and the value of the MYSQL_PASSWORD variable to your MySQL password and save the file.

##### Link Debugger with Grafana
To allow Debugger to interact with the HTTP API of Grafana, we need an API key. The API key can be generated in Grafana using the following steps:
1. Login to Grafana
2. Go to the sidebar and select the API Keys option as shown.

![Screenshot of API generation screen](https://github.com/sankalp-sangle/FlaskDebugger/blob/master/img/API1.png)
3. Click on the green Add API Key button, type in a name and create the key. A screen will pop up as shown. Copy the API key shown on screen.

![Screenshot of API generation screen](https://github.com/sankalp-sangle/FlaskDebugger/blob/master/img/API2.png)
4. Open config.py file in lib directory and set the value of the API_KEY variable as the API key that you copied in the previous step.

5. Pending : Add instructions on how to load the trace into MySQL