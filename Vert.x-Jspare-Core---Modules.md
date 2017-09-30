_Modularazing, the program in your hands_

The modules are the building blocks of an injector, which is Jspare environment builder. First we create the injector, and then we can use that to build one Service or do any environment setup. The modules lifecycle are made to be used with CDI and Actor-Like model of Vert.x, so it’s possible write modularized components and share with any actor.

A basic structure needed to create one Module is a inheritance from `Injectable` interface, one Verticle that extends this interface can use Modules in your loading lifecycle. The `JspareVerticle` already implements this interface and support all modules initialization. Let's see:

The follow example is explain one simple process of sign-in, it's only for demo purpose. We have one interface responsible to do de sign-in. It's ok, but are we need of one implementation right? Okay, here we'll write our implementation and talk with container to registrate one implementation to this interface:

```java
@Component
public interface SignInService {

    boolean signIn(String username, String password);
}
```

Note that this interface is annotated with `Component` that talk to container see one implementation that follows the simple rule, stay in some package that interface and terminate with Impl sufix. Let's see:

```java
public class SignInServiceImpl implements SignInService {
    @Override
    public boolean signIn(String username, String password){
        return "admin".equals(username) && "admin".equals(password);
    }
}
```
The `SignInServiceImpl` will be used when the container invoke `SignInService` interface.

```java
public class LoginController {

    @Inject
    private SignInService service;
    
    public void doLogin(Handler<AsyncResult> resultHandler){

        boolean result = service.signIn("admin", "admin");
        if(result){
            resultHandler.handle(Future.successedFuture());
        }else{
            resultHandler.handle(Future.fail("Username or Password is incorrect."));
        }
    }
}
```

But if our interface not define your implementation, we can use the modules to this:

```
The `SignInServiceImpl` will be used when the container invoke `SignInService` interface.

```java
public class SignInModule extends AbstractModule {
   
    public void load(){

        bind(SignInService.class).to(SignInServiceImpl.class).registry();
    }
}
```

Now you can access your service by DI. Using the module it's so simple, you will need declare this in `Injectable` component like one `JspareVerticle`

```java
@Modules({
  @Module(SignInModule.class)
})
public class MyApp extends JspareVerticle{
}
```



