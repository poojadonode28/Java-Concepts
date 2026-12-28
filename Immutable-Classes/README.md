# Immutable Class in Java

## 1. What is an Immutable Class?

An immutable class is a class whose object's state cannot be changed once the object is created.

Once the fields are initialized, their values cannot be modified.

Example: String in Java.

## 2. Rules to Create an Immutable Class

1. Remove setter methods.
2. Declare all fields as private.
3. Initialize fields using a constructor.
4. Declare all fields as final.
5. Declare the class as final.
6. Create defensive copies of mutable objects.

## 3. Remove Setter Methods

Setter methods allow us to modify the state of an existing object.

```java
class Player {

    private String name;
    private int age;

    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

```java
Player p1 = new Player();

p1.setName("Rohit Sharma");
p1.setAge(38);

p1.setName("Virat Kohli");
p1.setAge(37);
```

Here, we are modifying the same object using setter methods.

Therefore, we should remove setter methods to achieve immutability.

## 4. Declare Fields as Private

Removing setter methods alone does not make a class immutable.

```java
class Player {

    String name;
    int age;
}
```

```java
Player p1 = new Player();

p1.name = "Rohit Sharma";
p1.age = 38;

p1.name = "Virat Kohli";
p1.age = 37;
```

Since the fields are accessible from another class in the same package, we can modify them directly.

### Solution

```java
class Player {

    private String name;
    private int age;
}
```

Declaring fields as private prevents direct access from outside the class.

## 5. Constructor Initialization

Since fields are private and there are no setter methods, we can initialize the fields using a constructor.

```java
class Player {

    private String name;
    private int age;

