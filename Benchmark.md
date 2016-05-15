# How fast is Toothpick ?

For sure, that is an important question: **how does Toothpick compare to other DI libraries, and especially the Daggers ?**

In order to clearly compare the performances of Toothpick, we have setup an experiment, derived from the experiment of [NimbleDroid](http://blog.nimbledroid.com/2016/03/07/performance-of-dependency-injection-libraries.html).

## Benchmark setup

To benchmark, we have used: 
* 100 different classes to inject, 
* each time an injection is requested, a new instance of these classes is created, they are not singletons (not scoped in TP language).
* all benchmarks have been performed locally on a stock Nexus 5. It would have been too long to compare them on a cloud of devices like NimbleDroid. 
* we compared the DI libraries using a variable number of injections. NimbleDroid only compares the DI frameworks using 55 000 injections, which is not realistic. We provide more data and the injection count used is 51 120 / 2^(i in 9..0).
* we have compared the following librairies: 
 * RoboGuice 4
 * Dagger 1
 * Dagger 2
 * Toothpick

## Benchmark results

![Comparison of DI libs on Android](https://raw.github.com/stephanenicolas/toothpick/master/assets/Android-DI-libs-comparision.png)

As we can see on this chart, RoboGuice is clearly slower than all other librairies. But though we consider this graph to be interesting to get an idea of performances with a large number of injections (from 100 to 55 000 injections), we think the highest end is not very realistic and prefer the following graph were the number of injections fits into a more realistic range:

 
![Comparison of DI libs on Android in a reasonable range](https://raw.github.com/stephanenicolas/toothpick/master/assets/Android-DI-libs-comparison-reasonable-range.png)

Already, 6 400 injections is huge. According to our experience, an application with 1 000 injections is already a very large app. Most applications should use between 100 and 1 000 injections. For 1 000 injections, RoboGuice is already much slower than other DI librairies. So we can discard it to see clearly how the other libs perform.

![Comparison of DI libs on Android](https://raw.github.com/stephanenicolas/toothpick/master/assets/Android-DI-libs-without-RG-comparison-reasonable-range.png)

Toothpick, Dagger 1 & Dagger 2 are all in a very tight bracket between 100 and 1 000 injections. For a small number of injections, the cost of creating the `ObjectGraph` in Dagger 1, and the `DaggerD2EComponent` in Dagger 2 is relatively high (around 20 ms for both libs on a Nexus 5), which makes Toothpick faster as the cost of initialization of a scope is very low (1 ms).

For 1 000 injections, which seems to us a very reasonable number of injections, we can observe the following: 
* Dagger 1: 33 ms
* Dagger 2: 31 ms
* Toothpick: 35 ms

For 6 400 injections, which is probably too high a number to be realistic, the performances are: 
* Dagger 1: 45 ms
* Dagger 2: 42 ms
* Toothpick: 66 ms

thus, the actual cost of using Toothpick compared to Dagger 2 for 6 400 injections is 24 ms. 

If your application needs incredibly fast performances, and you think it's worth sacrificing testing and add some extra boiler plate code, then you should use Dagger 2. Otherwise, we think that Toothpick is quite a reasonable option. And it can even be better than Dagger 2 for all the parts of your app that use only a small number of injections (like the view holders of a recycler view, secondary activities outside of startup, etc..).




