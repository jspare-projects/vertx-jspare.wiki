The vertx-jspare-web was made to increase your experience in writing web applications, microservices etc...

## Get Started with vertx-jspare-web

Follow the required dependencies for start with vertx-jspare

### Maven

```xml
<dependency>
  <groupId>org.jspare.vertx</groupId>
  <artifactId>vertx-jspare-web</artifactId>
  <version>${vertxJspare.version}</version>
</dependency>
```

### Gradle

```groovy
dependencies {
    compile "org.jspare.vertx:vertx-jspare-web:$vertxJspare"
}
```

## Fluent builders with classpath scanner

### HttpServer builder
  
From original vertx documentation: Vert.x-Web uses and exposes the API from Vert.x core, so it’s well worth getting familiar with the basic concepts of writing HTTP servers using Vert.x core, if you’re not already.

The HttpServerBuilder is a simple helper class to handle HttpServer.
  
```java
HttpServer httpServer = HttpServerBuilder.create(vertx).router(router).build();
httpServer.listen(8000, result -> {

	log.debug("HttpServer listening at port {}", result.result().actualPort());
});
```

### Router builder

From vertx: A Router is one of the core concepts of Vert.x-Web. It’s an object which maintains zero or more Routes .

A router takes an HTTP request and finds the first matching route for that request, and passes the request to that route.

The route can have a handler associated with it, which then receives the request. You then do something with the request, and then, either end it or pass it to the next matching handler.

We understand that the Router is the basis for the mapping of an api within vertx. With the RouterBuilder, vertx-jspare-web supports more standardized mapping and as intuitive as the original router.

```java
Router router = RouterBuilder.create(vertx)
	// Scan classpath for Router classes, 
	// These classes are defined by the mapping annotations that we'll see soon ...
	.scanClasspath(true) 

	// Add one classe manually
	.addClass(SampleRoute.class) /
	
	// Add one handler implementation
	.addHandler(CookieHandler.create()) 
	.addHandler(SessionHandler.create(LocalSessionStore.create(vertx)))
	
	// Map one route with RouteBuilder FunctionalInterface, map one route similar to original	
	.route(r -> 
		r.path("/webapp/*").handler(StaticHandler.create("webapp"))
	).build();
```

Joining the two builders have:

```java

class ApiVerticle extends AbstractVerticle {

 public void start(){
 	
	Router router = RouterBuilder
		.create(vertx).route(r -> r.path("/hello").handler(ctx -> ctx.end('hello world')))
		.build();
	
	HttpServer httpServer = HttpServerBuilder.create(vertx).router(router).build();
	httpServer.listen(8000, result -> {
		log.debug("HttpServer listening at port {}", result.result().actualPort());
	});
 }
}
```

Vooala, your httpserver is running.