# String Immutability and String Pool in Java

## 1. String Immutability

Strings in Java are immutable, which means once a String object is created, its content cannot be modified.

```java
String s1 = "Code Snippet";

s1.concat(" by Chetan");

System.out.println(s1);
```

Output:

```text
Code Snippet
```

The `concat()` method returns a new String object instead of modifying the existing object.

To access the modified string, we need to assign the returned value to a reference variable.

```java
String s1 = "Code Snippet";

s1 = s1.concat(" by Chetan");

System.out.println(s1);
```

Output:

```text
Code Snippet by Chetan
```

Here, the original String object is not modified. Instead, `s1` points to a new String object.

## 2. String Pool

The String Pool is a special storage mechanism within heap memory that maintains unique interned strings to optimize memory usage.

```java
String s1 = "Code Snippet";
String s2 = "Code Snippet";
```

When Java creates a string using a string literal:

1. It checks whether the string already exists in the String Pool.
2. If it exists, Java returns the reference to the existing object.
3. Otherwise, Java creates and interns the String object.

### Memory Representation

```text
Stack                 Heap Memory
                      +-----------------------+
                      | String Pool           |
+----------+          |                       |
| s1       | -------> | +------------------+  |
+----------+          | | "Code Snippet"   |  |
                      | +------------------+  |
+----------+          |          ^            |
| s2       | -------------------+            |
+----------+          +-----------------------+
```

Both `s1` and `s2` refer to the same String object.

This avoids creating duplicate objects and saves memory.

## 3. String Literal vs New Keyword

There are two common ways to create strings in Java.

### Using String Literal

```java
String s1 = "Code Snippet";
String s2 = "Code Snippet";
```

Both references point to the same object in the String Pool.

### Using New Keyword

```java
String s3 = new String("Code Snippet");
```

The `new` keyword creates a separate String object in heap memory, even if the same string already exists in the String Pool.

### Memory Representation

```text
Stack                 Heap Memory
                      +-------------------------+
                      | String Pool             |
+----------+          | +--------------------+  |
| s1       | -------->| | "Code Snippet"     |  |
+----------+          | +--------------------+  |
                      |          ^              |
+----------+          |          |              |
| s2       | -------------------+              |
+----------+          +-------------------------+

                      +-------------------------+
+----------+          | Separate Heap Object    |
| s3       | -------->| "Code Snippet"          |
+----------+          +-------------------------+
```

### Comparison

| String Literal | New Keyword |
|---|---|
| Uses String Pool | Creates a separate heap object |
| Reuses existing interned objects | Creates a new String object |
| More memory efficient | May consume additional memory |

## 4. Why Are Strings Immutable in Java?

There are three major reasons:

- Thread Safety
- HashCode Consistency
- Security

### 4.1 Thread Safety

```java
String s1 = "Code Snippet";
String s2 = "Code Snippet";
```

Both references point to the same object.

Suppose strings were mutable and `s2` modified the shared object. The change would also affect `s1`.

Since strings are immutable, multiple threads can safely share the same String object without modifying its content.

### 4.2 HashCode Consistency

Strings are commonly used as keys in HashMap.

```java
Map<String, String> map = new HashMap<>();

String key = "Java";

map.put(key, "Programming Language");
```

HashMap uses the hash code of the key to determine where to store and retrieve the data.

If the content of the String key could change after insertion, its hash code could also change.

As a result, HashMap might not be able to retrieve the stored value correctly.

String immutability ensures that its content and hash code remain consistent.

### 4.3 Security

Strings are commonly used for sensitive operations such as:

- Database connection URLs
- File paths
- Network connections
- Security-related configurations

Immutability prevents the content of an existing String object from being modified unexpectedly.

## 5. String Interning

String interning is the process of obtaining the canonical reference of a string from the String Pool.

Java provides the `intern()` method for this purpose.

```java
String s1 = "Code Snippet";
String s2 = "Code Snippet";
String s3 = new String("Code Snippet").intern();
```

When `intern()` is called:

- If an equal string already exists in the String Pool, its reference is returned.
- Otherwise, the string is added to the pool and its reference is returned.

