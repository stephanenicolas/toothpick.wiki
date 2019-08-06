To migrate from TP 2 to TP 3, here below are the most important changes. Note that we have also introduced new [[Toothpick Extensions]].

### Scope Annotations and Singleton Annotation

In TP 2, scopes annotations and singletons were entangled together. This confusion comes from the JSR 330. In TP 3, we interpreted the JSR differently in order to provide more flexibility and expressivity to DI.

In TP2, we typically used a scope annotation such as:
```java
@ActivitySingleton class Foo {}
```
It meant that class `Foo` could only be instantiated in a scope that supported the `ActivitySingleton` annotation & that `Foo` will have a singleton instance (singleton) of such a scope.

In TP3, we offer a more fine grained distinction of the 2 concepts:
```kotlin
@ActivityScope class Foo {}
```
means that `Foo` can only be instantiated in a scope that supported the `ActivitySingleton` annotation. But a new instance will be created for each injection. 

Independently, `Foo` can be annotated using `@Singleton` as well to indicate that `Foo` will have a singleton instance (singleton) of such a scope:
```kotlin
@ActivityScope @Singleton
class Foo {}
```

If the annotation `@Singleton` is used by itself, it designates a singleton of the root scope.

We highly recommend that you renamed your annotation to reflect this change. They should now end with the suffix `Scope`. 

### Scope Annotations and bindings

In TP 3, scope annotations and bindings have the same expressivity. The new binding DSL and a partial rewrite of TP internals now offer a 1:1 relationship between scope annotations and bindings.

The documentation, the conceptualization, and the code of TP 2 were not clear about the equivalence between scope annotations and bindings, and the binding API was inconsistent in several ways. TP 3 solves this. Bindings and Scope annotations offer exactly the same features, and they work complementarily.


```java
@
```

