# Database Synchronization
![](https://user-images.githubusercontent.com/11602906/83927617-beb54700-a78d-11ea-9b24-dc3d2986d8e3.jpeg)

To sync both InfluxDB instances, [telegraf](https://www.influxdata.com/time-series-platform/telegraf/) is being used. Telegraf is a plugin-driven server agent for collecting and sending metrics and events from databases, systems, and IoT sensors. Telegraf needs to be run with a config file. Within the config file one can use a variety of input and output plugins to tell telegraf where to get its data from and where to send the corresponding data to. The config file used to sync both InfluxDB instances is the following:
```shell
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
  #urls = ["http://127.0.0.1:8086"]
  urls = ["http://34.70.212.70:8086"]
  database = "test"

[[inputs.influxdb_listener]]
  service_address = ":8186"
  read_timeout = "10s"
  max_body_size = "500MiB"
  max_line_size = "64KiB"

[[outputs.file]]
  files = ["stdout", "/tmp/metrics.out"]
  data_format = "influx"
  influx_max_line_bytes = 0
  influx_sort_fields = false
  influx_uint_support = false
```
The `inputs.influxdb_listener` accepts metrics and the `outputs.influxdb` tells Telegraf where to send the data it gets from the input plugins. This has the configurations for sending the metrics to our cloud InfluxDB instance. On the cloud server, the url will point to the RPi InfluxDB instance.

Every time an event is being saved to the logbook database, the `artemis-server` also triggers a curl command which transfers the point over the network which then becomes an input metric for telegraf. See the following code snippet:
```java
// send curl post request to telegraf
try {
    String line_protocol = String.format("event,eventType=%s posLat=%s,posLong=%s,depth=%s,windSpeed=%s,windDirection=%s,heading=%s,cog=%s,stw=%s,SoG=%s,waterTemp=%s",
        eventType, posValues[0].trim(), posValues[1].trim(), depth, windSpeed, windDirection, heading, cog, stw, sog, waterTemp);
    System.out.println("line_protocol: " + line_protocol);
    String[] command = {"/bin/sh", "-c", "curl -i -XPOST 'http://localhost:8186/write' --data-binary '" + line_protocol + "'"};
    Process p = Runtime.getRuntime().exec(command);
    p.destroy();
} catch (Exception e) {
    System.out.println(e);
}
```
[InfluxDB Line Protocol](https://docs.influxdata.com/influxdb/v1.8/write_protocols/line_protocol_tutorial/), *a text based format for writing points to the database*, is used create a "correct" point to be sent to telegraf. The line protocol consists basically of three elements: a `measurement`, `tag field` and `key field`. If we take the following line protocol for example:
```
event,eventType=MOB posLat=37.81,posLong=-121.09
```
`event` would be the measurement we want to write the point to, `eventType=MOB` is a `tag field` and `posLat=37.81,posLong=-121.09` are `key fields`. `Measurement` and `tag fields` are separated by a comma. More tag fields are also separated by a comma. `Whitespace` is used to separate `tag fields` and `key fields` and the different `key fields` are then also separated by commas. At the end of the line protocol one can also insert a timestamp in ns also separated by whitespace.

## Advantages of using Telegraf
With Telegraf the messages are queued. So if the server is not available, telegraf will try to resend the message. **HOW LONG? need to find out**
