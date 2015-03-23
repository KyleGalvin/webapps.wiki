As soon as the client connects to the server, the server responds by transmitting the client application. This involves supplying the client with a [minimal html file](https://github.com/darkdigitaldream/webapps/blob/master/views/index.ejs) which links css content, sets up a websocket, and initializes the [client main application](https://github.com/darkdigitaldream/webapps/blob/master/public/client.js). 

When the client connects with the server, the server will respond with the clients unique session id, which should be used in [packet headers](https://github.com/darkdigitaldream/webapps/wiki/Client-Server-Messaging) as a destination identifier.

This finishes up the websocket connection, and once complete it will launch the primary application widget.