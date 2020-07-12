# Logbook Handlers
The purpose of the `Handler` would be to consume all messages of interest and to persist them to the logbook time series database. To use a self implemented Handler, one would first need to add it to the list of handlers (see `ArtemisServer.startKvHandlers()`).

Within the Handler, the `initSession()` within the Constructor() is of great importance. The `initSession()` allows the filtering of important messages with the `filter` parameter.
```java
initSession(String filter)
initSession(String filter, String queue, RoutingType route)
```
The method can be called solely with the `filter` parameter or with all three parameters `filter`, `queue` and `route`. **TODO:** *describe the three, add examples of filters*. Calling the `initSession(null)` will initiate the Handler to listen to/capture all incoming messages. 

When a message of interest enters the system, the `consume(message)` of the Handler is called. The incoming messages have the format as described within the [data model specification](https://signalk.org/specification/1.3.0/doc/data_model.html). **TODO:** *show examples of messages*
The message is then broken down into its values...

Two Handlers are of importance: (names can be negotiated :smiley:)
* **[LogbookAutoHandler](#LogbookAutoHandler)**
* **[LogbookEventHandler](#LogbookEventHandler)**

## LogbookAutoHandler
The `TimerHandler` specifies at which rate/threshold auto entries should be made to the `logbook` database. When the timer reaches said threshold, a message will be broadcasted which is then consumed by the `LogbookAutoHandler`. Upon consumation, the LogbookAutoHandler signals the `LogbookDBService` that it is time to create an auto logbook database entry.

```java 
logbookInfluxDB.saveToLogbook("auto", Util.getIsoTimeString());
```
To above statement is enough to trigger a logbook auto entry. This will create an entry  with the current time like the following:
```shell
time                AWA                 AWS                COG               SOG               STW                TWA                 TWS                depth heading           posLat             posLong             type waterTemp windDirection
----                ---                 ---                ---               ---               ---                ---                 ---                ----- -------           ------             -------             ---- --------- -------------
1593370873252000000 -1.221730476674988  10.340335952885109 5.480333852513517 4.372778885548429 4.069256586433891  -1.6566400307530813 9.752649658395717  21.6  5.375614097369946 37.813233333333336 -122.4474           auto 289.15    3.823693821760436
``` 

## LogbookEventHandler
The `LogbookEventHandler` handler listens to incoming messages with type:
```java 
initSession(
    AMQ_INFLUX_KEY + " LIKE '" + logbook + dot + event + "%' OR " //logbook.event
    + AMQ_INFLUX_KEY + " LIKE '%" + notifications + "%'" // //notifications.
);
```
to signal the `LogbookDbService` that the user has triggered an event and it is time to make an entry. An event message looks like the following:
```json
{
   "value": {
      "message": "grounding",
      "timestamp":"2020-05-22T15:19:10.622Z",
   }
}
```
which in this example creates a `grounding` entry with the specified date and time within the logbook database.

Please refer to [LogbookDbService](LogbookDbService) to see how the data is persisted.