
## Introduction
JMH is short for Java Microbenchmark Harness. JMH is a toolkit that helps you implement Java microbenchmarks correctly. JMH is developed by the same people who implement the Java virtual machine, so these guys know what they are doing. 

## Scenarios
* Know exactly how long a method needs to be executed, and the correlation between execution time and input
* Compare the throughput of different interfaces/API to achieve the given conditions, and find the optimal implementation
* See how many percentages of requests are completed in how long (p50, p99, p999)

## JMH annotation

### @BenchmarkMode
- **Throughput** 	Measures the number of operations per second, meaning the number of times per second your benchmark method could be executed.
- **Average Time**	Measures the average time it takes for the benchmark method to execute (a single execution). It can be used for tp50，tp99，tp999
- **Sample Time**	Measures how long time it takes for the benchmark method to execute, including max, min time etc.
- **Single Shot Time**	Measures how long time a single benchmark method execution takes to run. This is good to test how it performs under a cold start (no JVM warm up).
All	Measures all of the above.

***Tips: one or multiple of them can be set at the same time***


### @OutputTimeUnit
The TimeUnit class contains the following time unit constants:
 
- NANOSECONDS
- MICROSECONDS
- MILLISECONDS
- SECONDS
- MINUTES
- HOURS
- DAYS

### @State
State variables are declared in special state classes, and an instance of that state class can then be provided as parameter to the benchmark method.

- **Thread**	Each thread running the benchmark will create its own instance of the state object.
- **Group**	Each thread group running the benchmark will create its own instance of the state object.
- **Benchmark** 	All threads running the benchmark share the same state object.

```
1. The class must be declared public
2. If the class is a nested class, it must be declared static (e.g. public static class ...)
3. The class must have a public no-arg constructor (no parameters to the constructor).
```


### @Setup and @TearDown

- **Level.Trial**	The method is called once for each time for each full run of the benchmark. A full run means a full "fork" including all warmup and benchmark iterations.
- **Level.Iteration**	The method is called once for each iteration of the benchmark.
- **Level.Invocation**	The method is called once for each call to the benchmark method.

### @Param 

Populate with appropriate values from the @Param annotation by the JMH to the benchmark method. Input with String array and convert before execution of @setup method. 

The members of multiple @Param annotations are product relationships. For example, if there are two fields annotated with @Param, the first one has 5 values, the second field has 2 values, then each test method will run 5*2=10 times
　　　　

## Writing Good Benchmarks

### Loop Optimizations

In general you should avoid loops in your benchmark methods, unless they are part of the code you want to measure

### Dead Code Elimination
Avoiding Dead Code Elimination
* Return the result of your code from the benchmark method.
* Pass the calculated value into a "black hole" provided by JMH.

```
   @Benchmark
   public void testMethod(Blackhole blackhole) {
        int a = 1;
        int b = 2;
        int sum = a + b;
        blackhole.consume(sum);
    }
```
    
### Constant Folding
To avoid constant folding you must not hardcode constants into your benchmark methods. Instead, the input to your calculations should come from a state object. This makes it harder for the JVM to see that the calculations are based on constant values




JMH doesn't support debug mode


## Aspects Impacting Performance

* Memory Management
* Data Structures
* Algorithms
* Concurrency
* Network Communication
* Scalability

## Core Java Perfomance Principles

- Memory is faster than disk - much faster - and memory is cheap.
- All storage (memory / disk) works fastest when read from or written to sequentially. Arbitrary access is slower.
- Object allocation and garbage collection is slow.
- Data formats and data structures make a big difference in speed.
- Asynchronous IO scales better than synchronous IO.
- Singlethreaded performance is a prerequisite for multithreaded performance.
- Shared memory (or disk) concurrency is bad because it usually leads to lots of contention when the system gets busy

Additionally, if your server works on many tasks at the same time (e.g incoming HTTP requests), the other CPUs in your server may already be busy working on their own tasks. Parallelizing tasks gain you nothing then, as the CPUs are already busy. In fact, it may hurt performance (unless you have way more CPUs than you are using on average).  That means, that data structures like the Java ArrayList is faster than the LinkedList . 


Is Java Object Instantiation and Garbage Collection Really Fast?

An alternative is to use arrays of primitives to represent that data. Instead of having an object contain the data as fields, you can wrap the primitive arrays in a Navigator object which can access the fields where they are stored in the primitive arrays. 
You can choose two models for primitive arrays: 

-  Record store - Each record consists of several fields which are stored after each other in the byte array. Each field may consist of one or more bytes. 
-  Column store - a column store uses one array per column (field)


## References:

- [1] http://openjdk.java.net/projects/code-tools/jmh/
- [2] http://hg.openjdk.java.net/code-tools/jmh/file/tip/jmh-samples/src/main/java/org/openjdk/jmh/samples/
- [3] http://hg.openjdk.java.net/code-tools/jmh/
- [4] http://tutorials.jenkov.com/java-performance/jmh.html
- [5] https://www.baeldung.com/java-microbenchmark-harness
- [6] https://github.com/guozheng/jmh-tutorial

