## Prerequisites ##
* Java SE 11 : for x86: https://java.com/en/download/, or for Rpi: https://www.bell-sw.com/pages/java-11.0.2
* InfluxDb (1.6+): https://portal.influxdata.com/downloads#influxdb
* Apache Maven 3+: https://maven.apache.org/download.cgi
* Git: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

If docker is desired, one needs to also install:
* Docker : https://docs.docker.com/desktop/
* Docker-Compose : https://docs.docker.com/compose/install/

## Installation ##
```shell
git clone https://github.com/blackbox-dev/artemis-server.git
cd artemis-server
sudo mvn clean install
```
now one can either start the server with:
```
mvn exec:exec
```
or go on to the next section and build docker containers. **NB:** a running instance of influxdb is needed in order to run the server.

## Docker ##
One can also run signalk, influxdb and telegraf via docker.\
To build the docker images one has to build the following containers using the Docker files within the `artemis-server` directory:
```shell
docker build --tag blackbox:signalk -f docker/signalk/Dockerfile .
docker build --tag blackbox:influxdb -f docker/influxdb/Dockerfile .
docker pull telegraf
```
Afterwards one can start all containers with a single command:  
```
docker-compose up
```

## Automated installation ##
There is also the possibility to install everything needed with the provided start-script from https://github.com/blackbox-dev/artemis-server/blob/master/start-script.sh for an ubuntu system.
Or with the start-script https://github.com/blackbox-dev/artemis-server/blob/master/start-script-pi.sh for raspbian.  
Regarding the google-cloud server the start-script can also be added while creating the instance.


## Telegraf ##
setup /etc/telegraf/telegraf.conf with:
```
[agent]
  interval = "10s"
  round_interval = true
  metric_batch_size = 1000
  metric_buffer_limit = 10000
  collection_jitter = "0s"
  flush_interval = "10s"
  precision = ""
  hostname = ""
  omit_hostname = false

[[outputs.influxdb]]
  urls = ["http://127.0.0.1:8086"]
  database = "logbook"

[[inputs.influxdb_listener]]
  service_address = ":8186"
  read_timeout = "10s"
  max_body_size = "500MiB"
  max_line_size = "64KiB"
```
and replace `urls` with the address of a raspberry or cloud server.  
Allow tcp/udp access to port 8086:  
```
sudo ufw allow 8086/tcp
```
Notice that telegraf also needs to be configured if one wishes to automate the installation.