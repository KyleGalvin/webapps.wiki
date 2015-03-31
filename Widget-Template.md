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