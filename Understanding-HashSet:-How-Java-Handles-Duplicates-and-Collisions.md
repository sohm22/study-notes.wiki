## HashSet Behavior in Java

When you put an object into a `Set` (e.g., a `HashSet`) in Java, the set uses a combination of the `hashCode()` and `equals()` methods to determine where to store the object and whether it’s a duplicate. Let’s break this down step by step, focusing on how the compiler and runtime handle this process, along with how collisions are resolved and duplicates are identified.

### 1. HashSet Basics
A `HashSet` is based on a **hash table**. It stores objects in **buckets** where the bucket is determined by the hash code of the object.

- The **`hashCode()`** method is used to determine which bucket an object should be placed in.
- The **`equals()`** method is used to determine whether two objects are considered the same (duplicates) if they happen to fall in the same bucket (i.e., a collision occurs).

### 2. Steps When Adding an Object to a `HashSet`

#### Step 1: Compute Hash Code
- When an object is inserted into a `HashSet`, the `hashCode()` method is called on that object.
- The result of `hashCode()` is used to determine the bucket in which the object will be placed. 
  - For example, let's say we add an object, and its `hashCode()` returns `101`. The set then looks for a bucket based on `101`.

#### Step 2: Bucket Location
- The set now looks at the bucket corresponding to the hash code (`101` in our example). If the bucket is empty, the object is placed in that bucket.

#### Step 3: Collision Handling
- If multiple objects have the same hash code (which can happen due to **hash collisions**), they will be placed in the same bucket.
  - **Collision handling**: Java uses **separate chaining** to handle collisions, meaning it stores all colliding objects in a linked list (or a balanced tree in case of too many collisions) within that bucket.

#### Step 4: Equals Check for Duplicates
- If the bucket is **not empty** (i.e., a hash collision occurs), the `equals()` method is used to compare the newly inserted object with the existing objects in the bucket.
  - If `equals()` returns `true` (indicating the objects are considered equal), the new object is **rejected** as a duplicate.
  - If `equals()` returns `false` (even though the hash codes match), the new object is added to the bucket.

### 3. Example: How Duplicates Are Identified

Let’s go through an example with two objects being added to a `HashSet`.

#### Example Classes:

```java
class Person {
    String name;
    int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public int hashCode() {
        return name.hashCode() + age; // A simple hash code
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Person person = (Person) o;
        return age == person.age && Objects.equals(name, person.name);
    }
}

Set<Person> personSet = new HashSet<>();
Person p1 = new Person("John", 30);
Person p2 = new Person("John", 30);
personSet.add(p1);
personSet.add(p2);
```


#### Step-by-Step Breakdown:
1. **Adding `p1`**:
   - The `hashCode()` of `p1` is calculated using its `name` ("John") and `age` (30).
   - Assume `p1.hashCode()` returns `101`.
   - The `HashSet` finds that bucket `101` is empty and places `p1` there.

2. **Adding `p2`**:
   - The `hashCode()` of `p2` is calculated, and it also returns `101` (since `p2` has the same `name` and `age`).
   - The `HashSet` finds that bucket `101` already contains `p1`.
   - Now, it calls `p2.equals(p1)` to check if `p2` is equal to `p1`.
   - Since `equals()` compares both the `name` and `age`, and these are the same for `p1` and `p2`, `equals()` returns `true`.
   - Therefore, `p2` is considered a **duplicate**, and it is **rejected** from the set.

#### Collision Handling Example:
Let’s create a situation where two objects have the same `hashCode()` but are not equal.

```java
class Car {
    String model;
    String color;

    public Car(String model, String color) {
        this.model = model;
        this.color = color;
    }

    @Override
    public int hashCode() {
        return 123; // Intentionally returning the same hash code for all objects
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Car car = (Car) o;
        return Objects.equals(model, car.model) && Objects.equals(color, car.color);
    }
}

Set<Car> carSet = new HashSet<>();
Car c1 = new Car("Tesla", "Red");
Car c2 = new Car("Tesla", "Blue");
carSet.add(c1);
carSet.add(c2);
```

- **Adding `c1`**: 
  - The `hashCode()` of `c1` is `123`, so `c1` is placed in bucket `123`.
  
- **Adding `c2`**: 
  - The `hashCode()` of `c2` is also `123`, so the set checks bucket `123`, where it finds `c1`.
  - Now, it calls `c2.equals(c1)` to check for equality. Since the `model` is the same but the `color` is different, `equals()` returns `false`.
  - Therefore, `c2` is **not a duplicate** and is added to the set, even though both objects have the same hash code.

### 4. Collision Resolution:
In case of a collision (objects having the same hash code but not equal), the objects are stored in a **linked list** (or a **tree** if there are many collisions). This allows multiple objects to reside in the same bucket while maintaining uniqueness based on the `equals()` method.

### 5. Summary of Key Points:
- **`hashCode()` determines the bucket**: The compiler/runtime uses the result of `hashCode()` to find a bucket in the `HashSet`.
- **`equals()` checks for duplicates**: If an object with the same hash code already exists in the bucket, `equals()` is called to see if the objects are actually the same.
- **Collision handling**: Collisions (same hash code but different objects) are handled by storing the objects in a linked list or balanced tree within the same bucket.
- **Duplicate rejection**: If `hashCode()` matches and `equals()` returns `true`, the new object is considered a duplicate and is not added to the set.

