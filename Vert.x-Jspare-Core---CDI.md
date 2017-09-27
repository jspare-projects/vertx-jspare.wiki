_Dependency Injection is for us too!_

The Vert.x Jspare implements complete JSR-330 injector. With dependency injection, objects accept dependencies in their constructors. To construct an object, you first build its dependencies. But to build each dependency, you need its dependencies, and so on. So when you build an object, you really need to build an application context.
To support dependency injection the framework has some triggers for start one injection, the first and more important it is `JspareVerticle` one extension of [AbstractVerticle](http://vertx.io/docs/vertx-core/java/#_writing_verticles) that allow to you create your actor-like with Jspare container. Let's see:

```java

import org.jspare.vertx.JspareVerticle;
import javax.annotation.Inject;
import javax.annotation.Resource;

class MyApp extends JspareVerticle{

    @Inject 
    private SomeResource someResource;

    @Override
    public void start(){
        someResource.bar();
    }
}

@Resource
class Foo {

    void bar(){
        System.out.println("something");
    }
}

```

Another interesting feature it is a hability to register some interface in container and retrieve your instance after this. Any service interface can be registered and injected. See [Modules page](./Vert.x-Jspare-Core---Modules) to see like do this.

**NOTE**:: JSR-330 places additional constraints on injection points. Fields must be non-final. Optional injection is not supported. Methods must be non-abstract and not have type parameters of their own. Additionally, method overriding differs in a key way: If a class being injected overrides a method where the superclass' method was annotated with `javax.inject.Inject`, but the subclass method is not annotated, then the method will not be injected.