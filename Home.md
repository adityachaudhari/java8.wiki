Welcome to the java8 wiki!


Q. what is functional interface ?
![Functional Interfaces](https://drive.google.com/uc?export=view&id=1HE5cFbNqPg_iQFkskPvvnMRrpfc-Yb_F)

Q. what is stream ?
Streams are JAVA API which helps manipulating collections of data in a declarative way( you express a query rather than a code).

Advantages of stream usage 
1) Declarative approach
2) Composable - greater flexibility
3) parallelizable - streams can be processed in parallel transparently, without you having to write any multithreaded code.


Q. Comparable vs comparator 
Comparable is for natural sorting however comparator is for custom order sorting.
Comparable interface has only one method compareTo and comparator has two methods.

Q. behaviour parameterization 
refer : [FilterApplesStrategy.java](https://github.com/adityachaudhari/java8/blob/master/Java8_understanding/src/com/java8/behaviourparameterization/FilterApplesStrategy.java)