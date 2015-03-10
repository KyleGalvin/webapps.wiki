

```javascript
myPacket={
	data:{
		command:"myServerSideMethod",
		args:["myServerSideMethodArg1","myServerSideMethodArg2"],
		header:{
			id:0,//myCallingWidgetUniqueID
			widgetID:0,//not sure what the difference between this and the above ID are...
			session:"local",//if local, route to local widget rather than server
			widgetName:"myCallingWidgetName",//widgetNames are not unique, rather they loosely correspond to a widget type
		}
	}
}
dispatcher.call(data.command,0,data.args,data.header)
```