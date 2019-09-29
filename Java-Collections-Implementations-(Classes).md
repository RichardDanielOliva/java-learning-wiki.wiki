Java Collections framework comes with many implementation classes for the interfaces. Most common implementations are ArrayList, HashMap and HashSet. Java 1.5 included Concurrent implementations; for example ConcurrentHashMap and CopyOnWriteArrayList. Usually Collection classes are not thread-safe and their iterator is fail-fast. In this section, we will learn about commonly used collection classes.

The Java Collections Framework provides several general-purpose implementations of the core interfaces:

* For the Set interface, HashSet is the most commonly used implementation.
* For the List interface, ArrayList is the most commonly used implementation.
* For the Map interface, HashMap is the most commonly used implementation.
* For the Queue interface, LinkedList is the most commonly used implementation.
* For the Deque interface, ArrayDeque is the most commonly used implementation.


Each of the general-purpose implementations provides all optional operations contained in its interface.

## Set Implementations
![](https://www.arquitecturajava.com/wp-content/uploads/00320.gif)

There are three general-purpose Set implementations — HashSet, TreeSet, and LinkedHashSet. Which of these three to use is generally straightforward. HashSet is much faster than TreeSet (constant-time versus log-time for most operations) but offers no ordering guarantees. If you need to use the operations in the SortedSet interface, or if value-ordered iteration is required, use TreeSet; otherwise, use HashSet. It's a fair bet that you'll end up using HashSet most of the time.

LinkedHashSet is in some sense intermediate between HashSet and TreeSet. Implemented as a hash table with a linked list running through it, it provides insertion-ordered iteration (least recently inserted to most recently) and runs nearly as fast as HashSet. The LinkedHashSet implementation spares its clients from the unspecified, generally chaotic ordering provided by HashSet without incurring the increased cost associated with TreeSet.

## List Implementations

![](https://www.arquitecturajava.com/wp-content/uploads/0049.gif)

* Vector: It is the oldest implementation and exists since the beginning of Java. Today it is used very little because it is a List structure that is always accessed synchronously which in many cases reduces performance.

* ArrayList: It is the most used implementation since it does not oblige to synchronize the access.

* LinkedList: It is an implementation through a double-linked list which allows us a better performance when we insert or remove elements in the middle of the list.


## References
https://www.journaldev.com/1260/collections-in-java-tutorial
https://docs.oracle.com/javase/tutorial/collections/implementations/index.html
https://www.arquitecturajava.com/java-collections-list-vs-set/