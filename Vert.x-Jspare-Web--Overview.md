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
