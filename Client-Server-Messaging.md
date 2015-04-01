After instantiating a widget using the [widget template](https://github.com/darkdigitaldream/webapps/wiki/Widget-Template) , the widget holds a reference to the [socket singleton](https://github.com/darkdigitaldream/webapps/blob/master/websocket.js) responsible for communication between the client and server. It is easy to build a json packet and use the server.write() method to make a server request.

The server response will use the widgetID in your packet's request.header field to route the response back to the widgets handlemessage() function. (the client session ID is inferred from the client socket object on the way to the server, and as such the widget does not need to specify this manually) Here is a minimal example that calls the server side function "get" with the parameter "tracks". The server receives the json request, and translates it to it's own internal "get('tracks')" call:

```javascript
this.handleMessage = function(message){
	console.log('message response:',message)
}

var request = {}
request.command = "get"
request.header = {widgetID:id}
request.args = ["tracks"]
socket.write(request)
```

The packet header structure is tightly coupled with the networking code located in the [client socket connection](https://github.com/darkdigitaldream/webapps/blob/master/public/socket.js) and the [server socket connection](https://github.com/darkdigitaldream/webapps/blob/master/websocket.js).

The packet structure is implicitly defined. A complete list of it's structure is described below:

```javascript
myPacket={
	data:{
		command:"myServerSideMethod",
		args:["myServerSideMethodArg1","myServerSideMethodArg2"],
		header:{
			id:0,//the socket id of the intended recipients computer (by socket identifier), or 'local' if routing between local widgets
			widgetID:0,//the id of the intended recipient widget
			widgetName:"myCallingWidgetName",//widgetNames are not unique, rather they loosely correspond to a widget type
		}
	}
}
```

It is important to realize that the handleMessages() function are not only triggered as a response to a widget request, but can also be triggered by a server-side update, or another widget making requests. For this reason, the handleMessages() function serves as the widget's public API in the sense that it is the landing point for all external requests. Because of this, it is important to treat incoming information as if it were from an untrusted source until otherwise verified.