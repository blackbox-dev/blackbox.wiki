## Docker

To get the containers for signalk and influxdb you have to get the start-script.sh from the https://github.com/blackbox-dev/artemis-server/tree/dockerBuild. 
Now you just have to start the shell script and it will automatically download and build the current blackbox/artemis-server.
It then will build the docker images and run them.
For the configuration of the google cloud server you can add it as start-script when creating a new instance.

TODO:
- container for telegraf
- port configurations
