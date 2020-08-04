# LogbookApiService

`LogbookApiService` provides an Interface insert and retrieve points from the logbook database. There are three endpoints available:
* `POST` `/logbook/event` which receives a request to create a new logbook entry. A new entry will be made with the `eventType` specified in message at the specified `timestamp`.
```JSON
{
   "value":{
      "message":"MOB",
      "timestamp":"2020-06-27T19:01:13.252Z"
   }
}
```
* `GET` `/logbook/event/getMeasurements` which receives a request to retrieve logbook points within a specified time interval. A response is returned with the points in JSON format. A `fromTime` and `toTime` are needed to specify the interval. Example `2020-08-01T00:00:00.067Z` - `2020-08-04T21:26:25.407Z`.
`https://34.107.1.234:8443/logbook/event/getMeasurements?fromTime=2020-08-01T00%3A00%3A00.067Z&toTime=2020-08-04T21%3A26%3A25.407Z`
```json
[
  {
    "time": "2020-08-04T17:41:35.518Z",
    "type": "Docked",
    "navigation": {
      "position": {
        "long": "-122.45149993896484",
        "lat": "37.817649841308594"
      },
      "heading": {
        "value": "2.4085543155670166",
        "unit": "rad"
      },
      "STW": {
        "value": "2.654534101486206",
        "unit": "m/s"
      },
      "SOG": {
        "value": "1.749111533164978",
        "unit": "m/s"
      },
      "COG": {
        "value": "3.3335788249969482",
        "unit": "rad"
      }
    },
    "environment": {
      "depth": {
        "value": "27.0",
        "unit": "m"
      },
      "wind": {
        "AWS": {
          "value": "10.494668960571289",
          "unit": "m/s"
        },
        "AWA": {
          "value": "1.3089969158172607",
          "unit": "rad"
        },
        "TWS": {
          "value": "10.183100700378418",
          "unit": "m/s"
        },
        "TWA": {
          "value": "1.4756810665130615",
          "unit": "rad"
        },
        "windDirection": {
          "value": "4.80925989151001",
          "unit": "m/s"
        }
      },
      "water": {
        "temperature": {
          "value": "289.1499938964844",
          "unit": "K"
        }
      }
    }
  },
  ...
]
```
* `GET` `/logbook/event/getMeasurements/amt` which returns the last `n` logbook entries.
`https://34.107.1.234:8443/logbook/event/getMeasurements/amt?amount=5`
```json
[
  {
    "time": "2020-08-04T23:36:16Z",
    "type": "auto",
    "navigation": {
      "position": {
        "long": "-122.44758333333333",
        "lat": "37.813433333333336"
      },
      "heading": {
        "value": "5.375614097369946",
        "unit": "rad"
      },
      "STW": {
        "value": "4.213301067369604",
        "unit": "m/s"
      },
      "SOG": {
        "value": "4.321334428071389",
        "unit": "m/s"
      },
      "COG": {
        "value": "5.619960192704944",
        "unit": "rad"
      }
    },
    "environment": {
      "depth": {
        "value": "22.5",
        "unit": "m"
      },
      "wind": {
        "AWS": {
          "value": "10.288891495408068",
          "unit": "m/s"
        },
        "AWA": {
          "value": "-1.012290966387847",
          "unit": "rad"
        },
        "TWS": {
          "value": "8.798463119085794",
          "unit": "m/s"
        },
        "TWA": {
          "value": "-1.441900511202837",
          "unit": "rad"
        },
        "windDirection": {
          "value": "4.178059681502107",
          "unit": "m/s"
        }
      },
      "water": {
        "temperature": {
          "value": "289.15",
          "unit": "K"
        }
      }
    }
  },
  ...
]
```
