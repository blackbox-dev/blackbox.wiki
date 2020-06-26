

The timer is implemented as an handler in Artemis. It consumes messages with a key/path which contains `navigation.datetime` or `timer`. 

Messages with `navigation.datetime` are used to for the actual timer as a counter. They will get send every second from *TimeUpdater.java*  with the purpose of a system clock in Artemis.

Keys with `timer` will get processed dependent on their key reference which are described below.

Path of example message with normal signalK: Post `/signalk/v1/api`


------

## Key References with Examples

### /vessels/< RegExp >/timer/set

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



### /vessels/\<RegExp\>/timer/condition/set

Description:  set a condition

This message will set a condition for the timer. If the timer reaches `timeValue` the `action` will be performed. For now possible actions are `notification` ,`logbookEntry` and `setTimer`. It also needs a mandatory unique `id` for keeping track of all conditions such as deleting them. To update an existing condition just send a new condition message with the exact id and the new values.

#### `notification` 
will create a new notification message which will get send to the system. Example see above.
Example `notification`:
```
{ 
    "id": "12345",
    "onTimerValue": 30,
    "action" : "notification"
    "notification": {"state": "alarm",
    		  	      "message": "do something"
    		  	      "method": ["visual", "sound"] }
}
```

Full delta Format message:

```

{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.set","value": {"id": "12345", "onTimerValue": 30, "action": "notification", "notification": {"state": "normal","message": "remind me of something","method": ["sound"] }}}]}]}
```



#### `logbookEntry`
will send a new message containing the path *logbook.auto*. _LogbookAutoHandler_ will receive this message and trigger a new logbook entry.

Example `logbookEntry`:
```
{ 
    "id": "98765",
    "onTimerValue": 0,
    "action" : "
}
```
Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.set","value": {"id": "conditionLogbookEntryID", "onTimerValue": 0, "action": "setTimer", "setTimer": 15}}]}]}

```


#### `setTimer`
will set the timer on the given value.

Example`setTimer`:
```
{ 
    "id": "conditionTimerID",
    "onTimerValue": 0,
    "action" : "setTimer",
    "setTimer" : 15
}
```

Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.set","value": {"id": "conditionTimerID", "onTimerValue": 0, "action": "setTimer", "setTimer": 15}}]}]}
```



### /vessels/\<RegExp\>/timer/condition/delete

Description: remove a condition with id

```
{
    "id": "conditionTimerID",
}
```

Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.delete","value": {"id": "conditionTimerID"}}]}]}
```

This message will remove a condition if it got previous set under the given id. 