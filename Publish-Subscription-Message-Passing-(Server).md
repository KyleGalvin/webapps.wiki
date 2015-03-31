The server has an integrated publish / subscribe mechanism built in, where entities can sign up to be notified of changes to the data model, as well as to receive notifications from any server-side dispatcher plugins.

This tool is built on top of a client/server [websocket connection](https://github.com/darkdigitaldream/webapps/wiki/Client-Server-Websocket-Transport), and allows client-side widgets to sign up to arbitrary events launched by other widgets, server modules, or data model changes.

The initial use-case for the publish/subscribe mechanism is real-time data model updates for clients. For instance, if one client uploads a new asset to the server, all clients that are listening for asset changes will be immediately notified with minimal delay.