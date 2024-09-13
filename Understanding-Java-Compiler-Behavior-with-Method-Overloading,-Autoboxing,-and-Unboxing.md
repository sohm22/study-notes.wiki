
Java’s ability to handle overloaded methods, autoboxing, and unboxing can sometimes be confusing, especially when dealing with method calls involving different types. This guide explains how the Java compiler determines which method to call in various scenarios.

#### Scenario 1

```java
fun(5)

Integer fun(Integer a) { return a; }
```

**Explanation:**

- In this scenario, `fun(5)` is called with an `int` literal (`5`).
- Java performs **autoboxing**, converting the `int` value `5` to an `Integer` object automatically.
- Since the only `fun` method available takes an `Integer`, the autoboxed value is passed to `fun(Integer a)`.
- The method `fun(Integer a)` is invoked.

**Summary:** The method `fun(Integer a)` is called because the integer literal `5` is autoboxed to an `Integer`.

---

#### Scenario 2

```java
fun(Integer.valueOf(6))

int fun(int a) { return a; }
```

**Explanation:**

- In this scenario, `fun(Integer.valueOf(6))` is called with an `Integer` object.
- Java does not perform autounboxing automatically here to match `int fun(int a)`.
- Since there is no method `fun` that takes an `Integer` type explicitly defined, this scenario would result in a **compile-time error**.
- The error occurs because the compiler cannot find a suitable method signature that matches the `Integer` parameter.

**Summary:** There is a compile-time error because the `Integer` argument does not match the `int` parameter type.

---

#### Scenario 3: Both Methods Are Present

```java
fun(5)
fun(Integer.valueOf(6))

Integer fun(Integer a) { return a; }
int fun(int a) { return a; }
```

**Explanation:**

- **`fun(5)` Call:**
  - `fun(5)` is called with an `int` literal.
  - The compiler prefers the `int fun(int a)` method because it matches the argument type exactly without needing autoboxing or unboxing.
  - So, `fun(int a)` is invoked.
  
- **`fun(Integer.valueOf(6))` Call:**
  - `fun(Integer.valueOf(6))` is called with an `Integer` object.
  - The compiler matches this call to `Integer fun(Integer a)` because it directly accepts an `Integer`.
  - So, `fun(Integer a)` is invoked.

**Is Method Overloading Present?**

- Yes, method overloading is present in this scenario because both `fun(int a)` and `fun(Integer a)` are overloaded methods differing by parameter type.

**Summary:** In this scenario, both methods are called based on the argument type, demonstrating method overloading.

---

### Summary of Java Compiler for Method Overloading

- The Java compiler resolves overloaded methods by checking method signatures and matching them to the argument types at compile time.
- The preference order for matching is:
  1. Exact match (no conversion needed).
  2. Compatible match with primitive widening (e.g., `int` to `long`).
  3. Autoboxing or unboxing (e.g., `int` to `Integer`).
- If no matching method is found, the compiler throws a compile-time error.
- Method overloading occurs when multiple methods share the same name but have different parameter lists. The compiler decides which method to invoke based on the provided argument types.

---

Feel free to ask if you need further clarification or have additional questions about Java compiler behavior in method overloading!
