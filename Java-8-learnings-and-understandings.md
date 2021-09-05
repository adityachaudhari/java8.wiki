### Why to use functional programming ? TODO  

### imperative style vs declarative style difference TODO
### **Q. what is functional interface ?**
Functional interfaces are interfaces which has only one abstract methods. marking it with @FunctionalInterface is not mandatory but if for custom functional interfaces we add this this will help throw relevant logging and errors.
Below is the list of already available functional interfaces.
![Functional Interfaces](https://drive.google.com/uc?export=view&id=1HE5cFbNqPg_iQFkskPvvnMRrpfc-Yb_F)


### Q. What is lambda expression and when to use it?
Lambda expressions are similar like anonymous inner classes but it does not have name , but it has list of parameters, a body a return type also possible  list of exception it thrown.
Lambda expressions can be only used where functional interface is expected.
Lambda expressions let us provide implementation of functional interface directly inline and treat whole expression as instance of a functional interface.

Functional interfaces such as Comparator, Predicate, and Function have several default methods
that can be used to combine lambda expressions.


### **Q. what is stream ?**
Streams are JAVA API which helps manipulating collections of data in a declarative way (you express a query rather than a code).
Stream is a sequence of elements from a source that supports data processing operations.
Collections in java are about data and streams in java are about computations.

Advantages of stream usage 
1) Declarative approach - concise and readable.
2) Composable - greater flexibility
3) parallelizable - streams can be processed in parallel transparently, without you having to write any multithreaded code.


### Q. Comparable vs comparator
Comparable meant for default natural sorting however comparator meant for custom sorting order.
Comparable present in java.lang package and Comparator present in java.util package.
Comparable interface has only one method compareTo and comparator has two methods compare() and equals() method.
All wrapper and string class implements Comparable , predefined Collator and RuleBasedCollator in GUI are implementation of Comparator in OOTB java.
Refer code : com.java8.comparableand com.java8.comparator in this repo.


