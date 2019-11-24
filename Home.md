If you were already using TP 2, please have a look at our [Migration guide](https://github.com/stephanenicolas/toothpick/wiki/TP-2----TP-3:-Migration-Guide) to start using TP 3.

### Toothpick (alias TP) in a one sentence : 

> ***TP is a scope tree based Dependency Injection (DI) library.***

### TP in a nutshell : 
* [What is a scope?](https://github.com/stephanenicolas/toothpick/wiki/Scopes#what-is-a-scope)
* [Injections and instance creations take place within scopes.](https://github.com/stephanenicolas/toothpick/wiki/Scopes#scopes-instances-creation-and-injections)
* [If ToothPick creates an instance, it will inject its dependencies.](https://github.com/stephanenicolas/toothpick/wiki/Scopes#creating-an-instance-within-a-scope)
* [TP always bubbles up the tree of scopes, never down.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Resolution#scope-resolution)
* [A scope contains bindings and singletons.](https://github.com/stephanenicolas/toothpick/wiki/Scopes#toothpick-scopes)
* [Children scopes inherit bindings, they can override them.](https://github.com/stephanenicolas/toothpick/wiki/Modules-&-Bindings#binding-overrides-in-children-scopes)
* [Children scopes can access their parents' bindings & singletons.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Resolution#scope-resolution)
* [A scope can be bound to a scope annotation.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Annotations)
* [Using a scope annotation is the same as scoping a binding.](https://github.com/stephanenicolas/toothpick/wiki/Scope-Annotations#scope-annotations-and-scoped-bindings)

***Please browse the main pages of the wiki via the sidebar of this page.*** ---->

---
```
//a typical Toothpick scope tree during the execution of an Android app.

           @ApplicationScope 
             /          |    \  
            /           |     \
           /            |      \
   @ViewModelScope      |   Service 2
         /              | 
        /            Service 1  
       /            
 @Activity1Scope
      /
     /
Activity 1
   /   \
  /   Fragment 2
 /
Fragment 1
```

One of the goals of the Toothpick development team is to document Toothpick properly. 
This wiki is part of our effort as well as the code comments and javadoc.


