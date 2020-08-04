The Timer is implemented in the Artemis server as an handler. It consumes messages with a key/path which contains `navigation.datetime` or `timer`.  The main aspect of the timer are the *Conditions*. They can be defined to do an action when the timer reaches a specific value.

The Timer makes use of the messages with `navigation.datetime` which are mainly used for the system clock in Artemis. They are sent every second from *TimeUpdater.java*.

Keys with `timer` will get processed depending on their key reference which are described below.



## Key References with Examples

The example messages in delta format are designed for the  signalK endpoint *Post* `/signalk/v1/api`.

### /vessels/\<RegExp>/timer/set

Description: The property `setTimer` will set the timer on the given value in seconds.

```
{ 
    "setTimer": 60,
}
```

Example Message in Delta Format:

```
{"context":"vessels.self","updates":[{"values":[{"path": "timer.set","value":{"setTimer": 60}}]}]}
```



### /vessels/\<RegExp\>/timer/condition/\<ID>/set

Description:  set a condition

This message will set a condition for the timer. The ID in the path is necessary for keeping track of all conditions such as deleting them.   If the timer reaches `timeValue` the `action` will be performed. For now possible actions are `notification` ,`logbookEntry` and `setTimer`. To update an existing condition just send a new condition message with the exact Id and the new values.

#### `notification` 

Will create a new notification message which will get sent to the system when timer reaches *onTimerValue*.

Example `notification`:

```
{ 
    "onTimerValue": 30,
    "action" : "notification"
    "notification": {"state": "alarm",
    		  	      "message": "do something"
    		  	      "method": ["visual", "sound"] }
}
```

Full delta format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.conditionID.set","value": {onTimerValue": 30, "action": "notification", "notification": {"state": "alarm","message": "remind me of something","method": ["sound"] }}}]}]}
```



#### `logbookEntry`

Will send a new message to initiate a logbook entry when timer reaches *onTimerValue*. `LogbookAutoHandler` will receive this message and trigger a new logbook entry.

Example `logbookEntry`:

```
{ 
    "onTimerValue": 0,
    "action" : "logbookEntry"
}
```

Full delta format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.conditionID.set","value": {"onTimerValue": 0, "action": "logbookEntry"}}]}]}

```


#### `setTimer`

Will set the timer when timer reaches *onTimerValue* on the given value.

Example`setTimer`:

```
{ 
    "onTimerValue": 0,
    "action" : "setTimer",
    "setTimer" : 15
}
```

Full delta format message example:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.conditionID.set","value": {"onTimerValue": 0, "action": "setTimer", "setTimer": 15}}]}]}
```



### /vessels/\<RegExp\>/timer/condition/\<ID>/delete

Description: remove a condition with id

Full delta format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.conditionID.delete","value": null]}]}
```

This message will remove a condition if it was previously set under the given id. 

------



## Get timer related data from server

Get data with endpoint `GET /signalk/v1/api/{path}`   

Examples:

- Get all timer related data: *path* = /vessels/self/timer
- Get conditions: *path* = /vessels/self/timer/conditions
- Get timer time: *path* = /vessels/self/timer/time
- ...

Default entries within the database after the server starts:

```
{
  "condition": {
    "defaultSetTimer": {
      "set": {
        "value": {
          "onTimerValue": 0,
          "action": "setTimer",
          "setTimer": 1800
        },
        "timestamp": "2020-08-03T11:23:56.587Z",
        "$source": "self"
      }
    },
    "defaultLogbookEntry": {
      "set": {
        "value": {
          "onTimerValue": 0,
          "action": "logbookEntry"
        },
        "timestamp": "2020-08-03T11:23:56.701Z",
        "$source": "self"
      }
    }
  },
  "set": {
    "value": {
      "setTimer": 1800
    },
    "timestamp": "2020-08-03T11:23:56.850Z",
    "$source": "self"
  },
  "time": {
    "value": 1652,
    "timestamp": "2020-08-03T11:26:24.352Z",
    "$source": "self"
  }
}
```

Future Todo's: delete handler timer conditions in the server. For example set value = null.

### Helpful 

Influx query to get all data related to timer:

`SELECT * FROM vessels WHERE "skey" =~ /timer/ ORDER BY time DESC LIMIT 60`