### Memory Representation

```text
Stack                 String Pool (Heap)

+----------+
| s1       | -----------+
+----------+            |
                        v
+----------+       +------------------+
| s2       | ----> | "Code Snippet"   |
+----------+       +------------------+
                        ^
+----------+            |
| s3       | -----------+
+----------+
```

All three reference variables point to the same pooled object.

```java
System.out.println(s1 == s3);
```

Output:

```text
true
```

Note: `new String()` still creates a separate object before
`intern()` returns the pooled reference.

## 6. String Concatenation

Since strings are immutable, concatenation does not modify the original String object.

```java
String s1 = "Code Snippet";
String s2 = "Code Snippet";

String s4 = s2.concat(" by Chetan");

System.out.println(s1);
System.out.println(s2);
System.out.println(s4);
```

Output:

```text
Code Snippet
Code Snippet
Code Snippet by Chetan
```

### Memory Representation

```text
Stack                 Heap Memory

                      String Pool
+----------+          +------------------+
| s1       | -------->| "Code Snippet"   |
+----------+          +------------------+
                              ^
+----------+                  |
| s2       | ----------------+
+----------+

+----------+          +--------------------------+
| s4       | -------->| "Code Snippet by Chetan" |
+----------+          +--------------------------+
```

The original String object remains unchanged.

Runtime concatenation creates a new String result that is not automatically added to the String Pool.

## 7. Best Practices

### 7.1 Avoid Unnecessary Use of New Keyword

Avoid:

```java
String s1 = new String("Java");
```

Prefer:

```java
String s1 = "Java";
```

String literals allow Java to reuse existing pooled objects.

### 7.2 Avoid String Concatenation Inside Loops

```java
String result = "";

for (int i = 0; i < 1000; i++) {
    result = result + i;
}
```

Repeated concatenation creates temporary String objects, increasing memory allocation and garbage collection overhead.

Instead, use StringBuilder.

```java
StringBuilder result = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    result.append(i);
}

String finalResult = result.toString();
```

StringBuilder is mutable and allows modification without creating a new String object for every append operation.

### 7.3 Avoid Unnecessary Null Values

```java
String result = null;

System.out.println(result.length());
```

Output:

```text
NullPointerException
```

Use an empty string when it correctly represents the intended value.

```java
String result = "";

System.out.println(result.length());
```

Output:

```text
0
```

## 8. Difference Between == and equals()

| == | equals() |
|---|---|
| Compares object references | Compares String content |
| Checks whether references point to the same object | Checks whether strings contain the same characters |

## 9. Interview Questions

### Question 1: Comparing String Literals

```java
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2);
```

Output:

```text
true
```

Both references point to the same object in the String Pool.

### Question 2: String Literal vs New String

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1 == s2);
```

Output:

```text
false
```

Both references point to different objects.

### Question 3: Comparing String Content

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1.equals(s2));
```

Output:

```text
true
```

The `equals()` method compares the content of both strings.

### Question 4: Comparing Two New String Objects

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

Output:

```text
false
true
```

Both are separate objects, but their content is the same.

### Question 5: Using intern()

```java
String s1 = "Java";
String s2 = new String("Java").intern();

System.out.println(s1 == s2);
```

Output:

```text
true
```

The `intern()` method returns the reference to the existing pooled String object.

### Question 6: Compile-Time Concatenation

```java
String s1 = "Code" + " Snippet";
String s2 = "Code Snippet";

System.out.println(s1 == s2);
```

Output:

```text
true
```

The compiler evaluates the constant expression `"Code" + " Snippet"` at compile time.

Both references point to the same object in the String Pool.

## Key Points

- Strings in Java are immutable.
- String Pool helps optimize memory usage.
- String literals reuse existing pooled objects.
- The new keyword creates a separate String object.
- The intern() method returns a pooled String reference.
- The == operator compares object references.
- The equals() method compares String content.
- String immutability ensures thread safety and hash code consistency.
- StringBuilder is preferred for repeated concatenation inside loops.
- Compile-time constant string concatenation produces an interned string.
