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
In order to persist data to the database, the `LogbookDbService` has a method called `saveToLogbook(String eventType, String timestamp)` which accepts a parameter of type `String`, being either `auto` or an event like `MOB`, `Fire`, `Grounding`, etc. as well as a `timestamp` in the ISO 8601 format. This method is either called by our [LogbookEventHandler](https://github.com/blackbox-dev/blackbox/wiki/LogBookHandler#LogbookEventHandler) or by our [LogbookAutoHandler](https://github.com/blackbox-dev/blackbox/wiki/LogBookHandler#LogbookAutoHandler).

The service then first queries the `signalk vessels` database to retrieve the desired values, ([see](https://github.com/blackbox-dev/blackbox/wiki/LogBook-Data-Model-Specification)), which will be used for our entry.
Based on the `eventType` passed to the method, the entry with its desired information will be stored to the logbook database. Below are a few examples:
```
time                     AWA                 AWS                COG                SOG                STW                TWA                 TWS                depth heading            posLat             posLong             type      waterTemp windDirection
----                     ---                 ---                ---                ---                ---                ---                 ---                ----- -------            ------             -------             ----      --------- -------------
2020-04-27T20:51:19.142Z 1.186823891627131   9.0542245159591    2.443460953349976  3.6011120233928238 4.192723284378788  1.5957276161830298  8.397540478778716  24    2.1293016879192646 37.81563333333333  -122.44958333333334 Engine Off       289.15    4.039188569533006
2020-05-25T14:24:29.103Z 1.4660765720099855  10.288891495408068 2.4783675383978325 3.8583343107780257 4.336767765314501  1.8363353586514735  10.604192263100183 25.5  2.1816615654910496 37.816116666666666 -122.45005          Fire      289.15    4.314702897049306
2020-06-05T19:01:13.252Z -1.1519173065792743 9.0542245159591    5.567600315133159  4.115556598163227  4.192723284378788  -1.6230818886191827 8.282764729175938  22.7  5.393067389893875  37.81366666666667  -122.44781666666667 Docking       289.15    3.9445184265139766
2020-06-18T12:55:06.624Z 1.2042771841510596  11.575002932334076 2.5656340010174743 3.498223108438743  3.7348676128331286 1.510728461352218   10.82572070748191  26.8  2.2514747355867635 37.81715           -122.45113333333333 MOB       289.15    4.076362462369692
2020-06-27T11:37:43.705Z -1.2042771841510596 9.928780293068787  5.497787145037446  4.321334428071389  4.10526770666782   -1.6529448232794337 9.300679536126761  21.6  5.393067389893875  37.8133            -122.44746666666667 MOB       289.15    3.844842321758012

```