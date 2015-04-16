The client architecture is based on a series of nested modular widgets.

One of the architectural goals of the widgets are to use a combination of dependency inversion and internally-supplied defaults to allow widget composability while removing the need for explicitly defining each dependency by using sane defaults. Hopefully this simplifies the amount of work delegated to the [composition root](http://blog.ploeh.dk/2011/07/28/CompositionRoot/).

![client class diagram](https://github.com/darkdigitaldream/webapps/blob/master/docs/ClientClassDiagram.png)