#Loops 

The traditional `for` loops requires to manually define an index (usually named `i`), where the iteration starts, where it ends. In simpler words, you use the  `for` structure when you want to have control of the iteration. If you want it to be made in an order of 2 by 2 (2, 4, 6, 8) skipping one element and showing another, if it will stop at some point, if it will increase or decrease. Basically, as C++ is for control over hardware, `for` loop is for control of the iteration.

The `for-each` loop is designed specifically for traversing every item in a list or array, without controlling the way it iterates. The `for-each` only focuses on iterating through the whole structure. 

Instead of managing numbers or counts (tracking number that dictates **how many times** the loop runs, for example: i < 5. También conocido como sentinela por TodoCode), ==you declare a variable that temporarily holds the value being iterated at the time==. The `for-each` doesn't declare an index, so there won't be any have access to the current index of each value, will lead to not having control of how the structures operates the iteration, you may want to make mathematical operations with the elements, adding them by one or adding an internal `for` to connect the inner elements with the outer elements (a nested for usage).

For the `for-each`, that won't be possible. This will only iterate till the end through every single element in the structure.

Syntax:

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

for (String car : cars) {
  System.out.println(car);
}
```

A `for-each` does not create an object to store all elements at once; instead, ==it declares a single iterator variable that acts as a temporary placeholder for one element at a time==. 

==During each iteration of the loop, the system automatically assign the current value to the placeholder (the variable and then overwrites that same variable with the next item in the sequence.==
### Examples of usage

1. Processing Standard Collections

This is the default approach for scanning standard Java Collections Framework structures like `List`, `Set`, or `Queue`. 

```java
// Example: Aggregating order totals from an active cart
List<Order> activeOrders = orderRepository.findPending();
double totalRevenue = 0.0;

for (Order order : activeOrders) {
    totalRevenue += order.getAmount();
}
```

2. Working with Custom Iterable Business Objects

Any custom domain object you build that wraps a collection can use `for-each`, provided it implements `Iterable`. 

```java
// Example: Iterating directly over a custom database cursor wrapper
public class RecordCursor implements Iterable<Record> { /* Custom iterator logic */ }

RecordCursor cursor = database.executeQuery("SELECT * FROM audit_logs");

for (Record record : cursor) {
    logService.archive(record);
}
```

Use a **for each** loop when your primary goal is clean, readable code that touches every single element of a collection. Use a **for** loop when you need strict control over the iteration sequence, such as accessing the index, skipping elements, or making modification.