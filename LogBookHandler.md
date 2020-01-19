The purpose of the `Handler` would be to consume all messages of interest and to persist them to a database. To use a self implemented Handler, one would first need to add it to the list of handlers (see ArtemisServer.startKvHandlers()).

Within the Handler, the `initSession()` within the Constructor() is of great importance. The initSession() allows the filtering of important messages with the `filter` parameter.
```java
initSession(String filter)
initSession(String filter, String queue, RoutingType route)
```
The method can be called with solely the `filter` parameter or with all three parameters `filter`, `queue` and `route`. **TODO:** *describe the three, add examples of filters*. Calling the `initSession(null)` will initiate the Handler to listen to/capture all incoming messages. 

When a message of interest enters the system, the `consume(message)` of the Handler is called. The incoming messages have the format as described within the [data model specification](https://signalk.org/specification/1.3.0/doc/data_model.html). **TODO:** *show examples of messages*
The message is then broken down into its values...

Two Handlers are of importance: (names can be negotiated :smiley:)
* AutoLogHandler
* EventTriggeredHandler

### AutoLogHandler
The `AutoLogHandler` takes care of capturing all incoming messages of interest to create a `AutoDBEntry`. This entry will be created every time a specified threshold (of 30 minutes) has been reached.

### EventTriggeredHandler
The `EventTriggeredHandler` handles the creation of the database entry when an event has been triggered by the log book user. See a list of possible events here. **TODO:** *create list* see specification..

In order to do so, when an `EventTriggeredMessage` arrives into the system, the `EventTriggeredHandler` will have to query and retrieve the needed data of interest in order to create and save the `EventTriggeredEntry` into the database.