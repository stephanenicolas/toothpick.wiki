Toothpick fully implements the [JSR 330](https://jcp.org/en/jsr/detail?id=330).

The key features of this implementation are: 

* usage `javax.inject` annotations. Toothpick only add the `@ProvidesSingletonInScope` annotation to indicate that a provider's instances are scoped, not only the provider instance;
* support of field injections, method injections, constructor injections;
* support of scopes, i.e. instance recycling. Toothpick also adds constraint checking;
* definition of custom scopes;
* qualified/named injections using annotation or string names
* thread safety, not only in places prescribed by the JSR 330.

Regarding JSR 330, Toothpick brings some new aspects by: 
* defining a DAG of scopes, understood as a constraint checking system to prevent memory leaks.
* toothpick injector is stateless, scope agnostic. Generated code is scope aware.
* toothpick internally delegates everything to providers. We consider that providers are the key indirection layer of dependency injection. Besides injection itself (i.e. field assignment, method and constructor calls), providing the right injected value is the hard question in DI and providers are the answers in TP, providers that maybe scoped...or not !