### Q. Behavior parameterization .
passing method means behavior as a parameter.
Below example is to explain multiple behavior with one parameter only.
refer : [FilterApplesStrategy.java](https://github.com/adityachaudhari/java8/blob/master/Java8_understanding/src/com/java8/behaviourparameterization/FilterApplesStrategy.java)
It's like strategy pattern. 



### Q.  What is method reference ?
Method references let you reuse existing method definitions and pass them just like lambdas. In
some cases they appear more readable and feel more natural than using lambda expressions.

Before:
inventory.sort((Apple a1, Apple a2)
-> a1.getWeight().compareTo(a2.getWeight()));
After (using a method reference and java.util.Comparator.comparing):
inventory.sort(comparing(Apple::getWeight));

For example,
The lambda expression (String s) -> s.toUpperCase() can be rewritten as String::toUpperCase.


### Q. Intermediate and terminal operation in streams.
Intermediate operations such as filter or sorted return another stream as the return type however terminal operation produces result from a stream pipeline.
Refer below table : 
![intermediate and terminal operations in streams](https://drive.google.com/uc?export=view&id=1ZoWMRAkvem7hhK6VST28QSBJ65vNV3mp)


### Q. What is Optional ?
ITs present in java.util.optional. 
Its a container class to represent the existence or absence of value.
Optional is use to handle null pointers in java.

Below are methods already available with Optional.
isPresent() returns true if Optional contains a value.
ifPresent(Consumer<t>) 
T get() returns value if present.
T orElse(T other) returns the value if present. otherwise returns default value.


### Q. Map and FlatMap difference ?
when we use map() it applies function on each element of stream and create new stream with function applied values.
Eg. list of string is converted to list of Integers where string length is integer no in transformed stream.
while transforming each element use function in map and returns a single value .

However what if function returns another stream, map does not handle that ?
We need to use FlatMap() when function returns another stream instead single value.
******Actually flatMap us use to flatten the steam of stream to stream of values.******
Map() is apply function and get value , flatMap is apply function and get another stream.




### Q. Understanding reduce ( stream().reduce(***) .
using reduce, stream is reduces to a value. In functional paradigm its also called as fold.
It has three methods in stream class
Optional<T> reduce(BinaryOperator<T> var1);
T reduce(T var1, BinaryOperator<T> var2);
<U> U reduce(U var1, BiFunction<U, ? super T, U> var2, BinaryOperator<U> var3);


### Q. Difference Collect and reduce ?
using reduction using Collectors.reducing helps in mutable container and is more parallel-friendly then normal reduce function. (168 Pg) .

### Q. what is collector, Collectors and Collect in java 8? (ref pg 190)
collect is an interface which accepts Collector.
Collectors is final static class which provide multiple implementations of Collector as a static method in final class.
Some examples of Collectors class : joining, maxBy, reducing, collectingAndThen, groupingBy, partitioningBy .

The Collector interface consists of a set of methods that provide a blueprint for how to
implement specific reduction operations (that is, collectors).
**Basically Collectors is reduction operation implemented  using Collector interface We can create our own customize collector implementation as like Collectors.**  


### Q. what is parallel stream ?
Parallel stream is stream that splits its elements into multiple chunks, processing each chunk with a different thread.
By doing this we can automatically partition the workload of a given operation on all the cores of your multicore processor and keep all of them equally busy.
Parallel streams internally use the default ForkJoinPool .

Use parallel stream with caution remember below points before using parallel streams.
![Stream source and decomposability](https://drive.google.com/uc?export=view&id=1FF1n9sOsObwZu1j-onJ-xR4NYHw-kFyU)
### Q. Fork join framework what it is and where to use?
This framework is introduced in java 7 . In order to use parallel streaks efficiently its important to understand fork/join framework.

The fork/join framework was designed to recursively split a parallelizable task into smaller tasks
and then combine the results of each subtask to produce the overall result. It’s an
implementation of the ExecutorService interface, which distributes those subtasks to worker
threads in a thread pool, called ForkJoinPool   
TODO ***********

### Q. Design patterns using java 8
For code examples refer : [design patterns using java 8](https://github.com/adityachaudhari/java8/tree/master/Java8_understanding/src/com/java8/designpatterns)
1) Strategy pattern : This pattern common for representing families of algorithm and choose algorithm at runtime.


### Q. Why java has introduced default and static methods.
Interface are contract in java, Classes which are implementing the interfaces must implement all the methods declared in interface.
But, think about the situation where one important method is introduced in any interface then all classes which are implementing it must provide implementation for this . Eg. List interface , in java 8 new methods in java 8. Imagine the irritation all the library developers face for changing all the implementation classes to incorporate this change.

Since java 8 , we have default method and static method in interfaces.
Example : sort method in List interface , stream method, removeIf in Collection interface.

The main users of default methods are library designers.

### Q. Difference in Abstract class and interfaces in java 8 ?
1) A class can only extend one abstract class
2) abstract class can enforce common state through instance variables(fields) . An interface can't have instance variable.

Multiple inheritance can also be achieve using default methods in interfaces.

### Q. Three resolution rules in java 8 .
With the multiple inheritance there comes a problem where a class which extends one class and multiple interfaces has common method name. To resolve and choose correct method java 8 has three resolution rules as below :
1) Classes always win. A method declaration in the class or a superclass takes priority over any
default method declaration.
2) Otherwise, sub-interfaces win: the method with the same signature in the most specific
default-providing interface is selected. (If B extends A, B is more specific than A).
3) Finally, if the choice is still ambiguous, the class inheriting from multiple interfaces has to
explicitly select which default method implementation to use by overriding it and calling the
desired method explicitly.


### Q. Use of optional in java 8 ?
NullPointerException is common in java , however from java 8 there is better way to handle NullPointerException which is use of Optional class .
java.util.Optional<T> is inspired by hascal and scala languages. Its a class which encapsulates an optional value.
Java 8 introduces the class java.util.Optional<T> to model the presence or absence of a value.
We can create Optional objects with the static factory methods Optional.empty, Optional.of, and
Optional.ofNullable

The Optional class supports many methods such as map, flatMap, and filter, which are
conceptually similar to the methods of a stream.
Using Optional forces you to actively unwrap an optional to deal with the absence of a value; as a
result, you protect your code against unintended null pointer exceptions.
Using Optional can help you design better APIs in which, just by reading the signature of a method,
users can tell whether to expect an optional value.
![Optional class methods](https://drive.google.com/uc?export=view&id=1Vnwts12VhtE0sG3Eo8uhCoCuqzUwVe4i)


### Completable future ** async programming TODO chpt 11

### New Date and Time API in java 8
We need new API for date and time in java because existing Date and Calender API's has got multiple limitations. 
Like Date date = new Date() returns something like Sun Sept 9 00:00:00 PST 2021. Here PST is the time zone of the JVM.
Both Date and Calender classes are mutable class.
DateFormat is not thread safe."

From java 8 the **java.time** package includes many new classes to help you: LocalDate, LocalTime, LocalDateTime, Instant, Duration, and
Period.
Duration and Period are useful when we want to get different between the time, days or months.

** Dealing with TimeZone.
The new java.time.ZoneId class is the replacement for the old java.util.TimeZone class. Its immutable class which helps us to deal with complexity related to different time zones.


TODOs 
chp 14 codes
chp 15 scala and java 8

