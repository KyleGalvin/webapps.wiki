The server has an integrated [publish / subscribe](https://github.com/darkdigitaldream/webapps/blob/master/publishSubscribe.js) mechanism built in, where entities can sign up to be notified of changes to the data model, as well as to receive notifications from any server-side dispatcher plugins.

This tool is built on top of a client/server [websocket connection](https://github.com/darkdigitaldream/webapps/wiki/Client-Server-Websocket-Transport), and allows client-side widgets to sign up to arbitrary events launched by other widgets, server modules, or data model changes.

The initial use-case for the publish/subscribe mechanism is real-time data model updates for clients. For instance, if one client uploads a new asset to the server, all clients that are listening for asset changes will be immediately notified with minimal delay. This same mechanism can be utilized for many other circumstances, such as real-time user status updates, instant messaging, and many others.

The subscription method has a hierarchical channel structure organized as an array. Subscribing to a node containing sub-nodes will allow you to receive messages for all subnodes with a single subscription.

As a matter of convention, there are several channels associated with specific data within the system.

```javascript
[] // the root channel; subscribing to this will allow you to receive all messages
['users','userA'] // the channel containing data specific to the user 'userA'
['model','Tracks'] // the channel containing any changes to the 'Tracks' table in the DB schema
['log'] // this channel contains all server side console.log() data for debugging
```