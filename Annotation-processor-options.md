Toothpick annotations processors uses the following [annotation processor options](https://docs.oracle.com/javase/7/docs/technotes/tools/solaris/javac.html). 

### toothpick_registry_package_name

This option indicates to Toothpick in which package both Factory & Member Injectors [Registries](https://github.com/stephanenicolas/toothpick/wiki/Factory-and-Member-Injector-registries) should be generated when compiling a given compilation unit. 

It can be useful, when using registries instead of reflection (see [Configurations](https://github.com/stephanenicolas/toothpick/wiki/Configurations) for more details).

Example : `-Atoothpick_registry_package_name="com.foo"`

### toothpick_registry_children_package_names

This option indicates to Toothpick in which package(s) are located the children registries of a given compilation unit. When creating a Factory & Member Injectors [Registries](https://github.com/stephanenicolas/toothpick/wiki/Factory-and-Member-Injector-registries) for a given compilation unit, both of them can use children registries. This option indicates where to find them.

It can be useful, when using registries instead of reflection (see [Configurations](https://github.com/stephanenicolas/toothpick/wiki/Configurations) for more details).

Children registries packages are expressed as a comma separated list of package names.

Example : `-Atoothpick_registry_children_package_names="com.bar,com.baz"`

### toothpick_excludes

This option can be used to exclude classes for which a MemberInjector or a Factory should be created. It can be useful, when using registries instead of reflection (see [Configurations](https://github.com/stephanenicolas/toothpick/wiki/Configurations) for more details).

Excludes are defined using java regular expressions, comma separated.

Example : `-Atoothpick_excludes="java.*,android.*"`
(default value)