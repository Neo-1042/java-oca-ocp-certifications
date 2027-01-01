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

// startsWith(), endWith()
System.out.println(name.startsWith("J")); // TRUE
System.out.println(name.startsWith('J')); // FALSE
System.out.println(name.startsWith("John")); // TRUE

// contains()
System.out.println(name.contains("n")); // TRUE
System.out.println(name.contains("Way")); // TRUE

// replace() -> Accepts either String or char.
System.out.println(name.replace('n', 'z')); // Johz Wayze

// strip() = trim()
// trim() supports UNICODE. That is the only difference
str = "  abcdefghijklmnopqrstuvwxyz     ";
System.out.println("|" + str + "|");
System.out.println("|" + str.strip() + "|");
System.out.println("|" + str.trim() + "|");
// stripLeading(), stripTrailing()
System.out.println("|" + str.stripLeading() + "|");
System.out.println("|" + str.stripTrailing() + "|");
```

"Whitespaces" also include:
- `\t` (tab)
- `\n` (new line)
- `\r` (carriage return)

All escape sequences count as one character (length).

## String: `indent(n)`, `stripIndent()`

```java
/*
indent(n)
    if n=0, it does nothing.
    if n>0, adds the same number of blank spaces to each line.
    if n<0, tries to remove n whitespace characters from the beginning of the line.
    normalizes existing line breaks
    adds line break at the end if missing.

stripIndent()
    removes all leading incidental whispace.
    normalizes existing line breaks.
    does NOT add a line break at the end if missing.
*/
```

## String: `translateEscapes()`

```java
String name = "John\\t Wayne";
System.out.println(name); // John\tWayne

// translateEscapes()
System.out.println(name.translateEscapes()); // John     Wayne
```

## String `isEmpty()`, `isBlank()`

```java
// isEmpty()
System.out.println("".isEmpty()); // TRUE
System.out.println("    ".isEmpty()); // FALSE
// isBlank()
System.out.println("".isBlank()); // TRUE
System.out.println("    ".isBlank()); // TRUE
```

# String Formatting Symbols

- `%s` ---> For any type, but usually `String`.
- `%d` ---> Integral values (`int` and `long`).
- `%f` ---> Decimal values (`float` and `double`).

```java
String name = "John";
int mumberOfMarbles = 5;

// format(), formatted()
String printOut = String.format("%s has %d marbles.", name, numberOfMarbles);

String printOut2 = "%s has %d marbles.".formatted(name, numberOfMarbles);
```

## Method Chaining: left > right

```java
String name = "    John Wayne  ";

System.out.println(name.trim()
                        .toLowerCase()
                        .replace("a", "Nintendo")
                        .toUpperCase());
```

# Strings are immutable!

```java
String name2 = "John Wayne";
name = name2.toUpperCase(); // Creates a copy and assigns 'name' to the new String
System.out.println(name2);
```