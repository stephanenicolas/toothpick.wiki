Since version 1.1.3, TP is compatible with proguard/dexguard obfuscation. 

To take advantage of this, you need to:
* Set up the [configuration with registries](https://github.com/stephanenicolas/toothpick/wiki/Factory-and-Member-Injector-registries),
* Add `adaptclassstrings **` to your proguard/dexguard config.