# LogbookDbService
The `LogbookDbService` handels writing data to and retrieving data from the influx logbook database. Alongside the `signalk` database which includes the measurements `config`, `resources`, `sources` and `vessels`, a database called `logbook` is created. Logbook only has one measurement called `event`. Within its Consturctor, `LogbookDbService` connects itself to the influx database and sets its database to `logbook`. See below:
```java
public LogbookDbService() {
    try {
        this.logbookInfluxDB = InfluxDBFactory.connect("http://localhost:8086", "admin", "admin");
        // also create an artemisInfluxDB instance in order to query the 'vessels' database
        artemisInfluxDB = new InfluxDbService();
    } catch(InfluxDBException e) {
        logger.error("Failed to connect to influx: ", e);
    }
    // connection successful; set database to logbook
    logbookInfluxDB.setDatabase("logbook");
    // enable batch writes to get better performance
    logbookInfluxDB.enableBatch(BatchOptions.DEFAULTS);
    // retention policy states how long influx should store the data before deleting it
    logbookInfluxDB.setRetentionPolicy("autogen");
}  
```
The `username` and `password` needs to be changed :sweat_smile: 
In order to persist data to the database, the `LogbookDbService` has a method called `saveToLogBook(String eventType)` which accepts a parameter of type `String`, being either `auto` or an event like `MOB`, `Fire`, `Grounding`, etc. See the [data model](https://github.com/blackbox-dev/blackbox/wiki/LogBook-Data-Model-Specification) for a full list of the events. This method is either called by our `[LogbookEventHandler]()` or by our `[LogbookAutoHandler]()`.

The service then first queries the `signalk vessels` database to retrieve the desired *(also see list of values in the data model specification)* values which will be used for our entry.
Based on the `eventType` passed to the method, the entry with its desired information will be stored to the logbook database. Below are a few examples:
```
TODO: INSERT EXAMPLES AS SOON AS THEY ARE COMPLETE WITHIN THE DATABASE
```