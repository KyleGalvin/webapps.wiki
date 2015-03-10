Welcome to the webapps wiki!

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

Once your widget is created, the 'this.view' member can be embedded into any parent widget.