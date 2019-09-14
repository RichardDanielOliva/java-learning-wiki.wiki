Wildcards are represented by the question mark in Java “?” and they are used to refer to an unknown type. Wildcards are particularly useful when using generics and can be used as a parameter type.

Before explain some used cases, there is an important note to consider. It is known that Object is the supertype of all Java classes, however, a collection of Object is not the supertype of any collection.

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
## Upper Bounded Wildcards

## Lower Bounded Wildcards

## Guidelines for Wildcard Use


## References
* https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html
* https://www.baeldung.com/java-generics