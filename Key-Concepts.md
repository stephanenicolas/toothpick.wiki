## Contents
1. Scope
2. Modules & bindings
3. Factory
4. MemberInjector
5. Registry

## Scope

A scope is one of the most important concept in ToothPick. It is actually important in Dependency Injection at large but Toothpick clearly exposes it to developers.

A scope contains bindings & scoped instances :
* **a binding** : is way to express that a class `Foo` is bound to an implementation `Bar`, which we denote `Foo --> Bar`. It means that writing `@Inject Foo a;` will return a `Bar`. Bindings are valid for the scope where there are defined, and are inherited by children scopes. Children scopes can also override any binding inherited from of a parent. 
* **scoped instances** : a scoped instance is an instance that is reused for all injection of a given class. Scoped instances are "singletons" in their scope, and children scopes. Not all bindings create scoped instances. Binding `Foo.class` to an instance or to a `Provider` instance means that those instances will be recycled every time we inject {@code Foo} from this scope and children scopes. Note that in the case of the provider, the provider itself is recycled, not the instances it produces. 

We will see [below](#Scoped and unscoped bindings), how to define bindings and scoped instances in Toothpick.

### The scope Tree and the `ToothPick` class

In Toothpick, Scopes create a tree (actually a disjoint forest, a.k.a a directed acyclic graph). Each scope can have children scopes. 

```
//Example of scopes during the life of an Android application
     Application Scope
       /         \    \
      /           \    \
Activity Scope     \   Service 2 Scope   
     /              \
    /          Service1 Scope
   /
Fragment Scope
```

Operations on the scope tree (adding / removing children, etc.) should be performed via the `ToothPick` class that wraps these operations. 

Scopes have a name, which can be any object. Here is the code to create the scope tree above.

```java
ToothPick.openScopes(application, activity, fragment);
ToothPick.openScopes(application, service1);
ToothPick.openScopes(application, service2);
``` 

It's intuitive to use the objects having a life cycle as names. When the object starts its life cycle, create a scope `ToothPick.openScope(object)` and when the object dies, close its associated scope `ToothPick.closeScope(object)`.

Opening multiple Scopes is possible, the opened scopes are then the children from each other, in order. This method will return the last open scope.

### Setting up bindings in a scope
Setting up the bindings in a scope is performed via installation of modules in a scope. A module defines a set of  bindings. 

```java
Scope s = ToothPick.openScope(obj);
s.installModules(new Module() {{ 
  bind(IFoo.class).to(new Foo()); 
  bind(IBar.class).to(Bar.class); 
}});
```

This will setup the 2 bindings in the scope `s` of name `obj`:
* `IFoo --> Foo instance` 
* `IBar --> Bar` 

Graphically, we represent this situation by 
```
Scope  : IFoo --> new Foo & IBar --> Bar
```

It means that if we define 

```
class A {
  @Inject IFoo foo1;
  @Inject IFoo foo2;
  @Inject IBar bar1;
  @Inject IBar bar2;
}
```

and we inject it in scope `s` defined above : 

```java
A a = new A();
ToothPick.inject(a, s);
```

then : 
* `a.foo1` will be the instance of `Foo` created in the module above;
* `a.foo2` will be the same instance of `Foo`;
* `a.bar1` and `a.bar2` will be both be instances of `Bar.class`, and will be different from each other.

This is true for any scope that is a children of `s`. Except if the child scope of `s` overrides any binding of `s`.

### Binding overrides in children scopes

By default, scopes use the bindings defined in parent scopes. But they are allowed to override them. Such an override will impact the scope itself and its own children, hiding the binding defined in the parent.

Here is an example : 
```
Scope S0 : IFoo.class --> Foo.class
  \
   \
  Scope S1 : IFoo.class --> Foo2.class
    \  
     \
    Scope S2
```

then if we have a class 

```
class A {
  @Inject IFoo foo;
}
```

Then 

```
ToothPick.inject(a, s0); // => a.foo is an instance of Foo1
ToothPick.inject(a, s1); // => a.foo is an instance of Foo2
ToothPick.inject(a, s2); // => a.foo is an instance of Foo2
```

**Example** As an example, in all scopes `s` of Toothpick, there is always a binding of the `toothpick.Scope` class to `s` (as a singleton of scope `s`). This binding is overridden by all scopes.

```
Scope S0 : Scope.class --> S0
  \
   \
  Scope S1 : Scope.class --> S1
```




This diagram will be analyzed in depth in [#Scope resolution].

### Scoped bindings 

### Scope annotations

Scope annotations are an alternative to bindings. They allow to : 
* create a bindings 
* AND put the bindings in a given scope 
* AND will inform ToothPick that the bound class instance is a singleton of this scope.

Scopes can be associated or bound (same word but not related to binding `Foo` --> `Bar`) to a scope annotation. A scope annotation is an annotation class that is qualified by the `javax.inject.Scope` annotation. 

All classes annotated with a scope annotation will automatically be scoped by Toothpick in the scope that is associated to the scope annotation.

```java
//A scope annotation
@javax.inject.Scope
@Documented
@Retention(RUNTIME)
public @interface ContextSingleton {}
```

to bind a scope to this annotation : 
```java
//Binding a scope to a scope annotation
scope.bindScopeAnnotationClass(ContextSingleton.class);
```

Then, to use the annotation : 
```java
@ContextSingleton
public class Foo {}
```

When the statement `@Inject Foo foo;` is executed in the scope `scope` or its children scopes, it will : 
* create an instance of `Foo` ;
* recycle this instance for every `@Inject Foo` statement.

Working with annotation is equivalent to using bindings and modules. 

The annotation way is more expressive, it is generally useful for more static scopes, that have a constant name (we will come back on this later).

```java
//binding a Foo instance in a scope
scope.installModule( new Module() {{
  bind(Foo.class).to(new Foo());
}});
```

The only difference is that the binding way will lead to the eager creation of the `Foo` instance that is recycled in the scope, whereas the annotation way will create the `Foo` instance lazily, on first injection.

From now on, we will use the following convention in diagrams to say that a scope annotation is bound to a given scope : 
```
Scope S0 = @Singleton //bound to the scope annotation @Singleton
  \
   \
  Scope S1 // not bound to any scope annotation
    \  
     \
    @S2Singleton //a scope bound to the scope annotation @S2Singleton
```

Note that it is possible to bind multiple annotations to a scope and to bind the same scope annotation to multiple scopes. This is the way we can migrate apps that were using the `ContextSingleton` of [RoboGuice](https://github.com/roboguice/roboguice). But this is a bad practice, as it doesn't take advantage of scope resolution. See below. 


### Scope resolution

Scope resolution is one of the most important part of ToothPick. It's intuitive in some extent, but also counter-intuitive and error-prone (we have experienced [it so much !](https://github.com/stephanenicolas/toothpick/pull/48)). 

**When, in a scope `s` we create a binding `IFoo` --> `Foo`, we are setting up the possibility of creating instances of `Foo` in the scope `s` : all dependencies of `Foo`, included their transitive dependencies, must exist into `s` and the scope above it. `Foo` can never ever use any dependency that would belong to a children scope.**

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

--- 

The most important thing to remember
is that each injector has its own scope. And as all injectors are organized in
a tree (though you can use TP to have a forest of disjunct trees of injectors), 
all scopes are also organized in the same tree.

When an app requires an instance of a given class to an injector, the search for this 
object will start from the root of this injector's tree, and then bubble down to the 
injector itself until we find a scope/root that contains this instance. If, ultimately,
no injector in the partial DFS knows about the class, then the injector will create a
provider for the given class (this provider will use a factory), and the provider will 
be added to the scope of the injector.


 * Classes that are not annotated with a {@link javax.inject.Scope} annotation, also called un-scoped classes,
 * are not associated to a particular scope and can be used in all scopes. Their instances are not recycled,
 * every injection provides a different instance. Scoping a class by annotation is conceptually
 * exactly the same as binding it to itself in a scope.
 * </p>
 *
 * <p>

### What are scopes in general ?

In general, scopes are spaces were the target of a binding lives. The most well known 
and easiest to understand scope is the root scope, a.k.a the singleton scope. 

When you require a DI library to create a singleton, it will create an instance of this
type, and then place it in the root scope. Any subsequent request to get an instance of 
the same type will always return the same instance. This is true for the root/singleton 
scope itself, or any of its children scope.

Thus, an instance of any class can live in any scope S and will act like the singleton 
above for the scope S and its children scope. But the parents scopes of S won't know 
about the singleton. 

A scope is useful to recycle or share instances among dependency injection requests. 
They are used to preserve state, and to optimize resource consumption (sharing a 
network connection, or DB connections, etc.).

### What are scopes in TP ?

In TP, the notion of scope is a bit different. Our scopes do not contain instances 
but providers. We store in a given scope one way to provide instances of a given 
class. This is broader than the usual notion of scopes at a conceptual level, but 
for TP users, it really makes no big difference. You can still mentally imagine 
that instances are stored in scopes, even instances of providers.

The other thing which is different in TP is that an injector is exactly the same 
thing as a scope. Each injector has its own scope. When you ask an injector for 
an instance of a class, we look at this injector's parents scope (starting from 
root to the injector itself, as described above).

Scopes/injectors have a name. You can use this name to get the same injector 
in different places of an app, and it also allows you to destroy any scope 
at any time. The name of an injector is literraly any object, which makes 
TP scopes very versatile. You can create as many scopes as you want, which
is very powerful to implement local flows of scopes, the MVP pattern on Android,
etc.

Another notable difference is that TP generalizes the notion of singletons. 
You can define a singleton for any scope, true singletons are special case : 
they are singletons of a root scope. So, yes, it is very possible to have 
multiple instances of a 'singleton' with TP, but not at the same time in 
the same subtree. This mechanism is actually very powerful as it allows
to garbage collect singletons, which other DI framework usually make impossible.

## Modules & bindings

When an injector is created, it is passed 0-N modules. A module is composed 
of different bindings. Each binding has both a key (a class) and a target.
Bindings are 'installed' into a injector at creation time. 

Internally scopes are optimized during TP life, but we consider this as
an implementation detail.

We support 7 types of bindings, very similar to Guice bindings.
* bind(Foo.class).to(foo) : binds a singleton into the scope of the injector.



## Factory

## MemberInjector

## Registry