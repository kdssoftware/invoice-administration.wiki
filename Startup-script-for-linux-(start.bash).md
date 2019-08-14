##### How to use the script

To start the script normally:

´´´bash start.bash´´´

To start the script with quietly:

´´´bash start.bash -q´´´

To start the script so that monodb will never restart only node:

´´´bash start.bash -n´´´

You can also combine the options, for example:

´´´bash start.bash -q -n´´´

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
