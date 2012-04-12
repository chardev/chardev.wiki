# Subject and Observer Impl

Chardev uses the Observer Pattern to decouple JS Logic from JS/HTML UI. The Pattern is implemented in the classes `GenericObserver`, `GenericSubject` and `GenericEvent` in the package `js/events`.

## Usage

The first step is to create an observable subject, that is done by instantiating `GenericSubject`.  

```
var subject = new GenericSubject();
```

Events that may be observed have to be registered with the subject. This is done calling the `registerEvent` Method, where the first argument is the name of the event and the second is a list of named parameters.

```
subject.registerEvent("event_name",[ "arg1", "arg2", "arg3"])
```

An event is fired using the `fire` Method where the first argument is the event to fire and the second an object containing the named parameters and their values.

```
subject.fire("event_name",{"arg1": true, "arg2": 42, "arg3": "Hello World!" })
```

To observe an Subject, an instance of `GenericObserver` has to be created and registered with the subject. The constructor is called upon a list of events, that the observer may observer, and a handler, that is called whenever such an event occurs. It is important that the subject of the observer supports all listed events, else an exception is thrown.

```
var observer = new GenericObserver(["event_name"], handler);  
subject.addObserver(observer);  
```

The handler is an instance of Handler, found in `js/common`. A handler is a scoped function. The function is called whenever an observed event occurs, as argument it receives an instance of `GenericEvent` that contains the named parameters defined when registering the event with the subject. A observer may listen to several events of multiple subjects, to identify an event the `is` Method of `GenericEvent` is called, the subject, firing the event, is stored in the 

```
var handler = new Handler(function(e) {  
    if( e.subject == subject ) {  
        if( e.is("event_name") ) {  
            var arg1 = e.get("arg1");  
            var arg2 = e.get("arg2");  
            var arg3 = e.get("arg3");  
        }  
    }  
}, window )  
```

The `get` Method of `GenericEvent` ensures that the named parameter is actually registered with the subject, e.g. `e.get("foo")` would cause an exception to be thrown.

## Chaining events

It is possible to propagate events fired by a subject A using an subject B. The event has to be registered for both subjects.

```
var a = new GenericSubject(), b = new GenericSubject();  
a.registerEvent("propagate_me",["arg1"]);  
b.registerEvent("propagate_me",["arg1"]);  
a.registerPropagator("propagate_me", b);
```

## Links
https://github.com/chardev/chardev-9/blob/master/js/events/GenericEvent.js  
https://github.com/chardev/chardev-9/blob/master/js/events/GenericObserver.js  
https://github.com/chardev/chardev-9/blob/master/js/events/GenericSubject.js  
https://github.com/chardev/chardev-9/blob/master/js/common/Handler.js  