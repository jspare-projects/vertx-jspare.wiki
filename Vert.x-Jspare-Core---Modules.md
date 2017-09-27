_Modularazing, the program in your hands_

The modules are the building blocks of an injector, which is Jspare environment builder. First we create the injector, and then we can use that to build one Service or do any environment setup. The modules lifecycle are made to be used with CDI and Actor-Like model of Vert.x, so it’s possible write modularized components and share with any actor.

A basic structure needed to create one Module is a inheritance from ´Injectable´ interface, one Verticle that extends this interface can use Modules in your loading lifecycle. The `JspareVerticle` already implements this interface and support all modules initialization. Let's see:

TBD  
