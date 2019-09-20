**Wildcards are represented by the question mark in Java “?” **and they are used to **refer to an unknown type**. Wildcards are particularly useful when using generics and can be used as a parameter type.

Before explain some used cases, there is an **important note to consider.** It is known that **Object is the supertype of all Java classes, however, a collection of Object is not the supertype of any collection.**

or example, a List<Object> is not the supertype of List<String> and assigning a variable of type List<Object> to a variable of type List<String> will cause a compiler error. This is to prevent possible conflicts that can happen if we add heterogeneous types to the same collection.

The Same rule applies to any collection of a type and its subtypes. Consider this example:

```java
public static void paintAllBuildings(List<Building> buildings) {
    buildings.forEach(Building::paint);
}
```

if we imagine a subtype of Building, for example, a House, we can't use this method with a list of House, even though House is a subtype of Building. If we need to use this method with type Building and all its subtypes, then the bounded wildcard can do the magic:

```java
public static void paintAllBuildings(List<? extends Building> buildings) {
    ...
}
```

***

## Upper Bounded Wildcards

You can use an upper bounded wildcard to relax the restrictions on a variable. For example, say you want to write a method that works on List<Integer>, List<Double>, and List<Number>; you can achieve this by using an upper bounded wildcard.

To write the method that works on lists of Number and the subtypes of Number, such as Integer, Double, and Float, you would specify List<? extends Number>. The term List<Number> is more restrictive than List<? extends Number> because the former matches a list of type Number only, whereas the latter matches a list of type Number or any of its subclasses.

```java
public static double sumOfList(List<? extends Number> list) {
    double s = 0.0;
    for (Number n : list)
        s += n.doubleValue();
    return s;
}
```

***

## Lower Bounded Wildcards

***

## Guidelines for Wildcard Use


## References
* https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html
* https://www.baeldung.com/java-generics