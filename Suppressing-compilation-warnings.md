Toothpick generates compilation warning for 2 cases:

* A class has injected fields but has no injected constructor, and the default constructor is private.
* A class has injected fields but has no injected constructor, and no public default constructor.

For both cases Toothpick will not be able to generate factories for the class. Thus, the warning is displayed.

Sometimes, when the class is a DI graph root, that is the desired behavior. To remove the compile warning for those cases, the `@SuppressWarning` annotation can be used with the value `Injectable`:

```java
@SuppressWarnings("injectable")
class MyView {
  ...
  public MyView() {
    ...
    Toothpick.inject(this, scope);
  }
  ...
}
```

-----

Note : `warning: File for type '<class name>' created in the last round will not be subject to annotation processing.`

This warning will be emitted by Javac when it finishes processing annotations of a compile unit. There is nothing we can do to prevent this warning to be emitted. See [issue #85](https://github.com/stephanenicolas/toothpick/issues/85) for more details.