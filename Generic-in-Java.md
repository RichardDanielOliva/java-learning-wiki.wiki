#  Introduction

A generic type is a generic **class or interface that is parameterized over types**. Type parameters p**rovide a way for you to re-use the same code with different inputs**.

Java Generics were introduced in JDK 5.0 with the aim of reducing bugs and adding an **extra layer of abstraction over types**.

## Some benefits:

Code that uses generics has many benefits over non-generic code:

* #### Stronger type checks at compile time.

A **Java compiler applies strong type checking to generic code and issues errors **if the code violates type safety. **Fixing compile-time errors is easier than fixing runtime errors**, which can be difficult to find.

* #### Elimination of casts.

The following code snippet without generics requires casting:
```java
List list = new ArrayList();
list.add("hello");
String s = (String) list.get(0);
```

When re-written to use generics, the code does not require casting:
```java
List<String> list = new ArrayList<String>();
list.add("hello");
String s = list.get(0);   // no cast
```

* #### Enabling programmers to implement generic algorithms.
By using generics, **programmers can implement generic algorithms that work on collections of different types**, can be customized, and are type safe and easier to read.

## Example:

#### A Simple Box Class

Begin by examining a non-generic Box class that operates on objects of any type. It needs only to provide two methods: set, which adds an object to the box, and get, which retrieves it:

```java
public class Box {
    private Object object;

    public void set(Object object) { this.object = object; }
    public Object get() { return object; }
}
```

Since **its methods accept or return an Object, you are free to pass in whatever you want**, provided that it is not one of the primitive types. **There is no way to verify, at compile time, how the class is used**. One part of the code may place an Integer in the box and expect to get Integers out of it, while another part of the code may mistakenly pass in a String, resulting in a runtime error.

#### A Generic Version of the Box Class

To update the Box class to use generics, you create a generic type declaration by changing the code "public class Box" to "public class Box<T>". This introduces the type variable, T, that can be used anywhere inside the class.

With this change, the Box class becomes:

```java
/**
 * Generic version of the Box class.
 * @param <T> the type of the value being boxed
 */
public class Box<T> {
    // T stands for "Type"
    private T t;

    public void set(T t) { this.t = t; }
    public T get() { return t; }
}
```

As you can see, all occurrences of Object are replaced by T. A type variable can be any non-primitive type you specify: any class type, any interface type, any array type, or even another type variable.

This same technique can be applied to create generic interfaces.

#### Invoking and Instantiating a Generic Type

An invocation of a generic type is generally known as a parameterized type.

To instantiate this class, use the new keyword, as usual, but place <Integer> between the class name and the parenthesis:

```java
Box<Integer> integerBox = new Box<Integer>();
```

## References:

* https://docs.oracle.com/javase/tutorial/java/generics/index.html
* https://www.baeldung.com/java-generics