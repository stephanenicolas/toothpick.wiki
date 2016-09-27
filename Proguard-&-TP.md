As mentioned in [issue 146](https://github.com/stephanenicolas/toothpick/issues/146), if you need to use proguard during your build, you should not obfuscate classes using `@Inject` and related annotations. 

Annotation processing in TP generates code using the names of classes containing JSR-330 annotations, and obfuscation would mess up this process.