### Android Instrumentation Testing Complications

> The following isn't needed if you are using [Android Test Orchestrator](https://developer.android.com/training/testing/junit-runner.html#using-android-test-orchestrator)

One of the best benefits of using dependency injection, is replacing dependencies when testing. Toothpick makes this very easy for unit tests, but it gets a little more complicated with Android instrumentation tests.

Android instrumentation tests reuse the same `Application` context when running multiple tests. This causes a problem because you can only add test modules once per scope, so when would you add them in a test? You can't use  `@Setup` as that'll run each time, and if you use `@Before` what happens if you run multiple test classes.

Toothpick solves this issue by allowing tests to reset the scope and reinitialize it with the appropriate modules.

### Solving it by Resetting Scopes

Toothpick v1.1.1 introduced the ability to reset individual scopes. This clears any modules and test modules, which enables each test to add them at their start. Flow for instrumentation tests:
1. In `@Before` or the activity is launched, install the appropriate test modules
2. Test runs with test modules
3. In `@After` reset application scope and reinstall modules

Reinstalling modules into the appropriate scope in the last step is important. Resetting the scope clears everything, so for the next test to run successfully you need to reinstall the modules as if it's the first time the scope is being created. This can be achieved by exposing the scope setup logic via a method callable from the tests.

### Example

An example has been created as part of the Smoothie Sample application. See [SimpleActivityTest](https://github.com/stephanenicolas/toothpick/blob/master/smoothie-sample/src/androidTest/java/com/example/smoothie/SimpleActivityTest.java) for how the above flow was implemented to provide concrete as well as mocked dependencies for instrumentation tests.

### Gotchas

Resetting solves the problem of using Toothpick test modules with instrumentation tests, but there are a few gotchas to be aware of when using this approach. 

Since the `Application` instance persists across tests, anything tied to it will also persist. For example, if you have a library that exposes itself via a singleton method (e.g., `MyLibrary.getInstance()`) it could end up persisting. Make sure any one-time operations (e.g., initialization) only occur once.

Additionally, any dependencies injected into the `Application` instance will not change. This solution specifically solves the issue of injecting test module dependencies into the activities under test. If this does not work for your test suite, consider using [Android Test Orchestrator](https://developer.android.com/training/testing/junit-runner.html#using-android-test-orchestrator) for a more controlled creation/destruction of your instrumentation tests.
