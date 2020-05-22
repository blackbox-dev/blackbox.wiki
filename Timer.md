

The timer is implemented as an handler in Artemis. It consumes messages with a key/path which contains `navigation.datetime` or `timer`. 

Messages with `navigation.datetime` are used to for the actual timer as a counter. They will get sent every second from *TimeUpdater.java*  with the purpose of a system clock in Artemis.

Keys with `timer` will get processed dependent on their key reference which are described below.



------

### Key References with Examples

#### /vessels/< RegExp >/timer/start

Description:  start timer

```
{ 
    "setTimer": 60,
    "notification": {"state": "normal",
    		  	      "message": "started timer",
    		  	      "method": ["visual"] }
}
```

Example Message in Delta Format:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.start","value": {"timeValue": 60, "action": "notification", "notification": {"state": "normal","message": "started timer","method": ["sound"] }}}]}]}"}}]}]}
```

The property `setTimer` will set the timer on the given value in seconds. The timer will also be started. If a `notification` value exists a new notification message will get send to the system.

#### /vessels/\<RegExp\>/timer/stop

Description: stop timer

```
{ 
    "notification": {"state": "normal",
    		  	      "message": "do something",
    		  	      "method": ["visual"] }
}
```

Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.stop","value": {"notification": {"state": "normal","message": "stop timer,"method": ["sound"] }}}]}]}"}}]}]}
```

The timer will be stopped. If a `notification` value exists a new notification message will get send to the system.

#### /vessels/\<RegExp\>/timer/condition/set

Description:  set a condition

```
{ 
    "id": "12345",
    "timeValue": 30,
    "action" : "notification"
    "notification": {"state": "alarm",
    		  	      "message": "do something"
    		  	      "method": ["visual", "sound"] }
}
```

Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.set","value": {"id": "12345", "timeValue": 30, "action": "notification", "notification": {"state": "normal","message": "remind me of something","method": ["sound"] }}}]}]}
```

This message will set a condition for the timer. If the timer reaches `timeValue` the `action` will be performed. For now possible actions are `notification` ,`logbookEntry` and `setTimer`. It also needs a mandatory unique `id` for keeping track of all conditions such as deleting them. To update an existing condition just send a new condition message with the exact id and the new values.

`notification` will create a new notification message which will get send to the system. Example see above.

`logbookEntry` will send a new message containing the path *logbook.auto*. `LogbookAutoHandler` will receive this message and trigger a new logbook entry. Furthermore a notification message will get send.

```
{ 
    "id": "98765",
    "timeValue": 0,
    "action" : "logbookEntry",
    "notification": {"state": "normal",
    		  	      "message": "logbook entry"
    		  	      "method": ["visual"] }
}
```

Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.set","value": {"id": "98765", "timeValue": 0, "action": "logbookEntry", "notification": {"state": "normal","message": "logbook entry","method": ["sound"] }}}]}]}
```

`setTimer` will set the timer on the given value.

```
{ 
    "id": "54321",
    "timeValue": 0,
    "action" : "setTimer",
    "setTimer": 120,
    "notification": {"state": "normal,
    		  	      "message": "set timer"
    		              "method": ["visual"] }
}
```

Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.set","value": {"id": "54321", "timeValue": 0, "action": "setTimer", "setTimer": 120, "notification": {"state": "normal","message": "set timer","method": ["visual"] }}}]}]}
```



#### /vessels/\<RegExp\>/timer/condition/remove

Description: remove a condition with id

```
{
    "id": "12345",
    "notification": {"state": "normal",
    		   	      "message": "do something"
    		   	      "method": ["visual", "sound"] }
}
```

Full delta Format message:

```
{"context": "vessels.self","updates": [{"values": [{"path": "timer.condition.remove","value": {"id": "12345", "notification": {"state": "normal","message": "logbook entry","method": ["sound"] }}}]}]}
```

This message will remove a condition if it got previous set under the given id. If a `notification` value exists a notification message will get send to the system.