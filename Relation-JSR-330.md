Toothpick fully implements the JSR 330.

The key features of this implementation are: 

* usage `javax.inject` annotations. Toothpick only add the `@ScopeInstances` annotation to indicate the a provider's instances are scoped, not only the provider instance;
* support of field injections, method injections, constructor injections;
* support of for scopes, i.e. instance recycling. Toothpick also adds constraint checking;
* definition of custom scopes;
* qualified/named injections using annotation or string names
* thread safety, not only in places prescribed by the JSR 330.