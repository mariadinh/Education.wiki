Source: http://www.dofactory.com/net/observer-design-pattern.

Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

![](https://raw.githubusercontent.com/mariadinh/Education/master/CSharp_Observer_Pattern/observer.gif)
===========================================================
## The classes and objects participating in this pattern are:

### Subject  
Knows its observers. Any number of Observer objects may observe a subject
provides an interface for attaching and detaching Observer objects.
### ConcreteSubject  
Stores state of interest to ConcreteObserver
sends a notification to its observers when its state changes
### Observer 
Defines an updating interface for objects that should be notified of changes in a subject.
### ConcreteObserver 
Maintains a reference to a ConcreteSubject object
stores state that should stay consistent with the subject's
implements the Observer updating interface to keep its state consistent with the subject's