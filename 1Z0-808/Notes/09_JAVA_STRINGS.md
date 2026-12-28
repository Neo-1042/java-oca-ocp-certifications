# Strings in Java

A `String` in Java is a **sequence of characters**, implementing the `CharSequence` interface.

```java
String name = "John Wayne";
String name2 = new String("John Wayne");

String name3 = name + name2;
String name4 = name.concat(name2); // Equivalent
```

- Evaluation is performed from left to right.
- If both operands are numeric, then + is a sum. If both operands are strings, then + means concatenation.

```java
System.out.println("John" + 3 + 8); // John38
System.out.println("John" + (3 + 8)); // John11
```

- Java allows concatenation with `NULL`:
```java
System.out.println("John" + null); // Johnnull

String newName = "Harry";
newName += " Potter";
```

# String Methods

```java
String str = "Metroid";

// length()
System.out.println(str.length()); // 7

// charAt()
System.out.println(str.charAt(6)); // d

// indexOf() -> First appearence
System.out.println(str.indexOf('t')); // 2

System.out.println(str.indexOf('d', 5)); // Start from index 5

System.out.println(str.indexOf("roi")); // 3

String name = "0123456789";
// substring(startPosition)
System.out.println(name.substring(3)); // 3456789

// substring(startPosition, finalPosition + 1)
// Weird choice, I don't like it
System.out.println(name.substring(2, 6)); // 2345

// toLowerCase()
// toUpperCase()

// equals(), equalsIgnoreCase()
String name1 = new String("John Wayne");
String name2 = new String("John Wayne");
String name3 = new String("john wayne");

System.out.println(name1 == name2); // FALSE
System.out.println(name1.equals(name2)); // TRUE
System.out.println(name1.equalIgnoreCase(name3)); // TRUE
```