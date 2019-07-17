### Toothpick (alias TP) in a one sentence : 

> ***TP is a scope tree based Dependency Injection (DI) library.***

### TP in a nutshell : 
* [Injections and instance creations take place within scopes.](https://github.com/stephanenicolas/toothpick/wiki/Scopes#scopes-instances-creation-and-injections)
* [If ToothPick creates an instance, it will always inject its dependencies.](https://github.com/stephanenicolas/toothpick/wiki/Scopes#creating-an-instance-within-a-scope)
* [TP always bubbles up the tree of scopes, never down.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Resolution#scope-resolution)
* [A scope contains bindings and scoped singletons.](https://github.com/stephanenicolas/toothpick/wiki/Scopes#toothpick-scopes)
* [Children scopes inherit bindings, they can override them.](https://github.com/stephanenicolas/toothpick/wiki/Modules-&-Bindings#binding-overrides-in-children-scopes)
* [Children scopes can access their parents' bindings & scoped singletons.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Resolution#scope-resolution)
* [Bindings can be either scoped or unscoped.](https://github.com/stephanenicolas/toothpick/wiki/Scoped-&-Unscoped%20Bindings)
* [Scoped binding dependencies are either unscoped or scoped in the scope itself or its parents.](https://github.com/stephanenicolas/toothpick/wiki/Scoped-&-Unscoped%20Bindings#scoped-bindings) <--this one is tough
* [A scope can be bound to a scope annotation.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Annotations)
* [Using a scope annotation is the same as scoping a binding.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Annotations#scope-annotations-and-scoped-bindings)

***Please browse the main pages of the wiki via the sidebar of this page.*** ---->

---
```
//a typical Toothpick scope tree during the execution of an Android app.

       @ApplicationSingleton 
         /              |    \  
        /               |     \
       /                |      \
   @PresenterSingleton  |   Service 2
         /              | 
        /            Service 1  
       /            
Activity 1
    /   \
   /   Fragment 2
  /
Fragment 1
```

One of the goals of the Toothpick development team is to document Toothpick properly. 
This wiki is part of our effort as well as the code comments and javadoc.


