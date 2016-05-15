# How fast is Toothpick ?

For sure, that is an important question: **how does Toothpick compare to other DI libraries, and especially the Daggers ?**

In order to clearly compare the performances of Toothpick, we have setup an experiment, derived from the experiment of [NimbleDroid](http://blog.nimbledroid.com/2016/03/07/performance-of-dependency-injection-libraries.html).

## Benchmark setup

To benchmark, we have used: 
* 100 different classes to inject, 
* each time an injection is requested, a new instance of these classes is created, they are not singletons (not scoped in TP language).
* all benchmarks have been performed locally on a stock Nexus 5. It would have been too long to compare them on a cloud of devices like NimbleDroid. 
* we compared the DI libraries using a variable number of injections. NimbleDroid only compares the DI frameworks using 55 000 injections, which is not realistic. We provide more data and the injection count used is 51 120 / 2^(i in 9..0).

## Benchmark results




