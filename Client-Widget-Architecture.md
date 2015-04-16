The client architecture is based on a series of nested modular widgets.

One of the architectural goals of the widgets are to use a combination of dependency inversion and internally-supplied defaults to allow widget composability while removing the need for explicitly defining each dependency by using sane defaults. Hopefully this simplifies the amount of work delegated to the [composition root](http://blog.ploeh.dk/2011/07/28/CompositionRoot/).

Another goal this widget architecture sets out to achieve is allowing intercommunication of widgets to be a breeze. This is made possible with a widget registry which uniquely identifies each widget, and a socket 'loopback interface' which allows widgets to message each other as if they were network-enabled without the latency involved in an over-the-network communication.

The above two architectural goals make necessary a certain amount of boilerplate widget code. This can be reduced by having a parent widget class which moves all of this behind the scenes. New widgets naturally inherit from this class.

Finally, as the number of widgets grow and the interdependency of features increases. To ensure the software remains operational, a transactional test suite will need to be bundled and maintained.


![client class diagram](https://github.com/darkdigitaldream/webapps/blob/master/docs/ClientClassDiagram.png)