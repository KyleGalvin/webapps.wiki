The publish/subscribe message bus needs access to the list of active connections in order to route messages to their destinations.

The client socket and server sockets only deal with message transportation and routing. They hand off packet bodies to their respective dispatchers, who are responsible for interpreting and acting on messages. The end result is a transparent link between the client side widgets (via the widgets socket.write() and this.handleMessage() methods) and the central server's command dispatcher.

The socket structure on the [client](https://github.com/darkdigitaldream/webapps/blob/master/public/socket.js) and [server]() will also have a list of active connections, which will be important to any of the routing classes