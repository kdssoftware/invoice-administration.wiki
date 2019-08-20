##### Install extra package

This script makes the use of 'nodemon'.

To use this script you'll need to install the package by typing this command:

```npm i -g --save nodemon```

(Later on in development the default use will be node, but currenlty this is the better option)

##### How to use the script

To start the script normally:

```bash start.bash```

To start the script with quietly:

```bash start.bash -q```

To start the script so that monodb will never restart only node:

```bash start.bash -n```

You can also combine the options, for example:

```bash start.bash -q -n```

##### The help message of the script 
```
start.bash - script to start and restart database and server
 
start.bash [option]
 
options:

-h, --help  	:	shows this message

-n, --node	:	Only restarts node

-q, --quiet	:	no output is shown

-v, --verbose	:	verbose output (more output)

without flags	:	restarts mongodb and node every restart
```

If this guide is missing something or isn't explained properly create an issue in the repository and will work on it.
