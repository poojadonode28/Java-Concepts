
# Java-Concepts

# Stack and Heap Memory in Java

The JVM uses different memory areas to execute Java programs and store data.

In this section, we will focus on two memory areas:

- Stack Memory
- Heap Memory

## 1. Stack Memory

Stack memory follows the LIFO (Last In, First Out) principle.

For example, if we insert 5, 6 and 7 into a stack, 7 will be removed first.

```text
    | 7 |  <- Top
    | 6 |
    | 5 |
    -----
```

- Local variables are stored in stack frames.
- Every thread has its own stack.
- Every method call creates its own stack frame.
- Once a method completes its execution, its stack frame is removed.

## 2. Heap Memory

Heap memory is used to store objects and their instance variables.

Whenever we create an object using the `new` keyword, the object is created in heap memory.

```java
Calculator obj = new Calculator();
```

- `obj` is a reference variable stored in the stack frame.
- `new Calculator()` creates an object in heap memory.
- `obj` holds the reference to the object.

## 3. Local Variables and Instance Variables

```java
class Calculator {

    int num = 5;

    public int add(int n1, int n2) {
        return n1 + n2;
    }
}
```

### Local Variables

Variables declared inside a method or passed as method parameters are local to that method.

Example: `n1` and `n2`.

These variables belong to the method's stack frame.

### Instance Variables

Variables declared inside a class but outside methods, without the static keyword, are called instance variables.

Example: `num`.

Instance variables are stored in heap memory as part of the object.

## 4. Internal Working of Stack and Heap

```java
class Calculator {

    int num = 5;

    public int add(int n1, int n2) {
        return n1 + n2;
    }
}

public class Demo {

    public static void main(String[] args) {

        int data = 10;

        Calculator obj = new Calculator();

        int r1 = obj.add(3, 4);

        System.out.println(r1);
    }
}
```

### Step 1: Main Method Execution

When the main method starts, a stack frame is created.

The local variable `data` is stored in the main stack frame.

```text
Stack (main)
+-------------+
| data = 10   |
+-------------+
```

### Step 2: Object Creation

When the following statement executes:

```java
Calculator obj = new Calculator();
```

A Calculator object is created in heap memory.

The reference variable `obj` is stored in the main stack frame and refers to the heap object.

```text
Stack (main)              Heap
+-------------+           +------------------+
| data = 10   |           | Calculator       |
| obj = 101   | --------> | num = 5          |
+-------------+           | Reference: 101   |
                          +------------------+
```

Here, 101 is an example reference value used for understanding.

### Step 3: Calling the Add Method

```java
int r1 = obj.add(3, 4);
```

When the add method is called, a new stack frame is created.

The values 3 and 4 are assigned to `n1` and `n2`.

```text
Stack                     Heap

+-------------+
| add()       |
| n1 = 3      |
| n2 = 4      |
+-------------+

+-------------+           +------------------+
| main()      |           | Calculator       |
| data = 10   |           | num = 5          |
| obj = 101   | --------> | Reference: 101   |
+-------------+           +------------------+
```

### Step 4: Returning the Result

The add method calculates `3 + 4` and returns 7.

The returned value is assigned to `r1`.

Once the add method completes, its stack frame is removed.

```text
Stack (main)              Heap
+-------------+           +------------------+
| data = 10   |           | Calculator       |
| obj = 101   | --------> | num = 5          |
| r1 = 7      |           | Reference: 101   |
+-------------+           +------------------+
```

Output:

```text
7
```

## 5. Object and Reference Variable

```java
Calculator obj = new Calculator();
```

Here, `obj` is not an object. It is a reference variable.

The actual object is created in heap memory using the `new` keyword.

The reference creates a connection between the stack and heap memory.

Whenever we call:

```java
obj.add(3, 4);
```

Java uses the reference to identify the object and invoke its method.

## 6. Creating Multiple Objects

```java
class Calculator {

    int num = 5;
}

public class Demo {

    public static void main(String[] args) {

        Calculator obj = new Calculator();
        Calculator obj1 = new Calculator();

        System.out.println(obj.num);
        System.out.println(obj1.num);
    }
}
```

Output:

```text
5
5
```

Both objects have their own copy of the instance variable `num`.

```text
Stack                     Heap

+-------------+           +------------------+
| obj = 101   | --------> | Calculator       |
+-------------+           | num = 5          |
                          | Reference: 101   |
                          +------------------+

+-------------+           +------------------+
| obj1 = 105  | --------> | Calculator       |
+-------------+           | num = 5          |
                          | Reference: 105   |
                          +------------------+
```

### Modifying One Object

```java
obj.num = 8;

System.out.println(obj.num);
System.out.println(obj1.num);
```

Output:

```text
8
5
```

Changing the instance variable of one object does not affect another object because both are separate objects in heap memory.

```text
Stack                     Heap

+-------------+           +------------------+
| obj = 101   | --------> | Calculator       |
+-------------+           | num = 8          |
                          +------------------+

+-------------+           +------------------+
| obj1 = 105  | --------> | Calculator       |
+-------------+           | num = 5          |
                          +------------------+
```

## 7. Stack vs Heap Memory

| Stack Memory | Heap Memory |
|---|---|
| Stores local variables | Stores objects |
| Stores local reference variables | Stores instance variables as part of objects |
| Follows LIFO principle | Used for object allocation |
| Every thread has its own stack | Shared across threads |
| Every method call creates a stack frame | Every new object has its own instance variables |

## Key Points

- Local variables belong to stack frames.
- Objects are created in heap memory.
- Instance variables are stored as part of objects in heap memory.
- A reference variable is not the actual object.
- References connect stack and heap memory.
- Every method invocation creates a separate stack frame.
- Every object has its own copy of instance variables.
- Modifying one object does not affect another independent object.
