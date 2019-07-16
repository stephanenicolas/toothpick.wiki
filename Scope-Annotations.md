Scope annotations are an alternative to defining bindings, more static but powerful and convenient.
Note that in TP3, both bindings and annotations offer the same expressivity and granularity.

Scope annotations apply to classes in Toothpick. 

# Scopes & scope annotations

A scope annotation can be 'supported' by a scope. 
For instance, to express that an activity scope supports the `@ActivityScope` annotation, we can write:
````java
Toothpick.openScope(activity)
         .supportScopeAnnotation(ActivityScope.class);
````

If a class is annotated by a scope annotation such as
````java
@ActivityScope
class Foo {}
````

Toothpick will enforce that `Foo` can only be injected or created inside a scope that supports the `@ActivityScope` annotation. This allows to enforce design constraint and fine tuning memory usage.

# Custom scope annotations
The JSR 330 defines a mechanism to create custom scope annotations. 

```java
//a custom scope annotation
@javax.inject.Scope
@Documented
@Retention(RUNTIME) 
interface @ActivityScope {}

//a class using the custom scope annotation @ActivityScope
@ActivityScope
class Bar {...}
```
A scope annotation is an annotation class that is qualified by the `javax.inject.Scope` annotation, such as the `@ActivityScope` scope above. Scope annotations must have RUNTIME retention. This is needed to perform runtime checks to ensure the right usage of Toothpick.

Annotating `Bar` with `@ActivityScope`  means "I want all instances of Bar to belong to the scope that supports the scope annotation `@ActivityScope`".

If we want to make `Bar` a singleton of such a scope, we can use:
````java
@ActivityScope @Singleton
class Bar {...}
````

Note that this is not the same behavior as Dagger, or Guice. TP 3 diverges on this point and interprets the JSR 330 differently: scopes and singletons are different things in TP3, whereas these notions are interleaved in most other DI engines.

When the statement `scope.getInstance(Bar.class)` is executed, TP will : 
* create an instance of `Bar` inside the scope `scope`.
* recycle this instance for every `@Inject Bar` or `scope.getInstance(Bar.class)` statements if and only if `Bar` is also annotated with `@Singleton`.
* check that `Bar` only has dependencies in the scope `scope` or its parents.

# Scope annotations and scoped bindings

Scope annotations allow to : 
* create a binding
* AND scope the binding in a given scope 
* AND recycle the instance between injections (if combined with ).

> ***Using scope annotations is exactly the same as defining a binding in a scope that supports this scope annotation.***

The annotation way is more expressive, it is generally useful for more static scopes, that have a constant name.

From now on, we will use the following convention in diagrams to say that a scope annotation is bound to a given scope : 
```
Scope S0 = @ApplicationScope //bound to the scope annotation ApplicationScope
  \
   \
  Scope S1 // not bound to any scope annotation
    \  
     \
    @S2Singleton //a scope bound to the scope annotation @S2Singleton
```

Note that it is possible to bind multiple annotations to a scope and to bind the same scope annotation to multiple scopes. Though, neither of these practices are advisable and they should be avoided.

# Scope annotations and scope names

A scope has a name in Toothpick. It is required to open/close/release it : 
```java
Scope s = Toothpick.open(<any object>);
```

The name can be of any type. 

If the name of a scope is a scope annotation class, then this scope is automatically bound to this scope annotation.

```java
//custom scope annotation
@Scope
interface @ViewModelScope {}

//bind a scope to a scope annotation, by name
Scope viewModelScope = Toothpick.open(ViewModelScope.class);
```

The scope `viewModelScope` will automatically be associated to the scope annotation `@ViewModelScope`. It is strictly equivalent to 

```java
//bind a scope to a scope annotation, by name
Scope viewModelScope = Toothpick.open(<any object>);
viewModelScope.bindToAnnotationScope(ViewModelScope.class);
```

Both mean that any class annotated with this scope annotation will be created in `viewModelScope`.

Example : 
```
Scope s0 = @ActivitySingleton
  \
   \
  Scope s1
```

xxx continue from here 
```java
@ActivityScope class Foo {...}

class Bar {...}

class Qurtz {
 @Inject Foo foo;
 @Inject Bar bar;
}
Toothpick.inject(new Qurtz(), s1);
```

In the example above, the `Qurtz` instance will receive a new `Bar` instance created in the scope `s1`, and the `Foo` instance will be created in the scope `s0` as it supports `@ActivityScope`.

# Scope annotations and providers

Provider classes can be annotated:

```java
@ActivitySingleton class FooProvider implements Provider<Foo> {...}
```

```java
bind(Foo.class).toProvider(FooProvider.class);
```

```java
scope.getInstance(Foo.class);
```

In this case, the scope verification mechanism is enforced for creating a singleton instance of the `FooProvider` class. The same provider instance will be reused to create all injected instances of `Foo`. 

It is equivalent to using the following binding: 
```java
bind(Foo.class).toProvider(FooProvider.class).singletonInScope();
```
Using the binding above, `FooProvider` doesn't need to be annotated.

If we want to indicate that not only the provider will be a singleton but also the produced `Foo` instance itself, we can use the extra annotation: 
```java
@ActivitySingleton @ProvidesSingletonInScope 
class FooProvider implements Provider<Foo> {...}
```

It is equivalent to using the following binding: 
```java
bind(Foo.class).toProvider(FooProvider.class).providesSingletonInScope();
```
Using the binding above, `FooProvider` doesn't need to be annotated with any of the annotation.

## A note on the `@Singleton` annotation
The most famous scope annotation is probably the `@javax.inject.Singleton` annotation. 

```java
//a class using the scope annotation @Singleton
@Singleton
class Foo {...}
```

This annotation is simply understood as "I want a single instance of the `Foo` class", and this remains true in Toothpick. `Foo` will have a single instance and will be available in the root scope and all its children.

In the JSR 330, `@Singleton` is considered as a scope annotation. In TP 3, we consider it as different: it simply means that a single class instance should be recycled accross many injection requests. in TP 3, the `@Singleton` annotation can be combined with other another scope annotations to denote that you want a class to be instanciated once and only once and that it belongs to a specific scope.

Note : In the JSR 330 standard classes, `@Singleton` is defined as 
```java
@javax.inject.Scope 
@Documented
@Retention(RUNTIME)
interface @Singleton {}
```
We have kept it in TP 3, and TP 3 honors the meaning of `@Singleton` when used by itself, with no other scope annotations. The scope annotation is then implicit and denotes the root scope. 
## Links

* [[Scopes]]
* [Scoped & Unscoped Bindings](https://github.com/stephanenicolas/toothpick/wiki/Scoped-&-Unscoped-Bindings)
* [[Scope resolution]]