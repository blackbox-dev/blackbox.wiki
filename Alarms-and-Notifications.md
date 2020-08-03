This documentation uses an example to describe how to deal with alarms / notifications. An alarm can be defined, triggered, viewed and deleted. There is already an implementation for Alarms and Notifications on the Artemis server. But it is incomplete and therefore corresponding changes / fixes for the desired behavior were made.

More on alarms and notifications under the signalk specification: https://signalk.org/specification/1.4.0/doc/notifications.html.



The following example is made with the key: `environment.depth.belowKeel.values.unknown.meta.zones`

#### Define the Alarm 

Endpoint: POST /signalk/v1/api:

```
{"context":"vessels.self","updates":[{"values":[{"path": "environment.depth.belowKeel.values.unknown.meta.zones","value":[{"lower":0.0,"upper":1.5,"state":"alarm", "method": ["visual", "sound"], "message":"Running aground!"}]}]}]}
```



#### View the Alarm 

Endpoint: GET /signalk/v1/api/{path} with  path = vessels/self/environment.depth.belowKeel



#### Delete the Alarm 

Endpoint: POST /signalk/v1/api: set `value` to `null`

```
{"context":"vessels.self","updates":[{"values":[{"path": "environment.depth.belowKeel.values.unknown.meta.zones","value":null}]}]}
```



------

#### Trigger Notification/Alarm 

Endpoint: *POST /signalk/v1/api*

Change the value `environment.depth.belowKeel` so that it falls into the defined alarm zone.

```
{"context":"vessels.self","updates":[{"values":[{"path": "environment.depth.belowKeel","value":1}]}]}
```



#### View Notification(the triggered alarm)  

Endpoint: *GET /signalk/v1/api/{path}* with  path = vessels/self/notifications

All triggered alarms are saved under the path `notifications`. The request outputs all notifications.

**Result**:

```
{
  "environment": {
    "depth": {
      "belowKeel": {
        "value": {
          "method": [
            "visual",
            "sound"
          ],
          "state": "alarm",
          "message": "Running aground!"
        },
        "timestamp": "2020-08-03T17:25:39.779Z",
        "$source": "unknown"
      }
    }
  }
}`
```



#### Delete Notification(the triggered alarm)  

Triggered alarms can be 'cleared' again by setting their `value` to `null`.

Endpoint: POST /signalk/v1/api

```
{"context": "vessels.self","updates": [{"values": [{"path": "notifications.environment.depth.belowKeel","value": null}]}]}
```

**Result in the database**:

```
{
  "environment": {
    "depth": {
      "belowKeel": {
        "value": null,
        "timestamp": "2020-08-03T11:41:37.790Z",
        "$source": "unknown"
      }
    }
  }
}
```



