# User Guide

1. Make a note of the name of the database in MySQL in which you have loaded the trace.
2. Open the config.py directory and set the value of the DATABASE variable as name of the database that you noted in step 1 and save the file.
3. Run the following command in terminal to allow some preprocessing to be performed on the database.

```console
user@user-machine: $ python3 preprocess.py
```
4. Run the following command in terminal to start the app.

```console
user@user-machine: $ python3 app.py
```

5. Open up a web browser to localhost:5000 to access the web application Debugger.
6. Watch [this video]() for an idea on what you can do with Debugger.