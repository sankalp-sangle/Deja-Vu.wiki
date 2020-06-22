# User Guide

1. The file name (without the extension) of the pcap file whose records you have loaded into MySQL is also the name of the database in which the records are stored.
Eg. if you have loaded `microburst_incast_heavyhitter3.pcap` into MySQL, then the name of the database the records are stored in is `microburst_incast_heavyhitter3`.
2. Open the config.py directory and set the value of the DATABASE variable as name of the database that you noted in step 1 and save the file.
3. Run the following command in terminal to allow necessary preprocessing to be performed on the database.

```console
user@user-machine: $ python3 preprocess.py
```
4. Run the following command in terminal to start the app.

```console
user@user-machine: $ python3 app.py
```

5. Open up a web browser to localhost:5000 to access the web application Debugger.
6. Watch [this video]() for an idea on what you can do with Debugger.