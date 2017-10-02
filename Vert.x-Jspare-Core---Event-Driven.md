_Dynamic and declarative event driven_

Now we will understand how to optimize the use of some important vertx features, the EventBus.

The event bus is the nervous system of Vert.x.

There is a single event bus instance for every Vert.x instance and it is obtained using the method eventBus.

The event bus allows different parts of your application to communicate with each other irrespective of what language they are written in, and whether they’re in the same Vert.x instance, or in a different Vert.x instance.

Access official documentation for more details:


With vertx-jspare you can create controllers for the eventbus, just annotate a class with the annotation @EventBusController or add directly class to EventBusBuilder (See, builders section of this docs).

What really matters to the control classes, are the methods of addressing, the consumers.

Using only vertx you can access the eventBus and create consumers. 

```java

EventBus eb = vertx.eventBus();
eb.consumer("address", event -> {

});
```

Within a control class, just note the method with @Consumer so that it is registered in the eventbus as an event consumer

```java
@EventBusController
public class Hello {

 @Consumer("address")
 public void helloWorld(Message<String> event) {
   log.debug("Event driven says Hello {}", event.body());
   event.reply("Hello " + event.body());
 }
}

// Sender

vertx.eventBus().send("hello", "world");

// Output on helloWorld method
// --> Hello world
```
