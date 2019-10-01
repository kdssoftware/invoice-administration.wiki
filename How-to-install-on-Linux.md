### How to install on Linux?

##### 1. Install all the needed programs

Download and install [NodeJS](https://nodejs.org/en/download/package-manager/)

Guide to install [MongoDB](https://docs.mongodb.com/manual/administration/install-on-linux/)
   
Install git if you haven't ```sudo apt-get install git```

##### 3. Clone the repository
   
Find a spot where the program will be installed then clone the repository using this command:

```git clone http://github.com/snakehead007/simple-invoice-administration.git```

##### 4.install npm packages

Install all the npm package that are needed for the program using this (script) command:

(when location of the terminal is the root folder of the project)

```bash ./install/linux/install.bash```

##### 5. You are done!
   
To start the program you can either use the script or mannually.
   
* If you want to use the script use:
   
   (when location of the terminal is the root folder of the project)

   ```bash ./install/linux/start.bash```
   
   For more info at the script check the decicated wiki page for it.
 
* If you want to do it manually:
   
   Start up mongodb on the default port "27017" by using
   
   ```mongod```
   
   when it says you dont have the premission check the '/data/db' files ownages, you can change its user by:
   
   ```sudo chown [USER]:[GROUP] -r ``` 
   
   After mongodb is up, start Nodejs:
   
   ```node .```

Now the program is online and ready to be used.

##### the default password is "password", you can always change this.

thanks for using my software!



If this guide is missing something or isn't explained properly create an issue in the repository and will work on it.

