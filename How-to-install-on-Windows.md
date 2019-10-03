### How to install on Windows?

##### 1. Install all the needed programs

Download and install [NodeJS](https://nodejs.org/en/download/)

Download and install [MongoDB Compass](https://www.mongodb.com/download-center/community)

Download and install [Git](https://git-scm.com/downloads)

(In the near future these Installation will no longer be necessary)

##### 2. Create a empty database

Open Mongodb Compass and create a new empty database on the default port "27017"

Take a look in the the [Getting started](https://docs.mongodb.com/manual/tutorial/getting-started/), at the tab MongoDB Compass. for more information

##### 3. Clone the repository

Open file explorer and choose where you want the program to be installed.

Right click > git bash here... 
and use this command

```git clone http://github.com/snakehead007/simple-invoice-administration.git```

##### 4.install npm packages

To install the packages and the server you need to execute the file.

```install.bat```

At location [project folder]\install\windows\install.bat

##### 5. You are done!

Now the program is a installed as service on your Windows pc. 

To edit its behavior check the "services manager".


* To uninstall the program exectute file 

  ```uninstall.bat```

  At location [project folder]\install\windows\install.bat

If you cloned the repository, the file will automatically update everytime its started.

##### the default password is "password", you can always change this.

thanks for using my software!

If this guide is missing something or isn't explained properly create an issue in the repository and will work on it.
