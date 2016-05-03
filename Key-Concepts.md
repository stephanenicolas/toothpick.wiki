## Contents
1. Scope
2. Modules & bindings
3. Factory
4. MemberInjector
5. Registry

## Scope

A scope is one of the most important concept in ToothPick. It is actually important in Dependency Injection at large but Toothpick clearly exposes it to developers.

A scope contains bindings & scoped instances :
* **a binding** : is way to express that a class `Foo` is bound to an implementation `Bar`. It means that writing `@Inject Foo a;` will return a `Bar`. Bindings are valid for the scope where there are defined, and are inherited by children scopes. Children scopes can also override any binding inherited from of a parent.
 TODO See Modules & bindings section below to learn more about bindings.
* **scoped instances** : a scoped instance is an instance that is reused for all injection of a given class. Scoped instances are "singletons" in their scope, and children scopes. Not all bindings create scoped instances. Binding `Foo.class` to an instance or to a `Provider` instance means that those instances will be recycled every time we inject {@code Foo} from this scope and children scopes. Scoped instances are all lazily initialized on first injection request. An alternative to create scoped instances is to annotate a class with a scope annotation. TODO see scope annotations

### The scope Tree and the `ToothPick` class

In Toothpick, Scopes create a tree (actually a disjoint forest, a.k.a a directed acyclic graph). Each scope can have children scopes. 

```
//Example of scopes during the life of an Android application
     Application Scope
       /         \    \
      /           \    \
Activity Scope     \   Service 2 Scope   
                    \
                Service1 Scope
```

Operations on the scope tree (adding / removing children, etc.) should be performed via the `ToothPick` class that wraps these operations. 

Scopes have a name, which can be any object. Here is the code to create the scope tree above.

```java
ToothPick.openScopes(application, activity);
ToothPick.openScopes(application, service1);
ToothPick.openScopes(application, service2);
``` 

It's intuitive to use the objects having a life cycle as names. When the object starts its life cycle, create a scope `ToothPick.openScope(object)` and when the object dies, close its associated scope `ToothPick.closeScope(object)`.

Opening multiple Scopes is possible, the opened scopes are then the children from each other, in order. This method will return the last open scoped.

### Setting up the bindings in a scope
Setting up the bindings in a scope is performed via installation of modules in a scope. A module defines a set of  bindings. 

```java
Scope s = ToothPick.openScope(obj);
s.installModules(new Module() {{ 
  bind(IFoo.class).to(new Foo()); 
  bind(IBar.class).to(Bar.class); 
}});
```

This will setup a binding `IFoo --> Foo instance` and a binding `IBar --> Bar` in the scope `s` of name `obj`.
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
* `a.bar1` and `a.bar2` will be both be instances of `Bar.class`, and will be different instances of `Bar`.

This is true for any scope that is a children of `s`.

### Binding overrides in children scopes

By default, children scopes use the bindings define in parent scopes. But they are allowed to override them. Such an override will impact the children scope and its own children, hiding the binding define in the parent.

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

### Scope annotations

Scope annotations are an alternative to bindings. They allow to create bindings AND put the bindings in a given scope AND will inform ToothPick that the bound class instance is a singleton of this scope.

Scopes can be associated or bound (not related to binding `Foo` to `Bar`) to an annotation class that is qualified by the `javax.inject.Scope` annotation. All classes annotated with this annotation will automatically be scoped by Toothpick in the scope that is associated to them : their instances will be recycled in this case.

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

Working with annotation is equivalent to using bindings and modules : 

```java
//binding a Foo instance in a scope
scope.installModule( new Module() {{
  bind(Foo.class).to(new Foo());
}});
```

The only difference is that the binding way will lead to the eager creation of the `Foo` instance that is recycled in the scope, whereas the annotation way will create the `Foo` instance lazily, on first injection.

### Scope resolution
 * Scope resolution :
 * when a class is scoped, either by binding it in a module and then installing this module in a scope, or
 * by adding a {@link javax.inject.Scope} annotation, it means that all its dependencies must be found in
 * the scope itself or a parent scope. Otherwise, Toothpick will crash at runtime when first instantiating this
 * class. The only other allowed alternative is to have an un-scoped dependency.
 * </p>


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