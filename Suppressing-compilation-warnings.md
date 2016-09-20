Toothpick generates compilation warning for 2 cases:

* A class has injected fields but has no injected constructor, and the default constructor is private.
* A class has injected fields but has no injected constructor, and no public default constructor.

For both cases Toothpick will not be able to generate factories for the class. Thus, the warning is displayed.

Sometimes, when the class is a DI graph root, that is the desired behavior. To remove the compile warning for those cases, the `@SuppressWarning` annotation can be used with the value `Injectable`:

```java
@SuppressWarning("Injectable")
class MyView {
  ...
  public init() {
    ...
    Toothpick.inject(this, scope);
  }
  ...
}
```