    public Player(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

```java
Player p1 = new Player("Rohit Sharma", 38);
Player p2 = new Player("Virat Kohli", 37);
```

Creating multiple objects with different values does not break immutability.

Immutability means that the state of an individual object cannot be changed after its creation.

## 6. Declare Fields as Final

Even if fields are private and there are no setter methods, other methods inside the class can still modify the fields.

```java
class Player {

    private String name;
    private int age;
    private String team;

    public Player(String name, int age, String team) {
        this.name = name;
        this.age = age;
        this.team = team;
    }

    public void switchTeam(String newTeam, boolean playerConsent) {

        if (playerConsent) {
            this.team = newTeam;
        }
    }
}
```

```java
Player p1 = new Player("Virat Kohli", 37, "RCB");

p1.switchTeam("SRH", true);
```

The team changes from RCB to SRH.

Although there are no setter methods, the object's state is still being modified.

### Solution

```java
class Player {

    private final String name;
    private final int age;
    private final String team;

    public Player(String name, int age, String team) {
        this.name = name;
        this.age = age;
        this.team = team;
    }
}
```

The `final` keyword prevents fields from being reassigned after initialization.

```java
this.team = newTeam; // Compilation error
```

## 7. Declare the Class as Final

If a class is not final, another class can extend it and introduce mutable behavior.

```java
class MutablePlayer extends Player {

    private int numberOfMatches;

    public MutablePlayer(String name, int age, String team) {
        super(name, age, team);
    }

    public void setNumberOfMatches(int numberOfMatches) {
        this.numberOfMatches = numberOfMatches;
    }
}
```

The child class introduces mutable behavior.

### Solution

```java
final class Player {

    private final String name;
    private final int age;
    private final String team;

    public Player(String name, int age, String team) {
        this.name = name;
        this.age = age;
        this.team = team;
    }
}
```

Declaring the class as final prevents inheritance.

```java
class MutablePlayer extends Player {
    // Compilation error
}
```

This prevents subclasses from introducing mutable behavior.

## 8. Handling Mutable Objects

Consider a mutable class called Ranking.

```java
class Ranking {

    private int battingRank;
    private int bowlingRank;

    public Ranking(int battingRank, int bowlingRank) {
        this.battingRank = battingRank;
        this.bowlingRank = bowlingRank;
    }

    public int getBattingRank() {
        return battingRank;
    }

    public void setBattingRank(int battingRank) {
        this.battingRank = battingRank;
    }

    public int getBowlingRank() {
        return bowlingRank;
    }

    public void setBowlingRank(int bowlingRank) {
        this.bowlingRank = bowlingRank;
    }
}
```

Now, let's use Ranking inside the Player class.

```java
final class Player {

    private final String name;
    private final int age;
    private final String team;
    private final Ranking ranking;

    public Player(String name, int age, String team, Ranking ranking) {
        this.name = name;
        this.age = age;
        this.team = team;
        this.ranking = ranking;
    }

    public Ranking getRanking() {
        return ranking;
    }
}
```

Even though the class and all its fields are final, the Player class is not immutable.

### Problem 1: Returning the Original Reference

```java
Player p1 = new Player(
    "Rohit Sharma",
    38,
    "MI",
    new Ranking(1, 100)
);

Ranking rank = p1.getRanking();

rank.setBattingRank(2);

System.out.println(p1.getRanking().getBattingRank());
```

Output:

```text
2
```

### Memory Representation

```text
Player Object
+----------------------+
| name = Rohit Sharma  |
| age = 38             |
| team = MI            |
| ranking ------------+----+
+----------------------+    |
                            v
                    +-------------------+
                    | battingRank = 1   |
                    | bowlingRank = 100 |
                    +-------------------+
                            ^
                            |
                     rank reference
```

Both `ranking` and `rank` point to the same object.

Modifying the object using `rank` also affects the Player object.

### Why Does Final Not Prevent This?

```java
private final Ranking ranking;
```

The final keyword prevents reassignment of the reference, but it does not prevent modification of the referenced object.

```java
ranking = new Ranking(2, 100); // Not allowed

ranking.setBattingRank(2);     // Allowed
```

### Solution: Return a Defensive Copy

```java
public Ranking getRanking() {

    return new Ranking(
        ranking.getBattingRank(),
        ranking.getBowlingRank()
    );
}
```

Now, the getter returns a new Ranking object instead of the original reference.

```java
Ranking rank = p1.getRanking();

rank.setBattingRank(2);

System.out.println(p1.getRanking().getBattingRank());
```

Output:

```text
1
```

### Memory Representation

```text
Player.ranking ------> Original Ranking
                       battingRank = 1
                       bowlingRank = 100

rank ----------------> Copied Ranking
                       battingRank = 2
                       bowlingRank = 100
```

Modifying the copied object does not affect the original object.

### Problem 2: Passing a Mutable Object to the Constructor

Returning a defensive copy from the getter is not sufficient.

```java
Ranking r1 = new Ranking(1, 100);

Player p1 = new Player("Rohit Sharma", 38, "MI", r1);

r1.setBattingRank(2);

System.out.println(p1.getRanking().getBattingRank());
```

Output:

```text
2
```

This happens because the constructor stores the original reference.

```java
this.ranking = ranking;
```

Both `r1` and `p1.ranking` refer to the same Ranking object.

### Solution: Create a Defensive Copy in the Constructor

```java
public Player(String name, int age, String team, Ranking ranking) {

    this.name = name;
    this.age = age;
    this.team = team;

    this.ranking = new Ranking(
        ranking.getBattingRank(),
        ranking.getBowlingRank()
    );
}
```

Now, modifying the original Ranking object does not affect the Player object.

## 9. Why Don't We Create Copies of Primitive Types and Strings?

### Primitive Data Types

```java
int age = p1.getAge();

age = 20;
```

Changing the local variable does not modify the original object's age because primitive values are copied.

### String

```java
String name = p1.getName();

name = "Virat Kohli";
```

String is already immutable. Therefore, returning its reference does not break immutability.

Defensive copies are required for mutable objects such as Ranking.

## 10. Complete Immutable Class Implementation

### Ranking.java

```java
public class Ranking {

    private int battingRank;
    private int bowlingRank;

    public Ranking(int battingRank, int bowlingRank) {
        this.battingRank = battingRank;
        this.bowlingRank = bowlingRank;
    }

    public int getBattingRank() {
        return battingRank;
    }

    public void setBattingRank(int battingRank) {
        this.battingRank = battingRank;
    }

    public int getBowlingRank() {
        return bowlingRank;
    }

    public void setBowlingRank(int bowlingRank) {
        this.bowlingRank = bowlingRank;
    }
}
```

### Player.java

```java
public final class Player {

    private final String name;
    private final int age;
    private final String team;
    private final Ranking ranking;

    public Player(String name, int age, String team, Ranking ranking) {

        this.name = name;
        this.age = age;
        this.team = team;

        // Defensive copy
        this.ranking = new Ranking(
            ranking.getBattingRank(),
            ranking.getBowlingRank()
        );
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    public String getTeam() {
        return team;
    }

    public Ranking getRanking() {

        // Defensive copy
        return new Ranking(
            ranking.getBattingRank(),
            ranking.getBowlingRank()
        );
    }

    public void print() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Team: " + team);
        System.out.println("Batting Rank: " + ranking.getBattingRank());
        System.out.println("Bowling Rank: " + ranking.getBowlingRank());
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Ranking r1 = new Ranking(1, 100);

        Player p1 = new Player("Rohit Sharma", 38, "MI", r1);

        // Modify original Ranking object
        r1.setBattingRank(2);

        // Modify returned Ranking object
        Ranking rank = p1.getRanking();
        rank.setBattingRank(3);

        p1.print();
    }
}
```

Output:

```text
Name: Rohit Sharma
Age: 38
Team: MI
Batting Rank: 1
Bowling Rank: 100
```

The original Player object remains unchanged.

## 11. Summary

| Rule | Reason |
|---|---|
| No setter methods | Prevent modification through setters |
| Private fields | Prevent direct external access |
| Constructor initialization | Initialize state during object creation |
| Final fields | Prevent reassignment |
| Final class | Prevent mutable subclasses |
| Defensive copy in constructor | Prevent modification through input references |
| Defensive copy in getter | Prevent modification through returned references |

## Interview Answer

To create an immutable class in Java, declare the class as final, make all fields private and final, initialize them through a constructor, and do not provide setter methods.

If the class contains mutable objects, create defensive copies while accepting them in the constructor and returning them through getter methods.
