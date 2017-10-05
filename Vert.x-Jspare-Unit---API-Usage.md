With Vert.x Jspare Unit we extends all behaviours from original api and provide complete access to jspare container. Instead of ´VertxUnitRunner´ use ´VertxJspareUnitRunner´ and Jspare container will be available.

```java
@RunWith(VertxJspareUnitRunner.class)
public class SampleTest {
}
```

Jspare Vert.x unit can be used in different ways and run anywhere your code runs, it is just a matter of reporting the results the right way, follow the original examples of vert.x unit.