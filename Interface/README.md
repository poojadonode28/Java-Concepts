# Interface in Java

## 1. Abstract Class vs Interface

An abstract class can contain both abstract methods and concrete methods.

```java
abstract class A {

    public abstract void show();

    public abstract void config();
}
```

It is not mandatory for an abstract class to contain concrete methods.

When we only need to define a contract containing abstract methods, we can use an interface instead.

## 2. What is an Interface?

An interface defines a contract that specifies what methods an implementing class must provide.

```java
interface A {

    void show();

    void config();
}
```

Methods declared without a body in an interface are implicitly `public abstract`.

Therefore, the above interface is equivalent to:

```java
interface A {

    public abstract void show();

    public abstract void config();
}
```

We do not need to explicitly mention `public abstract`.

## 3. Can We Create an Object of an Interface?

No, we cannot instantiate an interface directly.

```java
A obj;           // Valid
A obj = new A(); // Compilation error
```

We can create a reference variable of an interface type, but we cannot create an object of the interface itself.

## 4. Implementing an Interface

A class uses the `implements` keyword to implement an interface.

```java
interface A {

    void show();

    void config();
}

class B implements A {

    public void show() {
        System.out.println("In show");
    }

    public void config() {
        System.out.println("In config");
    }
}

class Demo {

    public static void main(String[] args) {

        A obj = new B();

        obj.show();
        obj.config();
    }
}
```

Output:

```text
In show
In config
```

Here:

- `A` is an interface.
- `B` is the implementing class.
- `obj` is a reference variable of type `A`.
- `new B()` creates an object of class `B`.

The interface defines what needs to be implemented, and the class provides the actual implementation.

## 5. What If We Do Not Implement All Methods?

A concrete class must implement all abstract methods of the interface.

If it does not implement all the methods, it must be declared abstract.

```java
interface A {

    void show();

    void config();
}

abstract class B implements A {

    public void show() {
        System.out.println("In show");
    }
}
```

Here, `B` must be abstract because it does not implement `config()`.

## 6. Variables in an Interface

All variables declared inside an interface are implicitly:

- `public`
- `static`
- `final`

```java
interface A {

    int age = 44;

    String area = "Mumbai";
}
```

The above code is equivalent to:

```java
interface A {

    public static final int age = 44;

    public static final String area = "Mumbai";
}
```

Interface variables must be initialized at the time of declaration.

## 7. Accessing Interface Variables

Since interface variables are static, we can access them directly using the interface name.

```java
interface A {

    int age = 44;

    String area = "Mumbai";
}

class Demo {

    public static void main(String[] args) {

        System.out.println(A.age);
        System.out.println(A.area);
    }
}
```

Output:

```text
44
Mumbai
```

We do not need to create an object to access these variables.

## 8. Can We Modify Interface Variables?

No, because interface variables are final.

```java
A.area = "Hyderabad"; // Compilation error
```

Once initialized, interface variables cannot be reassigned.

## 9. Why Are Interface Variables Static and Final?

An interface cannot be instantiated and does not maintain its own instance state.

- `static`: The variable belongs to the interface rather than an object.
- `final`: The variable cannot be reassigned.
- `public`: The variable is publicly accessible.

## 10. Abstract Class vs Interface

| Abstract Class | Interface |
|---|---|
| Uses `abstract class` keyword | Uses `interface` keyword |
| A class uses `extends` | A class uses `implements` |
| Can have abstract and concrete methods | Defines a contract for implementing classes |
| Can have instance variables | Fields are public, static and final |
| Cannot be instantiated directly | Cannot be instantiated directly |

## Key Points

- An interface defines a contract.
- An interface is not a class.
- Abstract methods in an interface are implicitly public and abstract.
- A class implements an interface using the `implements` keyword.
- We cannot instantiate an interface directly.
- We can create a reference variable of an interface type.
- Interface variables are implicitly public, static and final.
- A concrete implementing class must implement all abstract methods.
