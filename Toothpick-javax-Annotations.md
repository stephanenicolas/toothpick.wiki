Multidex and Android pre-Lollipop, such an issue...

Android APKs enclose executable bytecode in the form of Dalvik Executable (DEX) files. The Dalvik Executable specification limits the total number of methods that can be referenced within a single DEX file to 65,536. With Multidex, we can bypass that limit by allowing an app to build and read multiple DEX files. 

However, all classes required during startup must be provided in the primary DEX file, otherwise the app will crash. This is carried out by the build tools, which perform complex decision-making to determine which classes are needed in the primary DEX file. But, what would happen if the number of methods that we reference within the primary DEX is higher than 65,536? 

On Android, all classes containing fields or methods with runtime retained annotations are included in the primary DEX. JSR 330 annotations, the ones used by Toothpick or Dagger, have runtime retention policy. Thus, all classes using those annotations (`@Inject`, `@Named`, ...) will be included in the primary DEX, contributing to exceed the limit. 

Toothpick processes `@Inject` related annotations at compile time, hence the runtime retention is not needed for them. For that reason, we provide an artifact with the same annotations but avoiding the runtime retention:

```
com.github.stephanenicolas.toothpick:toothpick-javax-annotations:TP_VERSION
```

To be able to use these "new" set of annotations, it is important to exclude any transitive dependency to the original ones. 

There are 2 Toothpick artifacts including it: `toothpick-runtime` and `toothpick:smoothie`. Setting up Toothpick using `toothpick-javax-annotations` should look like this:

```groovy
dependencies {
  compile 'com.github.stephanenicolas.toothpick:toothpick-runtime:TP_VERSION' {
    exclude group: 'javax.inject'
  }
  compile 'com.github.stephanenicolas.toothpick:smoothie:TP_VERSION' {
    exclude group: 'javax.inject'
  }
  compile "com.github.stephanenicolas.toothpick:toothpick-javax-annotations:TP_VERSION"
  annotationProcessor 'com.github.stephanenicolas.toothpick:toothpick-compiler:TP_VERSION'

  // Test
  testCompile 'com.github.stephanenicolas.toothpick:toothpick-testing:TP_VERSION'
}
```