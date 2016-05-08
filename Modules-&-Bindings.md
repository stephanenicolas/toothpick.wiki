Modules define bindings.

## Setting up bindings in a scope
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


## Binding modes

The class `toothpick.config.Module` defines a small DSL to conveniently express bindings, and bindings can be expressed in various ways, which are called 'Binding modes' : 

```
class SimpleModule extends Module {
  SimpleModule() {
    bind(IFoo.class).to(Foo.class); // case 1
    bind(IFoo.class).to(new Foo()); // case 2
    bind(IFoo.class).toProvider(FooProvider.class); // case 3
    bind(IFoo.class).toProvider(new FooProvider()); // case 4
    bind(Foo.class); // case 5
  }
}
```

The various binding modes are : 
* case 1: Every `@Inject IFoo` will be assigned a new instance of `Foo`.
* case 2: Every `@Inject IFoo` will be assigned the same instance of `Foo`. The instance defined in the module.
* case 3: Every `@Inject IFoo` will be assigned a new instance of `Foo` produced by a new instance of `FooProvider`.
* case 4: Every `@Inject IFoo` will be assigned a new instance of `Foo` produced by the same instance of `FooProvider`. The instance defined in the module.
* case 5 : Every `@Inject Foo` will be assigned a new instance of `Foo`.

## Named/Qualified bindings

## Bindings, instance creations and injections

In the example above, in the cases 1, 3 and 5, ToothPick is responsible for creating the instances during injection. Whereas in cases 2 and 4, the developer herself is creating the instances of Foo, either directly or via a provider that she defines.

A good rule to remember is : 
> ***As soon as ToothPick creates an object, it will be injected.***

which also implies that :
> ***As soon as a developer creates an object with ToothPick, the developer has to take care of injecting this object dependencies.***

This means that if we define the class : 
```
class Foo {
  @Inject Scope s;
}
```

In the cases 1, 3 and 5, all instances of `Foo` that are created during injection by ToothPick will themselves be injected. All injected methods and fields will be called/assigned and their annotated constructor or the default constructor will be used to create the instances of `Foo`.

In the case 2 and 4, the developer will have to assign the field `s` to a scope, the developer can do it manually or by asking ToothPick to do it : `ToothPick.inject( foo, s )`. 

## Binding overrides in children scopes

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

## Links

* [[Scopes]]
* [[Scoped & Unscoped Bindings]]
