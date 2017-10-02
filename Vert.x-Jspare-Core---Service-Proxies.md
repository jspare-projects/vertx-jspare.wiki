_Simple way to inject and manipulate the Service Proxy_

That’s the main purpose of service proxies. It lets you expose a service on the event bus, so, any other vert.x component can consume it, as soon as they know the address on which the service is published.

A service is described with a Java interface containing methods following the async pattern. Behind the hood, messages are sent on the event bus to invoke the service and get the response back. But to make it more easy to use for you, it generates a proxy that you can invoke directly (using the API from the service interface).

The jspare-vertx allow that you create the proxies services using the jspare componentization concepts. Simply create your component interface, its implementation then register it.

##### Service register

Originally:

```java
@ProxyGen
@VertxGen
public interface ProductService {

  String ADDRESS = "service.product";
  
  void findProductById(int id, Handler<AsyncResult<JsonObject>> resultHandler);

}
```

Proxy register handler:

```java

ProductService service = new ProductServiceImpl();
// Register the handler
ProxyHelper.registerService(ProductService.class, vertx, service, ProductService.ADDRESS);
```

With vertx-jspare you need only:

```java
@ProxyGen
@VertxGen
@Component // JSpare container annotation to handle you impl without manual instantiation
public interface ProductService {

  String ADDRESS = "service.product";
  
  void findProductById(int id, Handler<AsyncResult<JsonObject>> resultHandler);

}
```

It`s done, the purpose here is to simplify, in our interface we define that a component is a member of the service proxy and will be available to be consumed.

##### Consuming

Originally:

```java
ProductService service = ProxyHelper.createProxy(ProductService.class, vertx, ProductService.ADDRESS);
```

With container injetio:

```java
@VertxProxyInject(ProductService.ADDRESS)
private ProductService service;
```

Using vertx-jspare, VertxProxyInject will inject the proxy service for you.

**Note**: No vertix feature is overwritten with the displayed functions or calls. The expected behavior is the native one by the framework, and there is no impact on the merge of the methodologies.