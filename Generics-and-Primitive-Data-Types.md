A restriction of generics in Java is that the type parameter cannot be a primitive type.

For example, the following doesn't compile:

```java
List<int> list = new ArrayList<>();
list.add(17);
```

To understand why primitive data types don't work, let's remember that generics are a compile-time feature, meaning the type parameter is erased and all generic types are implemented as type Object.

As an example, let's look at the add method of a list:
```java
List<Integer> list = new ArrayList<>();
list.add(17);
```

Therefore, type parameters must be convertible to Object. Since primitive types don't extend Object, we can't use them as type parameters.

However, Java provides boxed types for primitives, along with autoboxing and unboxing to unwrap them:

```java
Integer a = 17;
int b = a;
```

So, if we want to create a list which can hold integers, we can use the wrapper:

```java
List<Integer> list = new ArrayList<>();
list.add(17);
int first = list.get(0);
```

The compiled code will be the equivalent of:

```java
List list = new ArrayList<>();
list.add(Integer.valueOf(17));
int first = ((Integer) list.get(0)).intValue();
```

Future versions of Java might allow primitive data types for generics. Project Valhalla aims at improving the way generics are handled. The idea is to implement generics specialization as described in JEP 218.

## References:

* https://docs.oracle.com/javase/tutorial/java/generics/index.html
* https://www.baeldung.com/java-generics