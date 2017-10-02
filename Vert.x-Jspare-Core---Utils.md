_Utils, is utils. Deer!_

## Verticle initializer

To create a verticle using the jspare container internally, use the VerticleInitializer, it takes care of making a call processing the control inversion using the jspare lifecycle.

```java
// Some verticle class
Verticle verticle = VerticleInitializer.initialize(MyVerticleClass.class);

// SOme verticle classname
Verticle verticle = VerticleInitializer.initialize("mypackage.MyVerticleClass");
```

## Future helpers

In some cases you will need to sequence futures, use the FutureSupplier class for this.

```java
Future<String> future = FutureSupplier.supply(() -> {

 return "future string";
});
```