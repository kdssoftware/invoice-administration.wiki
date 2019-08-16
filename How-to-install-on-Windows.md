### How to install on Windows?

##### 1. Install all the needed programs

Download and install [NodeJS](https://nodejs.org/en/download/)

Download and install [MongoDB Compass](https://www.mongodb.com/download-center/community)

Download and install [Git](https://git-scm.com/downloads)

##### 2. Create a empty database

Open Mongodb Compass and create a new empty database on the default port "27017"

Take a look in the the [Getting started](https://docs.mongodb.com/manual/tutorial/getting-started/), at the tab MongoDB Compass. for more information

##### 3. Clone the repository

Open file explorer and choose where you want the program to be installed.

Right click > git bash here... 
and use this command

```git clone http://github.com/snakehead007/simple-invoice-administration.git```

##### 4.install npm packages

While you are in Git bash, type these commands:

```npm install -g express jade mongodb mongoose node-windows chartjs express-fileupload image-to-base64 --save```

```npm link node-windows```

```node win-install.js```

##### 5. You are done!

Now the program is a installed as service on your Windows pc. 

To edit its behavior check the "services manager".

To uninstall use command ```node win-uninstall.js```

If you cloned the repository, the file will automatically update everytime its started.

##### the default password is "password", you can always change this.

thanks for using my software!

If this guide is missing something or isn't explained properly create an issue in the repository and will work on it.
