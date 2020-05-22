# LogbookDbService
The `LogbookDbService` hands writing data to and retrieving data from the influx logbook database. Alongside the `signalk` database which includes the measurements `config`, `resources`, `sources` and `vessels`, a database called `logbook` is created. Logbook only has one measurement called `event`. Within its Consturctor, `LogbookDbService` connects itself to the influx database and sets its database to `logbook`. See below:
```java
public LogbookDbService() {
        try {
            this.logbookInfluxDB = InfluxDBFactory.connect("http://localhost:8086", "admin", "admin");
            artemisInfluxDB = new InfluxDbService();
        } catch(InfluxDBException e) {
            System.out.println("Failed to connect to influx: " + e);
        }
        // successfully connected; save event to logbookDB
        logbookInfluxDB.setDatabase("logbook");
    }
```
The `username` and `password` needs to be changed :sweat_smile: 
In order to persist data to the database, the `LogbookDbService` has a method called `saveToLogBook(String eventType)` which accepts a parameter of type `String`, being either `auto` or an event like `MOB`, `Fire`, `Grounding`, etc. See `INSERT LIKE TO DATAMODEL` for a full list of the events. This method is either called by our [`LogbookEventHandler]` or by our `[LogbookAutoHandler]`.

The service then first queries the `signalk vessels` database to retrieve the last `navigation`, `speed through water`, etc values which will be used for our entry. Available measurements from the `vessels` database are:
```
TODO: INSERT VESSELS MEASUREMENTS
```
Based on the `eventType` passed to the method, the entry with its desired information will be stored to the logbook database. Below are a few examples:
```
TODO: INSERT EXAMPLES AS SOON AS THEY ARE COMPLETE WITHIN THE DATABASE
```