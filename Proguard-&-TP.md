In TP 2, consumer projects using Smoothie will receive Proguard configuration for TP. 

If cannot use Smoothie, you can still use the Proguard file provided in the Smoothie module.

**The information below only applies to TP 1.X:**

Since version 1.1.3, TP is compatible with proguard/dexguard obfuscation. 

To take advantage of this, you need to:
* Set up the [configuration with registries](https://github.com/stephanenicolas/toothpick/wiki/Factory-and-Member-Injector-registries),
* Add `adaptclassstrings **` to your proguard/dexguard config.

If you don't use registries, previous versions of TP will work well with obfuscation. You will need to preserve annotated classes.