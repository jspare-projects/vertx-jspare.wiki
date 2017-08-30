_How to start wieh Vert.x Jspare_
### Getting Started

### Dependencies
Follow the required dependencies for start:

```xml
<parent>
  <groupId>org.jspare.vertx</groupId>
  <artifactId>vertx-jspare</artifactId>
  <version>${vertx-jspare.version}</version>
</parent>
```

For gradle:

```
sourceCompatibility = 1.8
targetCompatibility = 1.8

dependencies {
    compile "org.jspare.org:vertx-jspare:${vertx-jspare.version}"
}
```

For `kotlin` can be used normally this dependency.