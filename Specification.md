# Overview

The main idea of the `blackbox` project is to have something like a blackbox in the airplane. The goal is to log all significant events and display it like a paper logbook (not from the design point of view but from the principle point of view). However, not all events such as `reefing the sail` can be added automatically. This event has to be added "manually" and decorated with further information from the system like the `current time`, `location`, etc. If for example no internet connection is currently available and or the local `signalK server` isn't working the data e.g. reefing the sail should be stored locally on the client and synced when the connection and or server are back online.

# Actors

In the system there are two categories of actors which communicate with one another:
* **[Server](#Server)**
* **[Client](#Client)**

<p align="center">
  <img src="images/actors.png"/>
</p>

## Server
One server is located on the ship on a Raspberry Pi and another at a remote location in the cloud (Google Cloud). As of this writing, the following two servers that come into question (both supporting the SignalK format) are: [Artemis server](https://github.com/blackbox-dev/artemis-server) or [SignalK server node](https://github.com/SignalK/signalk-server-node). As the storage mechanism, the `influxDB` will be used. Due to the fact that influxDB uses a timestamp as part of its Primary Key, merging between both servers could be done elegantly.

#### Synchronisation

* **Online:**
Both servers sync their data starting by a time stamp of the last syncronisation save point. 

* **Offline:**
A message queue will be stored in case of going offline. When a connection is restored, the data will be synced with its counterpart. 

#### When to write logbook entry
A specified time-interval will be determined (e.g. every 30m or 1h) where the server will automatically create a database entry, firstly retrieving relevant information from the `vessels` database, and secondly persisting the important information to the `logbook` database. Some messages triggered by the system will also automatically create entries in the logbook database. In addition, all SignalK messages are stored in a file so that a backup of the system exists and also to be independent of a database. If the database is changed, all messages can simply be read in again and the system is in the same state again.

## Client
The logbook client will serve as an interface between user and server. The user can trigger events such as `Engine On`, `MOB`, `FIRE`, etc. which will be sent to the server which then takes care of persisting the data. The client can also retrieve the logbook entries from the server to be displayed to the user. 

#### Synchronisation

* **Online:**
    * When both client and the server on the ship are online, the client will propagate the made changes immediately.
    * When the client and only the remote server are online, the client will propagate the made changes immediately but to the remote server.
    * When both servers are offline, made changes will have to be cached on the client-side and propagated as soon as one of the servers return online. See both cases above.
* **Offline:**
    * When the client is offline, made changes will also have to be cached on the client side. As soon as the client is online again. One of the three cases above apply. 


#### User Interface / User Experience

<p align="center">
  <img src="images/logbook_mock.png"/>
</p>

The above image is a very simple mockup of how the logbook could look. The logbook shows the occurrence of events in descending order. An automatic entry will be made by the server every (in this case hour) and manual entries can be made (via the '+' button) by the user at any given time.


<p align="center">
  <img src="images/event_reefing_mock.png"/>
</p>

The above image is an excerpt of how the user can enter a 'Reefing' event. As one can see, the user only has the ability to enter the reef number. However, the gps position, wind speed/direction, etc. are also important. These will be automatically added by the server.

#### Offline first
An important aspect is to provide the end users with a consistent user experience when internet connectivity is slow or non-existent.

To build an offline first approach, a known technology such as [GraphQL](https://graphql.org/) ([Apollo](https://www.apollographql.com/) as client) together with caching of the queried information will be used. To provide a consistent user experience ( data for e.g. the last three weeks) will be stored locally on the end user's device, so that the he/she can still look at and edit his last entries.

# Record information

The following list of information will be recorded in the logbook table:

| | Time | GPS | SoG | StW | Bearing | Depth | Air pressure | Wind direction/speed | Temperature | 
| :-- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |  :---: |
| Grounding | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Reefing | ✅ | ✅ | (✅) | (✅) |  (✅) | (✅) | ✅ | ✅ | ✅ |
| Anchoring | ✅ | ✅ | ❌ | (✅) | ❌ | ✅ | ✅ | ✅ | ✅ |
| Docking | ✅ | ✅ | ❌ | (✅) | ❌ | ✅ | ✅ | ✅ | ✅ |
| Departing (ship) | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Arriving (crew) | ✅ | ✅ | ❌ | (✅) | ❌ | ✅ | ✅ | ✅ | ✅ |
| MoB | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Fire | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Sinking | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Abandon ship | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Crew safety | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Health issues | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Equipment malfunctions/breakage | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Taking on fuel/water/provisions | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |
| Fuel consumption | ✅ | ✅ | ✅ | ✅ |  ✅ | ✅ | ✅ | ✅ | ✅ |

For recurring logging all data above is used.

# Synchronization conflicts
~~In the case that two users edit the same entry at the same time and propagate their changes to the server, the server will choose the entry with the 'newer' timestamp. The other entry will be stored in a 'conflict' file for further review by the user(s). Only the changes made to the 'edited' field by the users could be different and cause conflicts.~~

