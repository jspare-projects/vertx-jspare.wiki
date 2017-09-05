_Where it all begins_

### The Vert.x Jspare Core

We need start from somewhere, how's the core? We can say that the project is a set of extensions and utilities to improve our day to day with vert.x. Understand that I am not saying that vert.x is a bad tool, quite the opposite otherwise we would not be here. Now we can think how to improve our experience.

Just somethings that we will found here in the sequence:

* Customized Launcher
  * VerxtJspareLauncher extending io.vertx.core.Launcher
  * Boostrap runner for start programatically with cluster support
* Fluent builders with classpath scanner
  * Vertx instance builder
  * Event-bus builder
* CDI with JSpare Environemnt
  * Custom CDI injector to work with vert.
  * Service Proxy support
  * Verticle initializer with CDI support
* Utils
  * Future helpers
  * JsobObjectParser

Summarizing, some features are integrated on toolkit and we will study this. The first and one of more important elements from Jspare Vert.x is [[CDI|Vert.x Jspare Core - CDI]] - The thinks happen's here. Enjoy.
