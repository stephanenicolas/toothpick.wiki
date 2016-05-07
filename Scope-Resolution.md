
## Scope resolution

Scope resolution is one of the most important part of ToothPick. It's intuitive in some extent, but not so easy to deal with at the beginning (we have [experienced it so much !](https://github.com/stephanenicolas/toothpick/pull/48)). 

**When, in a scope `s` we scope a binding `IFoo` --> `Foo`, we are setting up the possibility of creating instances of `Foo` in the scope `s` : all dependencies of `Foo`, included their transitive dependencies, must exist into `s` and the scope above it. `Foo` can never ever use any dependency that would belong to a children scope.**

Which can also be reworded as : 

**The core idea is that scopes are always bubbled up when resolving an injection, and looking up for a binding. Toothpick never goes down the scope tree.**

At runtime, when ToothPick will create the injection graph to create an instance of a class and its dependencies, Toothpick will crash if a dependency of this class belongs to a children scope.

Here is an example : 
```
//Example of scopes during the life of an Android application
     application scope = @Singleton
       /       
      /        
activity scope = @ActivitySingleton        
```

Let's define : 
```
class Foo {@Inject Scope scope}
@Singleton class FooSingleton {@Inject Foo}
@Singleton class FooSingleton2 {@Inject FooSingleton}
@Singleton class FooSingletonError {@Inject FooActivitySingleton}
@ActivityScope class FooActivitySingleton {@Inject Foo}
@ActivityScope class FooActivitySingleton2 {@Inject FooActivitySingleton}
@ActivityScope class FooActivitySingleton3 {@Inject FooSingleton; @Inject Foo; }
```

* class `Foo` is not bound to a scope (un-scoped). It can be used in any scope. `ToothPick.inject(foo, s)` will always return `foo.scope = s`.
* `FooSingleton` can use an un-scoped dependency such as `Foo`. `ToothPick.inject(fooSingleton, s)` will always return `fooSingleton.foo.scope = application scope`.
* `FooSingleton2` can use a dependency in its own scope.
* `FooActivitySingleton` can use an un-scoped dependency such as `Foo`. `ToothPick.inject(fooActivitySingleton, s)` will always return `fooActivitySingleton.foo.scope = activity scope`.
* `FooActivitySingleton2` can use a dependency in its own scope.
* `FooActivitySingleton3` can use a dependency in any parent scope of its own scope. `ToothPick.inject(fooActivitySingleton, s)` will always return `fooActivitySingleton3.foo.scope = activity scope` but also `fooActivitySingleton3.fooSingleton.scope = application scope`

Indeed, there are 2 DAGs in Toothpick : 
* the injection dependency relation between classes is oriented (a class `Foo` uses an injected instance of class `Bar` = `class Foo {@Inject Bar}`);
* the parent relation between scopes is oriented (an activity scope uses the parent application scope).
