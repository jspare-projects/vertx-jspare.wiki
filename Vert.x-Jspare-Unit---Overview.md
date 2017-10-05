The Vertx Unit is designed for writing asynchronous unit tests with a polyglot API and running these tests in the JVM. Vertx Unit Api borrows from existing test frameworks like JUnit or QUnit and follows the Vert.x practices.

## Get Started with vertx-jspare-unit

Follow the required dependencies for start with vertx-jspare-unit

### Maven

```xml
<dependency>
  <groupId>org.jspare.vertx</groupId>
  <artifactId>vertx-jspare-unit</artifactId>
  <version>${vertxJspare.version}</version>
</dependency>
```

### Gradle

```groovy
dependencies {
    compile "org.jspare.vertx:vertx-jspare-unit:$vertxJspare"
}
```

With Vert.x Jspare Unit we extends all behaviours from original api and provide complete access to jspare container. Instead of ´VertxUnitRunner´ use ´VertxJspareUnitRunner´ and Jspare container will be available.

´´´java
@RunWith(VertxJspareUnitRunner.class)
public class SampleTest {
}
´´´ 

Jspare Vert.x unit can be used in different ways and run anywhere your code runs, it is just a matter of reporting the results the right way, follow the original examples of vert.x unit.