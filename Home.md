## # Welcome to the TrackMe :
Java 8 was introduced in 2014. It has many advanced features which powers the Java programming, whose major focus is towards functional programming ,which enforces to inline method definition.Java 8 features are:
***
        1-Lambda expression
        2-Functional interface
        3-Method references
        4-Stream
        5-Date API
***
**Lambda Expression:**
It is a notation used to represent a function which is anonymous in nature and can be defined in different ways:


***

either

(parameters) -> expression

or

(parameters) -> { statements; }

or

() -> expression

***

With the help of lambda expression we can define predicate:

Now use **Pattern.compile().asPredicate()** method to get a predicate from compiled regular expression. This predicate can be used with lambda streams to apply it on each token into stream.

Define functional interface and can perform other manipulations:

***

@FunctionalInterface
public interface Runnable {
    public abstract void run();
}

***

Predicates with regex can be created with it:
Lambda expressions can be used in sorting as well as comparing:
It reduces the coding efforts and enhances the  performance:
	Functional Interface: It makes an interface different than other that it contains only one abstract method. It may have several other default methods and can override methods belonging to parent class. @FunctionalInterface is an annotation used to define an interface which forces the interface to follow the functional interface property. With help of lambda expression functional interface can be overridden. If any interface having one abstract method , can be overridden by lambda expression. 
         Method references:  Methods,constructors can be called with help of class name.
         Stream:  Streams are source of information which are structureless and loads on demand , improves the performance without changing the source. We can create stream in number of ways . A stream is divided in parts: intermediate functions and terminal operation . Intermediate functions return stream so we can perform several intermediate operations that is pipeline. Terminal operation gives the result or aggregation .