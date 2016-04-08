## Contents
1. Injector = scope
2. Modules & bindings
3. Factory
4. MemberInjector
5. Registry

## Injector = scope

Scopes are part of the core design of TP. The most important thing to remember
is that each injector has its own scope. And as all injectors are organized in
a tree (though you can use TP to have a forest of disjunct trees of injectors), 
all scopes are also organized in the same tree.

When an app requires an instance of a given class to an injector, the search for this 
object will start from the root of this injector's tree, and then bubble down to the 
injector itself until we find a scope/root that contains this instance. If, ultimately,
no injector in the partial DFS knows about the class, then the injector will create a
provider for the given class (this provider will use a factory), and the provider will 
be added to the scope of the injector.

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