With the router builder we said that it is possible to use classes as routes. The route mapping will help to you do it. Make your route class extend the APIHandler class to inherit methods and behavior that will aid in the handling of your routes. Note: APIHandler is not required, but we suggest using it to make it easier to manipulate routes.

```java
class SampleRoute {
  
  Vertx vertx;
  
  public Router router(){
     
    Router router = Router.router(vertx);
    router.route().get().patch("/hello").handler(ctx -> {
    
       ctx.setStatusCode(200).end('hello world');
    });
    
    route.route().post().patch("/post").handler(this::post);
  }
  
  private post(Routing ctx){
  
   // handler request buffer and retrieve json object
   ctx.handler(buffer -> {
   
     ctx.setStatusCode(200).end(buffer);
   });
  }
}
```

```java
class SampleRoute extends APIHandler {

 @Get('/hello')
 @Handler
 public void hello(){
 
   success("hello world");
 }
 
 @Post('/post')
 @Handler
 public void post(JsonObject body){
 
   success(body);
 }
}
```

Let's see how to map the routes.

#### Methods and Patchs

By default a route will match all HTTP methods.

If you want a route to only match for a specific HTTP method you can use method annotation.

* @All
* @Connect
* @Delete
* @Get
* @Head
* @Options
* @Other
* @Path
* @Post
* @Put
* @Trace

All method annotations support the patch as value.

```java

@Get("/users")
public void handler(){
}

@Get("/users/:id")
public void handleById(@Parameter("id") Integer id){
}
```
  
#### Sub Router
  
Map sub routes by annotating the main route class.

```java
@SubRouter("/accounts")
class AccountRoute extend APIHandler {

 @Get
 @Handler
 public void list(){
 }
 
 @Post
 @Handler
 public void save(JsonObject account){
 }
 
 @Get("/:id")
 @Handler
 public void findById(@Parameter("id") Long id){
 }
 
 @Put("/:id")
 @Handler
 public void merge(@Parameter("id") Long id, JsonObject account){
 }
}
```

The output of this sample will this routes:

  * GET /accounts
  * POST /accounts
  * GET /accounts/:id
  * PUT /accounts/:id
  
#### Handlers

Sometimes, you might have to do something in a handler that might block the event loop for some time, e.g. call a legacy blocking API or do some intensive calculation. You can’t do that in a normal handler, so we provide the ability to set blocking handlers on a route.

This is an excerpt from the original documentation, and we make it our own. It is extremely important to handle our routes correctly, for this we use the different types of handlers.

* Handler, to handle normal flows
* BlockingHandler, to handle some block code
* FailureHandler, to handle some route failure
* SockJsHandler, exclusive for sockJs handler (We'll talk about it, too.)

```java
class SimpleRoute {

 @Handler
 public void simpleHandler(){
 }
 @BlockingHandler
 public void blockingHandler(){
 }
 @FailureHandler
 public void blockingHandler(){
 }
}
```

It's similar
```java

router.route().handler(ctx -> ...)
router.route().blockingHandler(ctx -> ...)
router.route().failureHandler(ctx -> ...)

```

#### Content-Type

And you can also match on the top level type.

```java
 @Produces("text/plain")
 @Handler
 public void foo(){
  success("hello world");
 }
 
 // Handle only rotues that will be provided with content type text/plain
 @Consumes("text/plain")
 @Handler
 public void foo(String content){
  success(content);
 }
```

#### Handling request paramaters

It’s possible to match paths using placeholders for parameters which are then available in the request params.

Here’s an example

```java
 @Get("/some-path/:name/:id")
 @Handler
 public void foo(@Paramter("name") String name, @Paramter("id") Long id){
 }
 
 @Post("/some-path")
 @Handler
 public void foo(JsonObject content){
 }
 
 // Handle dataObject since this, are one dataObject or available to be parsed by Json api of vertx.
 @Post("/some-path")
 @Handler
 public void foo(@Model Account account){
 }
```
#### Auth and Authorities

In the route builder it is possible to define an authentication handler for the routes.

```java
Router router = RouterBuilder
	.authHandler(() -> BasicAuthHandler.create(SomeAuthProvider.create()))
	.addClass(SampleAuthRoute.class)
	.build();
```

Now, your route can be protected by auth handler.

```java 
class SampleAuthRoute extends APIHandler {

 @Auth
 @Get("/products/:id")
 @Handler
 void findById(@Parameter("id") String id){
 }
}
```

It is also possible to protect with authorities, just add to the @Auth annotation value.

```java 
class SampleAuthRoute extends APIHandler {

 @Auth("products:find")
 @Get("/products/:id")
 @Handler
 void findById(@Parameter("id") String id){
 }
}
```

#### SockjsHandler

Vert.x provides an out of the box handler called SockJSHandler for using SockJS in your Vert.x-Web applications. In the original you should create one handler per SockJS application using SockJSHandler.create. You can also specify configuration options when creating the instance.

With vertx-jspare:

```java 
@SockJsHandler("/socks/*")
public void helloSocks(SockJSSocket event, Buffer buffer) {
  event.write(Buffer.buffer("Hello socks: " + buffer.toString()));
}
```
In the next section we will give you several examples of how to use vertx-jspare, they will be guides to build applications joining the best of both worlds. Enjoy with vertx-jspare.