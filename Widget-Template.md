This webapps library is a widget-driven app development framework. Creating a widget is as simple as copying the following widget template, and extending it however you like:

```javascript
define(function(require){
	return function(){
		var id = require("widgetRegistry").register(this,"<AddYourWidgetName>")
		var socket = require("socket")
		this.view = $('<div class="<NameYourWidgetContainer>">')
		this.handleMessage = function(message){
		}
	}
})
```

Line by line, the module is quite simple.
it registers itself using the [widgetRegistry](https://github.com/darkdigitaldream/webapps/wiki/Widget-Registry). This returns a unique ID used by various application components to address and signal the widget.

we require the socket module, allowing us to send information with our [messaging protocol](https://github.com/darkdigitaldream/webapps/wiki/Client-Server-Messaging)

we create a publicly accessible view variable which contains the DOM root of the widget. This is often used by the parent widget to embed child widgets within its own DOM tree.

Finally we create a public messageHandler function which will be called any time another application entity (such as a widget or the server application) wants to communicate with our widget. This is our entry point to receive event handlers, data updates, or signalling to orchestrate higher level behaviors built from simple atomic widgets.

Once your widget is created, the 'this.view' member can be embedded into any parent widget. This allows us to arbitrarily nest widgets within widgets, composing more complex high-level behavior from very simple modules. This can be achieved by require()'ing your widget in the parent widget, and appending the widget view somewhere into the parent view. To nest a widget within another widget, simply require the child from the parent like so:

```javascript
define(function(require){
	return function(){
		var id = require("widgetRegistry").register(this,"<AddYourWidgetName>")
		var socket = require("socket")
		this.view = $('<div class="<NameYourWidgetContainer>">')
		this.handleMessage = function(message){
		}

		var myChildWidget = require("myChildWidgetName")
		var myChild = new myChildWidget()
		this.view.append(myChild.view)
	}
})
```

Widgets can communicate with each other as well as the server using the [Client Server Messaging Protocol](https://github.com/darkdigitaldream/webapps/wiki/Client-Server-Messaging). This protocol can be used to make requests to the [Server Side API](https://github.com/darkdigitaldream/webapps/wiki/Server-Side-API) or to call another widgets handleMessage() function, which serves as the widgets public API