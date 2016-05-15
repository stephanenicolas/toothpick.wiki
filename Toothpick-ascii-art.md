Toothpick wiki uses ascii art a lot to represent the scope tree.

This page summarizes the ascii art language we have developed. We suggest developers to use it as well for documentation purposes, questions on stack over flow, issues, etc.

```
//a typical Toothpick scope tree during the execution of an Android app.

       application = @Singleton          // a scope by the name 'application', 
          /             |   \            //bound to @Singleton (scope annotation)
         /              |    \  
        /               |     \
 @PresenterSingleton    |      \         //a scope by the name & bound to @PresenterSingleton
          /             |       \
         /              |      Service 2 // a scope by the name 'service 2'
        /            Service 1  
       /            
 Activity 1 : {Module 1, Module 2}       // a scope with 2 modules
    /   \
   /   Fragment 2 : Scope --> (fragment 2)  // a scoped binding of `Scope` to the instance `fragment 2`
  /
Fragment 1 : IFoo --> Foo                  //an unscoped binding of `IFoo` to `Foo`
```

Bindings can be represented graphically too : 
```
//unscoped bindings
bind(IFoo.class).to(Foo.class);  // IFoo --> Foo
bind(IFoo.class).to(new Foo()); //  IFoo --> new Foo or alternative below
bind(IFoo.class).toProvider(FooProvider.class); // IFoo --> P<Foo>
bind(IFoo.class).toProvider(new FooProvider()); // IFoo --> new P<Foo> or alternative below
bind(Foo.class); // Foo --> Foo

//scoped bindings
bind(IFoo.class).to(Foo.class).scope();  // IFoo --> (Foo)
bind(IFoo.class).to(new Foo()); //  IFoo --> (new Foo) or alternative above
bind(IFoo.class).toProvider(FooProvider.class).scope(); // IFoo --> (P<Foo>)
bind(IFoo.class).toProvider(new FooProvider()); // IFoo --> (new P<Foo>) or alternative above
bind(Foo.class).scope(); // Foo --> (Foo)
```