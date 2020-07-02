# Setup

Debugger is a web application made using the lightweight Flask framework and the [d3](https://d3js.org) library for visualising a network trace stored in the MySQL instance. It also uses the open-source monitoring software [Grafana](https://grafana.com) to show revealing graphs and plots which provide further insight into the happenings in a network to a network administrator.

Begin the setup by cloning the repository onto your machine.

Ensure you have Python, Python3 and pip, pip3 installed as a prerequisite.

To set everything up, these things need to be done.
1. Install the required Python and Python3 libraries
2. Install a Grafana instance
3. Install a MySQL instance
4. Add credentials of Grafana and MySQL to config.py file to link Debugger with them
5. Make change to grafana.ini to allow embedding of Grafana into the app
6. Load trace of network into MySQL database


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
Install MySQL on your machine with the following steps: 
```console
user@user_computer:~$ sudo apt update
user@user_computer:~$ sudo apt install mysql-server
```

Login as root into MySQL with `$ sudo mysql`.
Create a new user and grant all privileges to that user by following steps outlined [here](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql).
Make a note of the MySQL username and password you have set while creating the new user.


### 4. Add credentials of Grafana and MySQL to config.py file to link Debugger with them

#### Link Debugger with MySQL
To allow Debugger to interact with the MySQL instance, open the config.py file in lib directory and set the value of the MYSQL_USER variable to your MySQL username, and the value of the MYSQL_PASSWORD variable to your MySQL password and save the file.

#### Link Debugger with Grafana
To allow Debugger to interact with the HTTP API of Grafana, we need an API key. The API key can be generated in Grafana using the following steps:
1. Login to Grafana. Go to the sidebar and select the API Keys option as shown. 

![Screenshot of API generation screen](https://github.com/sankalp-sangle/FlaskDebugger/blob/master/img/API1.png)
2. Click on the green Add API Key button, type in a name and create the key. Ensure you are choosing the Role as "Admin". A screen will pop up as shown. Copy the API key shown on screen.

![Screenshot of API generation screen](https://github.com/sankalp-sangle/FlaskDebugger/blob/master/img/API2.png)
3. Open config.py file in lib directory and set the value of the API_KEY variable as the API key that you copied in the previous step.

### 5. Make change to grafana.ini to allow embedding of Grafana into the app
grafana.ini is the configuration file used in Ubuntu for customising aspects of Grafana. This file is located at `/etc/grafana/grafana.ini`. For other operating systems, you can find the location of the file from [this link](https://grafana.com/docs/grafana/latest/installation/configuration/).
Make the following changes to allow embedding of Grafana into an iframe in our web application.
1. Uncomment (remove the ;) the allow_embedding line and set allow_embedding to true.
2. Uncomment the cookie_samesite:lax line and set value of cookie_samesite to none.
3. Save the file
4. Restart grafana to ensure changes take effect. In Ubuntu, this can be done by executing `sudo systemctl restart grafana-server`.
### 6. Load the trace into MySQL

Open up a terminal in the repository and type in the following command to load a particular trace into MySQL
```console
user@user_computer:~$ python load_records.py traces/scenarioFileName.pcap
```
This loads the trace contained in the file mentioned into a database in MySQL. The name of the database is the same as the file name (without the pcap extension) the database is loaded from.


#### Next, move onto the Setup guide to see how you can start the web application.