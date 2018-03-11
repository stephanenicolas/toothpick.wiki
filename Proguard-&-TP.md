As mentioned in [issue 146](https://github.com/stephanenicolas/toothpick/issues/146), if you need to use proguard during your build, you should not obfuscate classes using `@Inject` and related annotations. 

Since TP 1.1.3, TP now fully supports obfuscation, even when using registries.