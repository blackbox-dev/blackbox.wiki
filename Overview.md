We are a group of four master students (software development) and in a team project we dedicate ourselves to a logbook based on SignalK. The logbook will be open source, should meet the legal requirements for a (paper) logbook and should be automated as far as possible. An example of this would be the recording of an anchor manoeuvre in which only the manoeuvre itself has to be specified, metadata such as location, time, air pressure (i.e. everything available on the BUS system) are linked to the manoeuvre and stored.

All this can be done in a progressive web app, if there is still time, Smartwatches can be used in addition. Compatible devices on the ship can access the logbook and enter data. The devices must be synchronized via the local SignalK server on the ship if the data changes.

In addition, there will be a SignalK server, which is decentralized in the Internet and via which one has permanent access to the last synchronized state of the logbook. If you are not in the vicinity of the local signalK server on the ship, entries can also be made via the remote or offline.

We are just starting to integrate a CouchDB into the Artemis server because this database has its advantage in synchronization. Then we want to integrate PouchDB into the client to support an offline mode and start to implement the react components.

If you have any ideas we would be very interested in your feedback. Much of what we have in mind already exists with SignalK but this application especially with the offline mode and the remote server doesn't exist or did we overlook something? Thanks in advance :slightly_smiling_face: .
