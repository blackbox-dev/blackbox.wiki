To get the containers for signalk influxdb and telegraf you have to get the start-script.sh from the https://github.com/blackbox-dev/artemis-server/tree/dockerBuild. 
Now you just have to start the shell script and it will automatically download and build the current blackbox/artemis-server.
It then will build the docker images and run them.
For the configuration of the google cloud server you can add it as start-script when creating a new instance.
If you're using ubuntu you can use start-script.sh. If you're using raspbian you have to use the start-script-pi.sh.
If you're not using either of them you probably have to install it manually but with the start-script as template you just have to replace architecture related commands using the architecture you're working on.
