# Logbook Handlers
The purpose of the `Handler` would be to consume all messages of interest and to persist them to a database. To use a self implemented Handler, one would first need to add it to the list of handlers (see `ArtemisServer.startKvHandlers()`).

Within the Handler, the `initSession()` within the Constructor() is of great importance. The `initSession()` allows the filtering of important messages with the `filter` parameter.
```java
initSession(String filter)
initSession(String filter, String queue, RoutingType route)
```
The method can be called with solely the `filter` parameter or with all three parameters `filter`, `queue` and `route`. **TODO:** *describe the three, add examples of filters*. Calling the `initSession(null)` will initiate the Handler to listen to/capture all incoming messages. 

When a message of interest enters the system, the `consume(message)` of the Handler is called. The incoming messages have the format as described within the [data model specification](https://signalk.org/specification/1.3.0/doc/data_model.html). **TODO:** *show examples of messages*
The message is then broken down into its values...

Two Handlers are of importance: (names can be negotiated :smiley:)
* **[LogbookAutoHandler](#LogbookAutoHandler)**
* **[LogbookEventHandler](#LogbookEventHandler)**

## LogbookAutoHandler
Within a the `LogbookAutoHandler`, one can specify the `threshold` at which auto entries should be made to the `logbook` database. With the help of the implemented `TimerHandler`, the `LogbookAutoHandler` receives a message every `threshold` minutes and signals the `LogbookDbService` that it is time to create an auto logbook database entry.

```java 
logbookInfluxDB.saveToLogbook("auto");
```
To above statement is enough to trigger a logbook auto entry. This will create an entry like the following:
```shell
TODO: insert example
``` 

## LogbookEventHandler
The `LogbookEventHandler` handler listens to incoming messages with type:
```java 
initSession(
    AMQ_INFLUX_KEY + " LIKE '" + logbook + dot + event + "%' OR " //logbook.event
    + AMQ_INFLUX_KEY + " LIKE '%" + notifications + "%'" // //notifications.
);
```
to signal the `LogbookDbService` that the user has triggered an event and its time to make an entry. An event message looks like the following:
```json
{
   "value":"grounding",
   "timestamp":"2020-05-22T15:19:10.622Z",
   "$source":"unknown"
}
```
which in this example creates a `grounding` entry within the logbook database.

Please refer to [LogbookDbService](LogbookDbService) to see how the data is persisted.