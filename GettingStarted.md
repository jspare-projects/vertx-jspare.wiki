_How to start doing dependency injection with Guice._
### Getting Started
With dependency injection, objects accept dependencies in their constructors. To construct an object, you first build its dependencies. But to build each dependency, you need _its_ dependencies, and so on. So when you build an object, you really need to build an *object graph*. 

###Dependencies###
Follow the required dependencies for start:

```xml
<parent>
  <groupId>org.jspare</groupId>
  <artifactId>jspare-core</artifactId>
  <version>${jspare.version}</version>
</parent>
```

For gradle:

```
sourceCompatibility = 1.8
targetCompatibility = 1.8

dependencies {
    compile "org.jspare:jspare-core:${jspare.version}"
}
```

For `kotlin` can be used normally this dependency.